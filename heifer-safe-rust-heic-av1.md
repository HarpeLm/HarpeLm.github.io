---
layout: post
title: "Catching libheif and dav1d in 100% safe Rust"
date: 2026-12-20
permalink: /heifer-safe-rust-heic-av1/
---

{% raw %}
*How heifer decodes iPhone photos faster and with more accurate colours than the other HEIC decoders, and how its AV1 decoder caught up with dav1d's hand-written NEON on one thread, without a single `unsafe` block or intrinsic.*

I wrote [heifer](https://github.com/memsafe-codecs/Heifer), so read the comparisons with that in mind. Every number comes from scripts in the repository ([`benchmarks/run.py`](https://github.com/memsafe-codecs/Heifer/blob/main/benchmarks/run.py) and the A/B harness described in section 2). Unless I say otherwise, they ran on an Apple M5 (4 performance and 6 efficiency cores, aarch64) in December 2026. The code excerpts are taken from the repository, sometimes shortened.

## 1. Constraints

heifer is an independent implementation of the HEIF/ISOBMFF container, an HEVC decoder and encoder, and an AV1 decoder and encoder. Three rules shaped every design decision below:

1. **`#![forbid(unsafe_code)]` in every crate.** No `unsafe` blocks, so no `std::arch` intrinsics (section 5 explains why that follows) and no unchecked indexing. Speed has to come from code the compiler can prove safe and vectorize on its own.
2. **No C and no build script.** No libde265, no dav1d, no assembly. The crates build for `wasm32-unknown-unknown` with nothing installed.
3. **No panic on hostile input.** A malformed file returns an `Error`. Twelve fuzz targets run continuously, and every hot loop below has to keep its bounds provable or checked.

## 2. Methodology

Most of the techniques below are small and individually worth 1 to 4%. At that scale, measurement noise is larger than the effect, and a decoder that's 2% faster and occasionally wrong is worthless. So the harness came first.

**Bit-exactness is a gate, not a test.** A change is timed only after it produces identical output:

- HEVC: the first picture of the official ITU-T conformance bitstreams, sample for sample against ffmpeg (62 of 62 streams that ffmpeg decodes), and 114 conformance sequences, 7,115 pictures, against their embedded MD5 hashes;
- AV1: the 238 AV1 items of the av1-avif test set, 120 film grain files covering all of aomenc's grain test vectors, and a corpus of 4,446 AV1 items, all against dav1d;
- for rewrites of an arithmetic kernel, a unit test that runs the old and the new function on random and extreme inputs and compares them.

**Interleaved A/B runs.** Base and candidate binaries alternate within one session, so thermal state and background load hit both equally. The noise floor was measured with an A/A run (base against itself): ±0.55% on one thread, ±2% on ten. A change was kept only if it won 5 of 5 pairs on one thread or at least 14 of 20 on ten, confirmed by a second run on a quiet machine.

**Cycles, not instructions or profiles.** I count instructions and cycles per frame from hardware counters. Section 4.7 shows why instruction counts were misleading. Section 4.8 shows why sampling profiles were misleading too, and what replaced them.

## 3. HEIC

### 3.1 The problem

An iPhone HEIC is a grid of 512×512 HEVC tiles (48 for 12 MP, 768 for a 200 MP Samsung shot), each an independent intra picture. Around them sit a crop, a rotation and a mirror, an ICC profile (Display P3 on Apple devices) and usually a gain map and a depth map. The work splits into three parts: decode HEVC, assemble the picture, and convert it to the colours the user expects. Sections 3.2 and 3.3 cover the part where heifer differs most from the other decoders: colour.

### 3.2 Chroma siting: the 15 dB nobody else recovers

I compared 13 files decoded by every Rust HEIC decoder with Apple's own decoder (ImageIO, what Photos and Preview show), as PSNR of the 8-bit RGB output:

| Decoder | Median | Worst |
|---|---|---|
| `heifer` | **50.2 dB** | **49.3 dB** |
| `heic-decoder` | 48.7 dB | 39.8 dB |
| `heif-oxide` | 48.7 dB | 39.8 dB |
| `heic-rs` | 48.1 dB | 39.7 dB |
| `zune-heic` | 47.2 dB | 32.6 dB |
| `heic` | 47.0 dB | 32.6 dB |

HEVC reconstruction is specified bit-exactly, so between correct decoders the difference lies in the conversion to RGB, and mostly in one step: **upsampling the 4:2:0 chroma planes**.

Nearest neighbour gives each chroma sample a 2×2 block of output pixels. That places the chroma sample, implicitly, at the centre of the block, half a pixel off in both directions from where Apple puts it. Apple's decoder treats chroma samples as sitting on the even luma rows and columns, and interpolates bilinearly between them:

- on even rows and columns, the chroma value is the sample itself;
- on odd columns, it's the average of the samples to its left and right;
- on odd rows, the average of the rows above and below;
- on odd rows and columns, both.

Matching that placement took heifer from 35–48 dB to about 50 dB on Apple photos. The worst cases are photos with sharp edges between saturated colours, where a half-pixel chroma shift is visible.

The implementation has two details that keep it cheap.

**Interpolate the terms, not the samples.** YCbCr to RGB is linear in Cb and Cr. So instead of interpolating chroma and then multiplying, heifer computes each chroma row's contribution to R, G and B once (`r_mul·Cr`, `gr_mul·Cr + gb_mul·Cb`, `b_mul·Cb`, in fixed point) and interpolates those three *terms*. The terms of the chroma rows above and below the current luma row are cached and swapped as the loop moves down: each chroma row is converted once for two luma rows.

```rust
// The conversion is linear, so interpolating the terms is interpolating the chroma samples.
let row_terms = |yc: usize, t: &mut ChromaTerms| { /* r_mul·Cr, gr_mul·Cr + gb_mul·Cb, b_mul·Cb */ };
```

**Widen first, then one flat loop.** The horizontal interpolation runs on the term rows, doubling their width with `(a + b + 1) >> 1` on odd columns. After that, each output pixel is one luma sample plus three precomputed terms, in a single `zip` over five slices with no index arithmetic, which LLVM vectorizes. For full-range content at the output depth, the luma term has no fractional bits, so that last loop runs in `i16` lanes, twice as many per vector. The whole bilinear siting costs 4% of single-threaded decode time over nearest neighbour.

### 3.3 Display P3 to sRGB in 3 ms

The second colour error is bigger and shows up in browsers. iPhone photos are tagged Display P3. A web page that paints P3 values as if they were sRGB shows every saturated colour duller than it is. heifer converts through the ICC profile; libheif-based decoders, which most web apps use through `heic2any`, `heic-to` or `libheif-js`, return the P3 values unchanged:

| JavaScript decoder (Node 26, one thread) | Fidelity vs Apple, in sRGB (median / worst) |
|---|---|
| `heifer-js` | **49.4 / 48.3 dB** |
| `heic-decode` | 33.5 / 25.5 dB |
| `libheif-js` | 33.5 / 25.5 dB |

A correct conversion has three stages per pixel: linearize each channel with the source transfer curve, multiply by a 3×3 matrix (P3 to XYZ to sRGB, folded into one), and encode with the sRGB curve. Done in `f32` with `powf` per sample, it added about 55 ms to a 12 MP decode. The 8-bit fast path brings that to about 3 ms (70 ms → 18.4 ms for the whole `decode_srgb_rgba8`):

1. **Linearization is a table, and exact.** An 8-bit channel has 256 possible values, so the curve is evaluated 256 times per image, not 12 million times. The table holds the result in Q14 fixed point.
2. **The matrix is Q14 integer arithmetic.** Nine `i32` multiply-adds and a rounding shift per pixel. The fast path only runs when the matrix coefficients stay below 2.5 and the linearized values within [−0.01, 1.01], so the products can't overflow; otherwise it falls back to `f32`.
3. **Encoding is one table of 16,385 bytes.** The matrix output, clamped to [0, 16384], indexes a table of pre-rounded 8-bit sRGB values. At 16 KB it stays in L1. The table spacing is 1/16384 in linear light. The steepest part of the sRGB curve has a slope of 12.92, so one step there is 12.92 × 255 / 16384 ≈ 0.2 of an 8-bit code value, below the final rounding.

```rust
let tr = ((m[0][0] * r + m[0][1] * g + m[0][2] * b + (Q >> 1)) >> 14).clamp(0, STEPS as i32) as usize;
pixel[0] = S::from_u16(u16::from(u8_lut[tr]));
```

Images above 256 KB are split across threads with `std::thread::scope`.

### 3.4 CABAC: arithmetic decoding without branches

With colour right, speed. A 12 MP photo encoded by Apple (48 tiles), all software decoders:

| Decoder | 1 thread | 10 threads |
|---|---|---|
| `heifer` | **71 ms** | **14 ms** |
| `heic-rs` | 104 ms | 18 ms |
| `heic` | 96 ms | 96 ms |
| `heic-decoder` | 135 ms | 31 ms |
| `heif-oxide` | every core | 50 ms |
| `zune-heic` | 122 ms | 121 ms |

Against the C toolchain, converting a 12 MP iPhone photo to PNG takes 86 ms with the `heifer` command and 399 ms with libheif's `heif-convert`.

In an intra-only HEVC decoder, CABAC (the arithmetic decoder) is the largest single cost. It's serial by construction: each bin updates the range and offset that the next bin needs. And the central branch, "is this the most probable symbol?", is close to random for many contexts. heifer's design attacks both problems.

**State representation.** The 9-bit range `ivlCurrRange` is kept in the top bits of a `u64`, scaled by 2^55. The offset `ivlOffset` is kept with the same scale, with the next stream bits already loaded below it. Renormalization is then a plain left shift of both, and no bit-by-bit reading ever happens on the hot path.

**One load per bin.** A context is packed into one byte (`state << 1 | mps`). It indexes a 128-entry table of `u64`, built at compile time. Each entry holds the four possible LPS ranges of that state in bytes 0 to 3 (the spec's `rangeTabLps[state][qRangeIdx]`), and the packed next context after an MPS and after an LPS in bytes 4 and 5. Selecting `qRangeIdx = (range >> 6) & 3` becomes a shift that picks the right byte directly out of the scaled range:

```rust
let entry = CONTEXT[usize::from(sm)];
// The 2 bits below the top one, times 8, choose the range.
let lps = u64::from((entry >> ((self.range >> 58) & 24)) as u8) << SHIFT;
```

**No branch between MPS and LPS.** Both outcomes are computed, and [`std::hint::select_unpredictable`](https://doc.rust-lang.org/std/hint/fn.select_unpredictable.html) (stable since Rust 1.88) makes the compiler emit conditional selects instead of a branch:

```rust
let range = self.range - lps;
let (below, is_mps) = self.value.overflowing_sub(range);
let value = select_unpredictable(is_mps, self.value, below);
let range = select_unpredictable(is_mps, range, lps);
*state_mps = (entry >> select_unpredictable(is_mps, 32, 40)) as u8;
let bin = (sm & 1) ^ u8::from(!is_mps);
let shift = range.leading_zeros(); // 0 or 1 after an MPS, up to 7 after an LPS
self.range = range << (shift & 63);
self.value = value << (shift & 63);
```

The comparison and the subtraction are the same `overflowing_sub`. Renormalization is one `leading_zeros` instead of a loop. The refill reads 32 bits at once when enough bits have been consumed. Compared with the branching version on three million bins, the output is identical and a 12 MP photo decodes 3% faster, from removed mispredictions alone.

**Bypass bins as a long division.** Bypass bins (signs, coefficient remainders) are coded at probability ½. Decoding one doubles the offset and subtracts the range if it fits: that's exactly one step of binary long division. So heifer decodes up to 22 of them with one integer division:

```rust
fn peek_bypass(&self) -> u32 {
    (self.value >> (SHIFT - PEEK)) as u32 / (self.range >> SHIFT) as u32
}
```

The quotient's bits are the next 22 bins. Consuming `n` of them is one multiply and one subtraction. Sign flags of a 4×4 sub-block and `coeff_abs_level_remaining` are read this way, in one run each.

### 3.5 Residual coding and transforms

The rest of the single-thread gains came from not doing work that the bitstream says is unnecessary. Each item kept the output identical:

- **Coded sub-block flags as a `u64`.** The 64 "is this 4×4 sub-block coded?" flags of a 32×32 transform block went from `[bool; 64]` to one bitmask in a register.
- **Last significant coefficient through the inverse scan.** Its position is found through the inverse scan order instead of walking the block, and 4×4 raster positions come from a table: 7% on 12 MP photos.
- **Contexts per sub-block.** The significance context of each 4×4 sub-block is derived once, not once per coefficient.
- **Only the non-zero rectangle.** The inverse transform runs its column and row passes only over the rectangle that holds non-zero coefficients, usually a small top-left corner in photos, with dedicated single-row and single-column paths.
- **Partial butterfly DCT.** Even and odd coefficients are combined through the symmetry of the DCT basis, with about half the multiplications of the matrix product. The integer sums are only regrouped, so the result is bit-identical.
- **Smaller kernels:**
  - a 7-multiply 4×4 inverse DST;
  - an unrolled 4-point IDCT;
  - a four-column 2-D IDCT whose inner loop maps onto 128-bit lanes;
  - coefficient scaling with one branchless 64-bit multiply.

### 3.6 Assembling the picture

Tiles decode in parallel across cores. The crop, rotation and mirror are not applied to the finished image. They're composed into one transform that maps each tile straight into its final position (`decode_grid_with_transform`), so a rotated, cropped photo is written once, and tiles entirely outside the crop are never decoded. RGB conversion writes each tile's rows directly into the output buffer with per-thread scratch rows. On 200 MP files, this and the loop filter changes made multi-core decoding 2.17 times faster.

## 4. AV1

### 4.1 Scope and target

heifer-av1-dec decodes intra and inter frames, all bit depths (8, 10, 12) and chroma formats, layered images, quantizer matrices and film grain. Its output matches dav1d on every file of the test sets in section 2.

The target is [dav1d](https://code.videolan.org/videolan/dav1d), which on aarch64 runs hand-written NEON assembly for every pixel stage: transforms, prediction, loop filters, CDEF, loop restoration and film grain.

### 4.2 Results

Milliseconds per frame, dav1d 1.5.5, 15 interleaved rounds, heifer at commit a8c7111 (December 19):

| Image | heifer, 1 thread | dav1d, 1 thread | ratio | heifer, 10 threads | dav1d, 10 threads | ratio |
|---|---|---|---|---|---|---|
| 12 MP photo | 55.08 | 55.65 | 0.99 | 15.91 | 13.45 | 1.18 |
| 1204×800 photo | 16.80 | 16.93 | 0.99 | 4.12 | 4.52 | 0.91 |
| avifenc at q60 | 13.45 | 12.88 | 1.04 | 3.29 | 3.14 | 1.05 |
| graphics | 2.82 | 2.92 | 0.97 | 1.83 | 1.74 | 1.05 |

On one thread, heifer is within 4% of dav1d on all four images. On ten threads, dav1d is 18% faster on the 12 MP photo. Sections 4.3 to 4.6 describe how, 4.7 and 4.8 why the analysis looked the way it did, and 4.9 what failed.

### 4.3 The symbol decoder

AV1 codes each symbol against a CDF of up to 16 entries that adapts after every symbol. It's as serial as CABAC, and the search for the symbol is a data-dependent loop.

**An inverted 64-bit window.** The spec's `SymbolValue` is kept as the top 16 bits of a `u64` window, with the following data bits below it already inverted. Renormalization shifts the window left by `leading_zeros(range) − 16` and pulls in inverted bits, as the spec requires. The refill reads 8 bytes at once and counts only whole bytes, and past the end of the tile it reads zeros, which become the ones the spec specifies.

**One copy per CDF size.** `read_symbol` dispatches on the CDF length through a macro to a function generic over `const L: usize`, so every loop has a fixed trip count. Sizes 3 to 5 get an inlined, branch-light copy. Sizes 6 to 17 go through an `#[inline(never)]` wrapper: inlining 12 copies of the long search made the large tile-decoding functions slower than the call costs.

**Four-symbol CDFs as SWAR.** The most frequent CDFs have 4 symbols: three 15-bit values plus an adaptation counter. heifer packs them into one `u64`, storing `32768 − cdf[i]` instead of `cdf[i]`, which is the quantity the decoder actually multiplies by. Computing a decision threshold is then a shift and a mask per lane:

```rust
let v = |lane: u32| {
    ((r8 * ((x >> (16 * lane + EC_PROB_SHIFT)) & 0x3FF) as u32) >> (7 - EC_PROB_SHIFT))
        + EC_MIN_PROB * (3 - lane)
};
```

The symbol is found with a two-level comparison tree (against `v2` first, then `v1` or `v3`) instead of a linear search. Each leaf also yields a mask of the lanes that must fall during adaptation. Adaptation then updates all three lanes at once with 64-bit arithmetic:

```rust
let down = x - ((x >> rate) & kept);
let up = x + (((0x8000_8000_8000_8000 - x) >> rate) & kept);
let up = (up & 0x0000_FFFF_FFFF_FFFF) | (count + u64::from(count < 32)) << 48;
self.0 = up ^ ((up ^ down) & falling);
```

`kept` masks off the bits that the shift moves across lane boundaries. The default CDF tables are packed into this form at compile time with a `const fn`.

**Branch-free adaptation for larger CDFs.** For the other sizes, each entry moves towards 0 or 32768 depending on whether it's below the decoded symbol. A comparison with `symbol` in the loop compiled into branches, so the mask comes from memory instead: `RISING` is 16 zeros followed by 16 ones, and the slice that starts at `16 − symbol` gives the direction of every entry. The loop runs over the full fixed-length array, including the last entry, which stays at 32768, so it vectorizes:

```rust
let rising = &RISING[16 - (symbol & 15)..][..16];
for (p, &up) in cdf[..n].iter_mut().zip(rising) {
    *p = (*p - ((*p >> rate) & !up)) + ((((1 << 15) - *p) >> rate) & up);
}
```

Together with moving the rare refill path into a `#[cold]` function, branch-free writes of coefficient levels and non-zero flags, and a level buffer stride of 64, this campaign took 3.9% off a single-threaded photo decode and 4.5% on ten threads. It was the largest gain of that round of experiments.

### 4.4 Deblocking written as vector code, in safe Rust

The loop filters are where dav1d's assembly is strongest. heifer's deblocking filter is written the way the assembly is written, but with plain arrays.

**Sixteen lines in one array.** A group of filtered lines is a `Lines<S> = [S; 16]`. For 8-bit samples that's exactly one 128-bit vector. Four edges of four lines each are filtered together. Their filter sizes and limits come from compile-time tables indexed by the packed edge sizes, so mixed edges in one group need no branch.

**Decisions as masks.** Every filter decision (`filter_mask`, `hev_mask`, `flat`, `flat2` in the spec) is computed for all 16 lines as an array of all-ones or all-zeros samples, the same width as the data. The loops over the lines have no early exit:

```rust
/// All ones where `b` is true. The masks of the filters have the size of the samples, and their
/// loops on the lines have no exit: only such loops are vectorized, with 16 lanes for 8 bits.
fn mask<S: Sample>(b: bool) -> S { if b { !S::ZERO } else { S::ZERO } }
```

Each filter's output is selected per lane with the masks, exactly like a `bsl` instruction. An `any(&mask)` reduction skips a filter only when no line needs it.

**Transposes as `zip`.** Vertical edges need columns, which is the worst access pattern. heifer loads 16 rows, transposes them in three rounds of an interleave that is literally Arm's `zip1`/`zip2` written over arrays, filters, and transposes back:

```rust
fn zip<S: Sample>(a: Lines<S>, b: Lines<S>) -> (Lines<S>, Lines<S>) {
    let low = std::array::from_fn(|i| if i % 2 == 0 { a[i / 2] } else { b[i / 2] });
    let high = std::array::from_fn(|i| if i % 2 == 0 { a[8 + i / 2] } else { b[8 + i / 2] });
    (low, high)
}
```

For 16-bit samples, the transpose runs on two byte planes, so it uses the same 16-lane shuffles as 8-bit data.

**Skipping constant lines.** A long (14-tap) filter on constant samples leaves them unchanged. Before computing anything, `filter_group` compares the first and last tap positions, then two overlapping slices of them. That checks, for all 16 lines at once, that every sample across the edge has the same value, in two comparisons:

```rust
if H == 7 && v[0] == v[L - 1] && v[..L - 2] == v[1..L - 1] {
    return false;
}
```

Per frame, filter levels that are uniform are computed once, and runs of identical edges are filtered as one group.

### 4.5 CDEF, transforms and lane widths

Filtering 8-bit samples in 32-bit arithmetic wastes three quarters of every vector. CDEF runs in 16-bit lanes, and so do the 10-bit inverse transform columns and the 10-bit residual reconstruction. To get LLVM to keep values in `i16`, the code has to make overflow impossible in a way the compiler can see: unsigned `abs_diff` instead of a signed subtraction and `abs`, `saturating_sub`, and explicit `clamp`s where the spec bounds a value. Small inverse transforms (up to 16 in both directions) use a stack buffer of `[[i32; 4]; 16]` instead of a heap scratch.

### 4.6 Threading

Tiles decode in parallel. The loop filters then run across threads in bands of 64 rows, with tile interiors pre-deblocked while other tiles are still decoding. A 4K photo with 8 tiles decodes 2.3 times faster than with its tiles one after the other, and the output is identical on any number of threads. The remaining 18% gap on ten threads is in this stage: I suspect dav1d's scheduling of the loop filters across threads, but I haven't confirmed it.

### 4.7 Instructions per cycle

This table, measured a few commits before section 4.2 on the 12 MP photo, changed how I chose optimizations:

| | Instructions per frame | Cycles per frame | Instructions per cycle |
|---|---|---|---|
| heifer | 1,480 M | 264 M | 5.55 |
| dav1d | 847 M | 241 M | 3.51 |

heifer executes 1.77 times as many instructions and was only 10% slower, now level. NEON assembly does more work per instruction. Autovectorized Rust with masks and fixed-length loops produces more instructions, but they're mostly independent, and the M5 retires more than five per cycle. The bottleneck is dependency chains and mispredictions, not instruction count. Measured cases:

| Change | Instructions removed per frame | Effect |
|---|---|---|
| CDEF patch selection | 56.8 M | −7.4 M cycles (0.13 cycles per instruction removed) |
| Directional intra prediction, zone 2 by columns | 9.9 M | none |
| Computing `filter_type` only when used | 7.8 M | none |
| Branchless deblocking decisions | 2.7 M | −1.5% time, from avoided mispredictions |

The changes that paid shortened a dependency chain or removed an unpredictable branch, like the CABAC and CDF work above.

### 4.8 Measuring stages by ablation

Sampling profilers attribute time to symbols, and dav1d's assembly kernels don't all have their own. On aarch64, [samply](https://github.com/mstange/samply) showed the symbol `ipred_cfl_ac_444_8bpc_neon` spanning 6 KB, of which the second half is loop filter code. About 0.5 ms of deblocking per frame was being counted as intra prediction, and dav1d's deblocking looked 40% cheaper than it is. I spent a round of work on a deblocking gap that turned out to be 0.08 ms.

What replaced the profiles is ablation:

- dav1d disables a stage with `--inloopfilters nodeblock` or `nocdef`;
- heifer gets throwaway variants where the same stage returns early;
- the difference in cycles per frame gives each stage's real cost on both sides.

At commit a8c7111, in millions of cycles per frame:

| Image | Deblocking (heifer / dav1d) | CDEF | Everything else |
|---|---|---|---|
| 12 MP photo | 20.45 / 16.82 | 12.20 / 10.32 | **205.0** / 213.2 |
| 1204×800 photo | 4.47 / 4.48 | 1.75 / 2.30 | 65.6 / 66.3 |
| avifenc at q60 | 4.04 / 4.10 | 8.47 / 9.28 | 45.1 / 42.0 |

On the 12 MP photo, everything except the loop filters is now faster in heifer than in dav1d. The single-thread gap that's left is deblocking and CDEF on large images, and the tile decode of low-quality files.

### 4.9 Negative results

About half of the experiments were slower. The ones I'd have bet on:

| Experiment | Result |
|---|---|
| Hand-vectorized deblocking in `i16`, fused horizontal edges | +6.8% (1 thread) |
| Removing the residual buffer between transform and reconstruction | +9.75% on the 12 MP photo |
| `chunks_exact` iterators in the deblocking filter instead of indexing | +12 M instructions per frame |
| Deblocking row slices from one buffer | +10 M instructions per frame |
| Branchless CDF search up to 7 or 9 entries | within ±0.5% |
| Loop restoration filtered in tiles 64 wide | slower on images with restoration |

Two patterns stand out. The compiler's vectorization of a simple, regular loop usually beat a hand-shaped "vector" version. And removing an intermediate buffer can lose if the buffer was keeping the working set in L1.

## 5. Why no intrinsics

Shnatsel's [state of SIMD in Rust in 2026](https://shnatsel.github.io/state-of-simd-rust-2026/) describes safe ways to use intrinsics. heifer can't use them because of rule 1, and the reason is narrower than it looks.

As of Rust 1.88, most arithmetic intrinsics are safe to call inside a function marked `#[target_feature(enable = "neon")]`. But calling that function from code without the attribute still requires `unsafe` (E0133), even on aarch64, where NEON is part of the baseline target and the check can never fail. Safe SIMD crates contain that `unsafe` internally. Depending on them would keep heifer's own crates `forbid`-clean, but the guarantee I wanted is that no `unsafe` runs in the decoder at all.

So every kernel above is written for the autovectorizer. That means:

- fixed trip counts;
- arrays instead of slices where the length matters;
- masks instead of branches;
- explicit narrow types;
- no early exits in lane loops.

The cost is the 1.77× instruction count from section 4.7, and code that has to be written for a compiler to read. If calling a `target_feature` function from a context where the feature is statically enabled becomes safe, deblocking and CDEF are where I'd try intrinsics first.

## 6. Limitations

- **x86 is unmeasured against dav1d.** dav1d's AVX2 and AVX-512 kernels are wider than NEON, and I expect a larger gap there. heifer's autovectorized loops target 128-bit lanes.
- **Video is not the target.** heifer-av1-dec decodes inter frames correctly, but it's only tuned for still images and short `.avis` sequences. dav1d's frame threading on long videos is a different problem.
- **Ten threads on large AV1 images** are still 18% behind dav1d (section 4.6).
- **HEVC has no dav1d.** No C HEVC decoder is as heavily optimized as dav1d, so the HEIC comparisons are against libde265 (through libheif) and other Rust decoders.

## 7. Conclusion

What made the difference, in order of how much it mattered:

1. **Colour correctness.** Bilinear chroma siting as Apple does it and a full ICC conversion give about 50 dB against Apple's decoder, where libheif-based web decoders give 33.5 dB. It costs 4% of decode time and 3 ms per 12 MP photo.
2. **Serial decoders without branches.** CABAC and the AV1 symbol decoder decide between outcomes with selects and masks. Bypass bins are decoded 22 at a time with one division. Small CDFs adapt as SWAR in one `u64`.
3. **Vector code without intrinsics.** Lane arrays, mask-based decisions, `zip` transposes and narrow integer types let LLVM produce code that runs level with hand-written NEON on one thread.
4. **Measurement discipline.** A bit-exact gate, interleaved A/B with a known noise floor, cycles instead of instructions, and ablation instead of profiles. Without these, half of the changes above would have been kept for the wrong reason, and half of the negative results would have shipped.

The code, the benchmark scripts and the raw results are on [GitHub](https://github.com/memsafe-codecs/Heifer). If your measurements disagree with mine, I'd like to hear about it.

{% endraw %}

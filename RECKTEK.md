# ReckTEK fork of jxl-rs

Upstream: https://github.com/libjxl/jxl-rs, release v0.8.0. Branch `recktek/0.8.0`. Patches stay in this fork.

Why: Tessera promises the same pixels on every machine. Upstream gave other bytes on other instruction sets and other
platforms. What changed, and nothing else:

* `jxl_simd`: `mul_add` and `neg_mul_add` round the product first on every instruction set (AVX2 and AVX-512 fused them, SSE4.2,
  scalar and WebAssembly did not; WebAssembly never uses the relaxed fused form).
* `jxl_simd`: the scalar `round_store_u8` and `round_store_u16` round ties to even like every vector set (127.5 was 128 on
  one and 128 on the others only by luck of which side it fell).
* `jxl_simd`: the 8-entry lookup used for the noise table keeps whole `f32` entries on SSE4.2, WebAssembly SIMD and NEON
  (they cut entries to 16 bits; scalar, AVX2 and AVX-512 did not).
* `jxl`: `powf`, `pow`, `exp`, `ln`, `log2`, `cbrt` and `hypot` call the `libm` crate instead of the platform's maths library
  (glibc, the Windows runtime and the browser's disagree in the last bit).

Checked: 108 files of the jxl-rs test resources decode to the same 8-bit and f32 bytes on scalar, SSE4.2, AVX2 and
WebAssembly SIMD, and with the group jobs run in reverse order. AVX-512 and NEON compile but were not run (no hardware).

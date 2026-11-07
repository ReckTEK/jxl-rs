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

Region decode (added 2026-11-07, for Tessera's `read_region`): `JxlDecoder::set_region` takes a rectangle of the
output picture. A frame that can be cropped exactly then reads only the LF groups and the groups the rectangle touches plus one
ring of groups around them (the filters read at most 9 pixels, a group is at least 128), skips the other sections unread, and
leaves the rest of the output buffer as it was. `JxlDecoder::frame_was_cropped` says whether the latest frame was cropped; if
not, the frame was decoded whole and the buffer holds every pixel. Files: `api/options.rs` (`JxlRegion`, `region`), `api/decoder.rs`,
`api/codestream_parser/frame_info.rs` (`Crop`, the group filters), `api/codestream_parser/mod.rs`, `frame/mod.rs`,
`frame/decode.rs`, `frame/modular/mod.rs` (`groups_stand_alone`) and `features/epf.rs` (the EPF sigma skips the blocks of LF groups
that were not read). A frame is decoded whole when it is smaller than the picture or blended, has patches, splines, an LF frame
or a squeeze (a lossy picture's alpha is one), a palette that reads neighbours, one group, or can be referenced by a later frame.
The pixels inside the rectangle are the same bytes as in a whole decode for every jxl-rs test file in Tessera's tests and for the
pictures its tests make (lossy, lossless, grey, 16 bit, upsampling, all eight orientations), on one thread and on lent threads.

Narrow last group (fixed 2026-11-07): the render pipeline mirrored the columns past the right edge of the picture only for a strip that ends at the edge. When the last group is narrower than twice the filters' reach (9 pixels against a border of 6, a width such as 777), the strip left of it ends short of the edge but reads past it, and read whatever the thread's row buffer held, so the last pixels depended on which groups a thread had drawn before. Now the stage input is mirrored from where the picture ends (`render/low_memory_pipeline/render_group.rs`). A lossy picture 777 wide gave 8 to 18 different bytes between no threads and 2 or 4 real threads; it is now identical.

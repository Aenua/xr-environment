---
name: xr-env-scene-orchestrator
description: >-
  Assemble and optimize a complete real-time procedural natural environment (mountains, forest,
  volumetric clouds, reflective lake, and atmosphere) for WebGL2, WebXR, PICO, or Unity XR
  applications. Coordinates xr-env-noise, xr-env-mountains, xr-env-clouds, xr-env-water, and
  xr-env-sky-atmosphere with lazy dirty-key pass scheduling, HDR/LDR fallback, pixel-budget
  clamping, and stereo XR adaptations. Use whenever asked to replicate or build a full outdoor
  XR/3D natural landscape scene.
---

# XR Environment Skill: Full Scene Orchestrator & XR Optimization (`xr-env-scene-orchestrator`)

When the user asks to generate, replicate, or customize a complete procedural natural landscape (such as an alpine lake valley with volumetric clouds, or an outdoor XR sky/terrain backdrop), load this orchestrator alongside the relevant domain skills:

- `xr-env-noise`: CPU-baked periodic `96³` Perlin-Worley volume, `512²` 4-channel displacement, `128²` blue noise.
- `xr-env-mountains`: `1536²` 64 km valley/massif heightfield, 4-ring Geometry Clipmap, geological strata/snow, 102k barycentric spruces.
- `xr-env-clouds`: Subtractive threshold altitude strip, dual-scale 4-channel carving, exponential depth moment shadow map, `2×2` checkerboard raymarch + wind-compensated temporal resolve.
- `xr-env-water`: Unified `limitAt` water plane (`y = 0`), `0.45×` mirrored terrain & cloud passes, distance-LOD anisotropic ripples, Fresnel blending.
- `xr-env-sky-atmosphere`: Continuous sun/moon ephemeris, 8 km high cirrus, silhouette-aware bilateral upsample, 10-step god-rays, ACES display transform.

## 1. Multi-Pass Frame Execution Order & Lazy Scheduling

Never run every pass unconditionally every frame. Follow this exact dependency graph and dirty-key schedule:

1. **`profile` Upload (`1×128 RGBA8`)**: Recompute on CPU **only** when `[stratus, storm]` changes.
2. **`weather` Pass (`512×512`, `REPEAT`)**: Draw **only** when `[seed, blend]` changes.
3. **`shadow` Pass (`384×384` + `generateMipmap`, `REPEAT`)**: Draw **only** when shading parameters change, wind drifts `> 0.045 km` (`45 m`), or `(frame % 12 === 0 && distance !== shadowOffset)`.
4. **Optional Reflection Passes (`0.45×` cloud size)**: Run **only** when `terrain && eye.y < 2.4 && pitch < atan(fy)`:
   - `terrain` -> `mirror` (`eye.y` negated, `uView` Y-column negated, `uReflection = true`).
   - `march` -> `reflected` (`uSurface = mirror.texture`).
5. **Primary `terrain` Pass (`width × height`, `NEAREST` + `DEPTH_COMPONENT24`)**:
   - Clear to `vec4(0, 0, 0, 1)` (encoding `48 km` sky distance in `.a`).
   - Draw 4-ring clipmap, then set `uCanopy = true` and draw `320 × 320 × 3` spruce triangles when `|eye.y| < 3.0 km`.
6. **Primary `march` Pass (`tw/2 × th/2` MRT: `RGBA` radiance/transmittance + `RG` rayDepth/surface)**:
   - Evaluate 1 of 4 checkerboard subpixels (`[[0,0], [1,1], [0,1], [1,0]][frame % 4]`).
7. **Temporal `resolve` Pass (`tw × th` MRT)**:
   - Reconstruct full cloud buffer from `3×3` compatible neighbors + wind-compensated `history`, then ping-pong `[history, next] = [next, history]`.
8. **Final `sky` Composite Pass (`width × height` default framebuffer)**:
   - Bilateral `upsample(surface)` + `lake()` / `land` / `highClouds()` + `lowerAir()` + ACES + gamma + dither.
9. **Paused Settling Sleep**:
   - When simulation is paused and camera is idle, render `settling = 12` frames to converge all `2×2` checkerboard subpixels, then **stop issuing WebGL draw calls (`0%` GPU load)** until `invalidate()` is triggered.

## 2. Dynamic Resolution & HDR/LDR Fallback Contracts

- **HDR Detection**: Check `const hdr = Boolean(gl.getExtension('EXT_color_buffer_float'))`.
  - If `hdr === true`: Use `RGBA16F` (`RG16F` for `rayDepth`) with `HALF_FLOAT` and `uRange = 1.0`.
  - If `hdr === false`: Automatically fall back to `RGBA8` (`RG8` for `rayDepth`) with `UNSIGNED_BYTE` and `uRange = 4.0` (dividing linear radiance by `uRange` on write and multiplying by `uRange` on read).
- **Retina / 4K / XR Pixel-Budget Clamping**:
  - Clamp primary canvas DPR: `ratio = Math.min(devicePixelRatio, Math.sqrt(3_200_000 / (clientWidth * clientHeight)))`.
  - Clamp cloud buffer scale (`quality` in `{0.4, 0.67, 1.0}`): `r = Math.min(quality, Math.sqrt(1_850_000 / (width * height)))`, rounding `tw, th` up to **even integers** (`Math.ceil(width * r / 2) * 2`).
  - Scale raymarch step factor inversely with quality: `uStep = quality < 0.5 ? 1.58 : quality < 0.8 ? 1.05 : 0.76`.

## 3. XR / Spatial / Stereo Headset Adaptation Rules

When targeting **WebXR, PICO Spatial/OpenXR, or Unity XR**:

1. **Per-Eye Temporal History Buffers**: Allocate separate `[historyLeft, historyRight]` ping-pong targets. Sharing a single history buffer across left and right stereo views corrupts `uRelativeMotion` reprojection by the interpupillary distance (`~64 mm`).
2. **True `3×3` Camera Basis / Asymmetric Frustum**: Replace symmetric `uScale = [fy * aspect, fy]` with WebXR's per-eye asymmetric tangent bounds `(tanLeft, tanRight, tanDown, tanUp)` so peripheral stereo FOV aligns accurately.
3. **Stereo-Consistent Water Reflections**: Project water reflection lookups using each eye's mirrored view basis rather than monocular screen `uv` so reflected mountains sit at true optical depth behind the water plane without binocular rivalry.

## 4. Anti-Regression Quality Gate (Mandatory Pre-Delivery Checks)

Before delivering any generated scene, verify none of these regressions exist:

- [ ] **GLSL ES 3.00 Precision**: `precision highp sampler2D;` and `precision highp sampler3D;` are explicitly declared in fragment shaders.
- [ ] **No Smooth Plastic Hills**: Heightfield includes explicit hero massifs AND 7-octave zero-contour crags (`periods 16..1024`) plus `24%` `dFdx/dFdy` facet normal mixing.
- [ ] **No Floating Giant Triangle Trees**: Spruces use 17 m grid spacing, 1 triangle/tree, exact barycentric triangle grounding, and shrink to `0` across `1.7–2.7 km`.
- [ ] **No Washed-Out Grey Clouds**: Aerial perspective is applied **once after** the raymarch loop, never inside each step; carving uses dual scales (`9/32` and swizzled `35/32`).
- [ ] **No Mountain Silhouette Halos**: Both `resolve` and `upsample` weight neighbors by `compatibility(surface, dist)`.
- [ ] **Default Hero Camera**: Positioned near lake surface (`x = 0, y = 0.055 km, z = 0, pitch = +0.31 rad, fov = 62°`) framing flanking peaks, lake reflection, and towering clouds simultaneously.

## Reference Pipeline & Presets

Read [references/pipeline-and-presets.md](./references/pipeline-and-presets.md) for the complete WebGL 2 uniform auto-binder, FBO allocator, and calibrated weather presets (`cumulus`, `cirrus`, `overcast`, `storm`, `sunset`).

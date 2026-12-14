---
name: xr-env-clouds
description: >-
  Implement real-time volumetric cloudscapes for XR and WebGL2 environments using dual-layer
  subtractive altitude threshold strips, orthogonal dual-plane 3D domain warping, dual-scale
  4-channel Worley carving, exponential depth moment shadow maps, dual-attenuation
  multi-scattering, and 2x2 checkerboard motion-compensated temporal reconstruction. Use when
  building volumetric clouds, overcast/storm decks, lightning, or cloud shadow systems.
---

# XR Environment Skill: Real-Time Volumetric Cloudscapes (`xr-env-clouds`)

Physically consistent real-time volumetric clouds at 60–90 FPS require avoiding five common mistakes: (1) multiplicative vertical profiles, (2) single-scale erosion, (3) applying aerial fog inside every ray step, (4) naive depth-unaware spatial upsampling across mountain silhouettes, and (5) uncompensated wind drift during temporal reprojection.

## 1. Subtractive Dual-Layer Altitude Threshold Strip (`uProfile`, `1×128 RGBA8`)

Do **not** store vertical density multipliers in `uProfile`. Store **subtractive coverage thresholds** for two distinct atmospheric decks (`0..4.8 km`):

- `R` (`lower`): Lower cumulus/stratus deck threshold (`base = 1.08 - 0.25*storm`, `peak = 1.44 - 0.31*storm`, `end = 3.48 - 1.42*stratus + 0.64*storm`, `min = 0.42 - 0.025*storm`).
- `G` (`upper`): Upper cloud deck threshold (`base = 3.54`, `peak = 3.80`, `end = 4.78`, `min = 0.44`).
- `B` (`softness`): Post-erosion smoothstep width (`0.97 - 0.12 * stratus`).
- `A` (`weight`): Optical thickness weight (`1.0` below `3.54 km`, `0.53 + 0.23 * storm` above).
- Re-upload this tiny `512-byte` strip on the CPU **only** when `stratus` or `storm` changes.
- Base macro shape evaluation:
  `c = smoothstep(-0.18, 0.18, weatherMap.rg - profile.xy - vec2(0.50 - uCover, 0.66 - uCover * 0.88))`

## 2. Orthogonal 3D Domain Warping & Dual-Scale 4-Channel Carving

1. **Orthogonal Dual-Plane Warp (`warpCloud`)**:
   - Displace world point `p` using two perpendicular `uDisplacement` (`512²`) lookups on `p.xy * (4/32)` and `p.xz * (5/32)`.
   - Scale the shared `X` sum by `1 / sqrt(2) = 0.70710678` so variance is isotropic on all 3 axes, and cap warp amplitude at `0.22 * min(uDetail, 1.0)` so erosion `> 100%` sharpens edges without folding space.
2. **Dual-Scale 4-Channel Carving (`carve`)**:
   - Sample `uVolume` (`96³ RG8`) at **two scales** with axis swizzling to prevent lattice alignment:
     - `billow = textureLod(uVolume, q * (9.0 / 32.0), lod).rg`
     - `fine = textureLod(uVolume, q.zxy * (35.0 / 32.0), max(0.0, lod + 1.55)).rg`
   - Combine all 4 channels via dot products:
     `noise = dot(0.5 - billow, vec2(1.13, 0.53)) + dot(0.5 - fine, vec2(0.34, 0.24))`
   - Carve against macro `shape`:
     `edge = clamp(0.48 + noise, 0.075, 0.96) * uDetail`
     `carved = smoothstep(edge, edge + 0.31 * profile.z, shape) * profile.w`

## 3. Exponential Depth Moment Sunlight Shadow Map (`uShadow`, `384×384` Mipmapped)

- Project world point `p` onto the ground plane along sunlight: `shadowUV(p) = (p.xz - uDrift - p.y * (uSun.xz / max(0.155, uSun.y))) / 32.0`.
- March 32 orthographic steps top-down (`h = 4.8 -> 0.8 km`), accumulating beam transmittance `T *= exp(-extinction * ds)` and transmittance-weighted absorption height `depth = mix(depth, h, T^4)`.
- Store `frag = vec4(exp(-1.7 * depth), T, 0.0, 1.0)` and call `gl.generateMipmap(gl.TEXTURE_2D)`.
- Query anywhere in 3D space (clouds, mountains, trees, lake, god-rays) with **one** mip-filtered lookup:
  `s = textureLod(uShadow, shadowUV(p), 0.7).rg; shadow = mix(1.0, min(1.0, max(s.g, s.r * exp(1.7 * p.y))), 0.92);`
- **Lazy Throttling**: Re-render `uShadow` only when lighting parameters change, wind drifts `> 45 m`, or every `12` frames.

## 4. Curved Planetary Raymarch & Dual-Attenuation Multi-Scattering

- **Parabolic Planetary Curvature (`radius = 420 km`)**: Solve `eye.y + t*d.y + t²/(2*radius) = H` for `[0.80, 4.80] km` shell bounds, clamping `end` against `limitAt(st, rd)` (terrain & water surface distance) and `32 km` max horizon.
- **Deterministic Coarse Skip + Blue-Noise Jittered Fine Steps**:
  - Keep `4×` empty-space probes **un-jittered** (`t + 0.5 * skip`) so temporal random phase changes never skip an entire cloud bank across frames.
  - Jitter only fine integration samples: `sampleT = t + mix(0.28, 0.72, rnd) * stepLen`.
- **Dual-Attenuation Scattering (`sunlightAt`)**:
  - 5-step local visibility optical depth `tau` (`stepLen = 0.072`, `* 1.95` growth) + macro `cloudShadow(world + uSun * 0.48)`.
  - Split direct and multiple-scattered transmittance:
    - `direct = exp(-tau) * mix(0.35, 1.0, shadow)`
    - `scatter = exp(-0.24 * tau) * mix(0.57, 1.0, shadow)`
  - Dual Henyey-Greenstein phase lobes (`g0 = 0.8`, `g1 = 0.533`) with extinction-dependent `1/π` Lambertian backscatter floor:
    - `p0 = max(hg(0.8, mu), (1.0 / PI) * smoothstep(0.028, 0.62, rho))`
    - `p1 = hg(0.533, mu) * (0.38 + 0.62 * rho)`
    - `sun = uLight * (p0 * direct * 5.2 + p1 * scatter * 2.7)`
- **Single Post-Loop Aerial Perspective**:
  - Never blend sky fog inside the 192-step loop (which washes out internal cloud contrast). Evaluate aerial perspective **once** after the loop at transmittance-weighted mean depth `depth / max(0.001, 1.0 - T)`.

## 5. `2×2` Checkerboard & Wind-Compensated Temporal Reconstruction (`resolve`)

- Raymarch only `1/4` of cloud pixels per frame (`uTile` cycles `[0,0], [1,1], [0,1], [1,0]`), outputting MRT `frag = (radiance / uRange, T)` and `rayDepth = ((1 - T) * sqrt(sat(depth / 32)), surface / 48)`.
- In `resolve`, gather the `3×3` quarter-res neighborhood gated by `compatibility(surface, 48.0 * depths.g)` so mountain silhouettes never bleed sky clouds onto foreground rock.
- Reproject using **wind-relative motion** `uRelativeMotion = (eye - drift) - (prevEye - prevDrift)`:
  `d = dir * depth + uRelativeMotion` -> `oldUV = project(d, uPreviousView, uPreviousScale)`.
- Clamp history to `[lo, hi]` of compatible neighbors and blend with `(exact ? 0.57 : 0.91) * uHistoryWeight * confidence`.

## Reference Shaders

Read [references/volumetric-clouds-pipeline.md](./references/volumetric-clouds-pipeline.md) for the complete GLSL ES 3.00 and CPU profile strip implementation.

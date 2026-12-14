---
name: xr-env-noise
description: >-
  Synthesize tileable 2D/3D procedural noise textures on the CPU for real-time XR and WebGL2
  natural environments, including periodic Perlin gradient fields, reverse-sphere-splatted 3D
  Worley erosion volumes, 4-channel multi-octave displacement maps, and progressive
  best-candidate blue-noise jitter masks. Use when building procedural clouds, terrain, water,
  or atmosphere without external texture assets.
---

# XR Environment Skill: Procedural Periodic Noise & Blue-Noise Baking (`xr-env-noise`)

Real-time volumetric and terrain shaders in XR/WebGL2 must keep inner raymarch and fragment loops restricted to hardware-filtered texture lookups—never computing multi-octave procedural noise analytically per ray step. This skill defines the exact CPU-side texture synthesis contracts that power cloud carving, weather masks, rock strata, water ripples, and temporal ray jitter with **zero external image files** and **zero tile-seam artifacts**.

## Required Texture Outputs & Memory Contracts

Bake once at startup and upload with `gl.REPEAT`:

| Texture Uniform | Dimensions & Format | Filtering & Wrap | Channel Semantics |
| :--- | :--- | :--- | :--- |
| `uVolume` | `96×96×96` `RG8` (`TEXTURE_3D`) | `LINEAR_MIPMAP_LINEAR` / `LINEAR`, `REPEAT` | `R`: Billowy base shape (`2` Perlin octaves + `3` inverted Worley F1 octaves). `G`: High-frequency detail erosion (contrast-boosted mix of `16³` and `32³` Worley F1). |
| `uDisplacement` | `512×512` `RGBA8` (`TEXTURE_2D`) | `LINEAR_MIPMAP_LINEAR` / `LINEAR`, `REPEAT` | `R, G, B, A`: 4 independent 6-octave periodic 2D Perlin fields (`cells = 8 << i`, amplitude `0.59 * 0.56^i`, centered at `0.5`). Reused across climate maps, 3D cloud domain warp, rock strata, cirrus shear, and water waves. |
| `uBlue` | `128×128` `R8` (`TEXTURE_2D`) | `NEAREST` / `NEAREST`, `REPEAT` | Progressive best-candidate toroidal blue-noise ranks `[0..255]`, advanced per frame via the golden ratio conjugate `fract(blue + frame * 0.618033989)`. |

## Critical Implementation Rules

1. **Sample Texel Centers (`(x + 0.5) * step`) with Repeated Border Gradients**:
   - Allocate lattice gradients of size `(cells + 1)^D` where border index `x == cells` copies `x % cells`.
   - Evaluate at `(x + 0.5) * (cells / size)`. Sampling at `x / size` instead of texel centers creates a 1-texel spacing jump across `gl.REPEAT` boundaries that appears as visible grid lines in clouds and water waves.
2. **Use Reverse Sphere Splatting for 3D Worley F1 (`O(N)` instead of `27×` per Voxel)**:
   - Never loop over `96³ × 27 = 23.8M` cell distances in JavaScript.
   - Instead, initialize `dist` buffer to `r² = (side / cells)²`, iterate over each feature point `(cx, cy, cz)`, and splat squared distances only onto voxels inside its wrapped bounding sphere of radius `r = side / cells`. Then invert: `1 - sqrt(dist[i]) / radius`. This finishes `96³` multi-octave baking in `< 60 ms`.
3. **Additive Perlin + Worley Base Mixing (Not Multiplicative Collapse)**:
   - Accumulate `shape` starting from `0` with zero-mean Perlin (`cells=4, amp=0.64` + `cells=8, amp=0.25`) plus positive inverted Worley F1 (`[4, 0.57]`, `[8, 0.29]`, `[16, 0.14]`), clamped to `[0, 255]`.
   - For channel `G` (fine erosion), contrast-stretch the `16³` and `32³` inverted Worley mix around `0.5`: `0.5 + 1.24 * (mix(w16, w32, 0.35) - 0.5)`.
4. **Two-Half Progressive Best-Candidate Blue Noise**:
   - Place low ranks (`0..127`) first into a toroidal `11×11` Gaussian energy field (`sigma = 1.5`), reset energy at `n / 2`, and place high ranks (`255..128`) in reverse. Use `96` random pool candidates per step.
   - Always bind `uBlue` with `gl.NEAREST`—linear filtering destroys high-frequency blue-noise spectral properties.

## Reference Implementation

Read [references/noise-baking-reference.md](./references/noise-baking-reference.md) for the complete, verified JavaScript implementation of `makeNoiseTextures(gl)`.

## Validation Checklist

- Verify `GLSL ES 3.00` shaders declare `precision highp sampler3D;` and `precision highp sampler2D;` (omitting `sampler3D` precision fails compilation on ANGLE/WebGL2).
- Verify tiling continuity by rendering `textureLod(uDisplacement, uv * 3.0, 0.0)`—there must be zero visible seam at `uv = 1.0`.

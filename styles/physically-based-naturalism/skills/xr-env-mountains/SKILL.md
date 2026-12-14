---
name: xr-env-mountains
description: >-
  Generate physically-grounded procedural alpine mountain ranges, glacial valley basins, Geometry
  Clipmap terrain meshes, sloped geological rock/snow shaders, and barycentric-grounded spruce
  forest canopies for XR and WebGL2 environments. Use whenever creating mountains, valleys,
  landscapes, terrain LOD clipmaps, or procedural forest vegetation.
---

# XR Environment Skill: Procedural Alpine Mountains & Spruce Canopy (`xr-env-mountains`)

Naive procedural terrains look like smooth "plastic hills" with painted white tops and floating triangle trees. Physically consistent alpine terrain requires **four coupled techniques**: (1) intentional hero massif composition + deep multi-octave zero-contour crag folding, (2) a stationary-snapped 4-ring Geometry Clipmap, (3) facet-mixed geological strata & slope-coupled snow shading, and (4) high-density single-triangle micro-spruces that shrink smoothly into the forest albedo.

## 1. Heightfield Synthesis (`1536×1536 R32F`, `64 km` Periodic Span)

All units are **kilometers (`km`)**, with `y = 0.0` at lake level (`cell = 64 / 1536 = 0.04167 km`).

1. **Phase-Shifted Periodic Lattice Noise**:
   - Offset each octave's lattice coordinates by `offset * (0.173, 0.317)` so no world point is a simultaneous zero of all octaves.
2. **Two-Stage Domain Warping + Explicit Hero Massifs**:
   - Warp `(x, z)` by 4 octaves (`periods 4, 8, 16, 32`) into `(u, v)`.
   - Inside central radius `r² < 529` (`r < 23 km`), carve the glacial lake trough (`basin < 0` near centerline) and **explicitly place sheared conical peaks** around the viewer (`massif(u, z, peak, shear) = peak - sqrt(0.41 * (u + z*shear)² + 0.255 * z²)` with peaks `2.1–3.0 km`). Never rely purely on random noise for hero skyline framing.
3. **7-Octave Zero-Contour Crag Folding (`periods 16..1024`)**:
   - Warp `(u, v)` a second time into `(px, pz)` using `period 16 & 32` noise.
   - Fold gradient zero-contours across **7 fine octaves** (`-0.59|n16| - 0.35|n32| - 0.207|n64| - 0.116|n128| - 0.069|n256| - 0.036|n512| - 0.017|n1024|`).
   - Attenuate crags near lake level (`crags * (0.08 + 0.94 * smooth((h + 0.1) / 1.67))`) so high crests are razor-sharp while shorelines remain gentle.

## 2. Stationary 4-Ring Geometry Clipmap (`strides 1, 2, 4, 8`, `extent = 176`)

- **Single VAO Draw**: Pack all 4 rings (`stride = 1, 2, 4, 8`) into one `Int16Array` VBO (`(x * stride, z * stride, stride)`) and `Uint32Array` index buffer; skip inner `extent / 2` cells for `stride > 1`.
- **Crack-Free Perimeter Snapping**:
  - Snap perimeter vertices (`|j| == extent` or `|i| == extent`) to even indices (`i - (i & 1)`) at mesh build time so outer ring edges share exact vertices with the next coarser ring.
  - Snap the clipmap center in the vertex shader to the **coarsest grid** (`floor(eye.xz / (uCell * 8.0) + 0.5) * 8.0`) so height samples stay world-stationary without vertex swimming.
  - Morph fine vertex elevations smoothly onto their parent edge midpoint across `[0.70, 0.94]` of the ring radius.
- **Upload `uHeights` with `gl.NEAREST`**: Because vertex positions align to exact grid texel centers (`grid + 0.5`), `R32F` with `NEAREST` works in WebGL 2 Core without requiring `OES_texture_float_linear`.

## 3. Facet-Mixed Geological Strata & Slope-Shedding Snow

Avoid smooth heightmap-only normals and flat elevation snowlines:

1. **Geometric Facet Normal Mixing**:
   - Compute screen-space triangle face normal `face = normalize(cross(dFdx(worldPos), dFdy(worldPos)))` and blend `24%` into the smooth central-difference normal `n`. This creates crisp chiseled rock facets.
2. **Altitude-Tilted Strata Coordinates**:
   - Sample `uDisplacement` (`512²` periodic Perlin) at tilted coordinates `q = p.xz + p.y * vec2(0.57, 0.33)` across 3 cascaded scales (`folds` at `0.26×`, `rock` at `1.52×`, `grain` at `7.5×`) to produce realistic diagonal sedimentary/metamorphic rock bands and talus streaks.
3. **Normal-Coupled Snow & Cliff Exposure**:
   - `cap = p.y + 0.39 * n.y + 0.54 * folds.b + 0.23 * rock.z + 0.18 * grain.x`
   - `snow = smoothstep(1.66, 2.24, cap) * smoothstep(0.32, 0.68, n.y + 0.29 * rock.x)`
   - Steep vertical cliffs (`n.y` small) automatically shed snow, exposing dark granite veins underneath.
4. **10-Step Geometric Horizon Self-Shadowing (`terrainLight`)**:
   - March 10 exponentially growing steps (`t = 0.085`, `t *= 1.68`) toward `uSun`, tracking max horizon slope `(relief(q.xz) - q.y - 0.035) / t`, multiplied by `cloudShadow(p)`.
5. **Linear Ray-Distance Alpha Contract**:
   - Output `frag = vec4(light / uRange, distanceKm / 48.0)` into a `NEAREST`-filtered `surface` FBO with hardware `DEPTH_COMPONENT24` Z-buffer (cleared to `vec4(0, 0, 0, 1)` so sky pixels encode `48 km`).

## 4. Barycentric Micro-Spruce Forest Canopy (`102,400` Single-Triangle Trees)

Never render large sparse tree billboards out to 8 km:

- Draw `320 × 320 × 3` vertices (`gl_VertexID`, **1 triangle = 3 vertices per tree**) on a tight **17-meter** (`0.017 km`) jittered grid centered on `eye.xz`.
- **Exact Barycentric Grounding**: Interpolate `h` across the exact same diagonal split (`f.x + f.y < 1.0`) as the terrain mesh triangles so tree trunks never float or sink on steep slopes.
- **Continuous Distance Shrink**: Scale tree size `(0.016 + 0.022 * rand) * (1.0 - smoothstep(1.7, 2.7, distanceKm))` and elevation band `[0.004..0.028]` to `[0.59..0.90] km`. Beyond `2.7 km`, trees shrink to zero and dissolve imperceptibly into the matching dark conifer albedo (`vec3(0.019, 0.042, 0.034)`) on the terrain surface.
- In fragment shader, carve serrated pine branches via `fringe = 0.82 + 0.17 * sin(64.0 * crown.y + tint * 3.0)` and `discard` outside `|crown.x| > fringe * (1.0 - crown.y)`.

## Reference Shaders & Code

Read [references/terrain-shaders-and-heightfield.md](./references/terrain-shaders-and-heightfield.md) for the complete heightfield generator, clipmap builder, and vertex/fragment GLSL ES 3.00 code.

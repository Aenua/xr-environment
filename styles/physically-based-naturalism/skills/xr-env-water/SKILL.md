---
name: xr-env-water
description: >-
  Render realistic planar-reflected alpine lakes and water bodies in XR and WebGL2 environments,
  combining unified ray-plane depth limits, low-cost mirrored terrain and volumetric cloud
  passes, distance-LOD anisotropic wind ripples, shoreline sky-leak suppression, cloud-shadowed
  water absorption, and Schlick Fresnel blending. Use when adding lakes, fjords, calm seas, or
  reflective water planes to procedural scenes.
---

# XR Environment Skill: Planar-Reflected Alpine Lakes & Wind Waves (`xr-env-water`)

Realistic open-world water in a volumetric environment must reflect **both** distant mountains and dynamic 3D clouds without shoreline sky leaks, distant wave shimmering, or cloud/mist bleeding below the water plane.

## 1. Unified Analytic Water Depth Contract (`limitAt`)

Place the water surface at `y = 0.0 km` (terrain below `0.0` is discarded in `terrainGLSL`). Share one unified ray-distance limit across **every** pass (primary cloud raymarch, temporal reconstruction, lower-air mist, and sky/water compositing):

```glsl
float limitAt(vec2 st, vec3 d) {
    float surface = textureLod(uSurface, st, 0.).a * 48.0;
    if (uTerrain && !uReflection && d.y < 0.0) {
        surface = min(surface, eye.y / -d.y);
    }
    return surface;
}
```

- When `land.a >= 0.99` (no terrain above `y = 0` blocked the ray) AND `uTerrain && d.y < 0.0 && surface < 45.0`, the pixel hits the lake at exact linear distance `distanceKm = eye.y / -d.y`.
- Because `march` and `lowerAir` both terminate at `limitAt`, low clouds and god-rays stop cleanly on top of the lake surface rather than rendering through the water.

## 2. Low-Cost `0.45×` Mirrored Virtual Camera Pass

Only execute reflection passes when visible (`uHasReflection = terrain && eye.y < 2.4 && pitch < atan(fy)`):

1. **Mirror Eye & View Basis**:
   - `mirrorEye = [eye.x, -eye.y, eye.z]`
   - Negate the middle (`Y`) row of the `3×3` camera basis: `mirrorView = view.map((v, i) => i % 3 === 1 ? -v : v)`.
   - Set `uReflection = true` and allocate `mirror` (`surface` kind) and `reflected` (`cloud` kind) FBOs at **`0.45×`** of the cloud target resolution (`mw = ceil(tw * 0.45)`, `mh = ceil(th * 0.45)`).
2. **Clipped Reflected Volumetric March**:
   - First draw `passes.terrain` into `mirror` (terrain discards `p.y < 0.0`, so underwater lakebed never blocks the virtual camera beneath `y = 0`).
   - Bind `uSurface = mirror.texture` and draw `passes.march` into `reflected` with `1.65×` coarser step multiplier (`uStep * 1.65`) and deterministic `0.5` ray phase (no temporal resolve pass needed for water reflections because wave normal perturbation naturally filters coarse steps!).

## 3. Anisotropic Distance-LOD Wind Ripples & Shoreline Leak Prevention

1. **Explicit Mipmap LOD Selection**:
   - Compute `lod = clamp(log2(max(0.01, distanceKm * 1.35)), 0.0, 6.0)` before sampling `uDisplacement`. Without explicit `log2(distance)` LOD clamping, water ripples alias into noisy horizontal shimmer near the horizon (especially severe in XR stereo headsets).
2. **Anisotropic Dual-Octave Counter-Drift**:
   - Stretch waves cross-wind (`vec2(0.81, 3.75)` and `vec2(2.06, 8.3)`) with counter-scrolling time drift `drift = uTime * vec2(0.013, -0.024)` and `-1.65 * drift` to mimic interfering capillary wind waves without directional scrolling repetition.
3. **One-Texel Shoreline Half-Space Guard**:
   - Perturb screen UV: `coord = uv + wave * vec2(0.018, 0.051) * (1.0 + uStorm) * smoothstep(0.0, 0.13, -d.y)`.
   - Shift `coord.y -= 0.8 / float(textureSize(uMirror, 0).y)`. Sampling 0.8 texels inside the reflected half-space ensures shoreline ripples never sample empty sky pixels underneath the mountain waterline!

## 4. Cloud-Shadowed Water Body & Wave-Tilted Schlick Fresnel

- Modulate deep glacial turquoise-navy water (`mix(vec3(0.002, 0.006, 0.013), vec3(0.014, 0.079, 0.097), uDay)`) by `0.73 + 0.27 * cloudShadow(vec3(p.x, 0.0, p.y))` so cloud shadows visibly darken patches of the lake.
- Composite reflected clouds over reflected land/sky (`cloud.rgb * uRange + cloud.a * bg`) and blend with deep water via wave-tilted Schlick Fresnel:
  `fresnel = 0.022 + 0.978 * pow(sat(1.0 + d.y + 0.04 * wave.y), 5.0)`.

## Reference Shader

Read [references/lake-reflection-shader.md](./references/lake-reflection-shader.md) for the complete GLSL ES 3.00 `lake()` function and host mirror-pass setup.

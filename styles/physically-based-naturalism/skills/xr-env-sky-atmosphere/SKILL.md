---
name: xr-env-sky-atmosphere
description: >-
  Synthesize analytic day/dusk/night sky domes, continuous sun-to-moon ephemeris, 8 km
  wind-sheared high cirrus veils, discontinuity-aware bilateral cloud upsampling, lower-air
  crepuscular god-rays, and ACES-shoulder display tonemapping for XR and WebGL2 scenes. Use
  when building skyboxes, atmospheric scattering, god-rays, night starfields, or final HDR
  scene compositing.
---

# XR Environment Skill: Analytic Atmosphere, High Cirrus, God-Rays & Compositing (`xr-env-sky-atmosphere`)

The final full-resolution pass unifies sky radiance, high-altitude cirrus, opaque mountains, planar water, lower-air light shafts, and upsampled volumetric clouds in linear HDR space before applying a smooth-shoulder display transform.

## 1. Continuous Sun-to-Moon Ephemeris (`daylight(hour)`)

Maintain **one coherent dominant directional light (`uSun`, `uLight`)** across all 24 hours so shadows never pop or invert abruptly at nightfall:

- `a = PI * (hour - 6) / 12`, `solar = 1.08 * sin(a)`.
- `night = 1 - smooth(-0.32, -0.09, solar)`.
- Smoothly lift the moon as the sun sets: `alt = mix(solar, -solar, night)`, `az = -0.71 * cos(a)`.
- Derive `day`, `bright`, and `cool` smoothsteps from `sin(solar)` to shift `uLight` continuously from cool moonlit blue (`[0.027, 0.038, 0.070]`), through fiery sunset amber, to crisp noon daylight (`[1.08, 1.00, 0.91]`).

## 2. Analytic Sky Dome, Solar Corona & Procedural Starfield (`atmosphere`)

- **Exponential Horizon Falloff**: Blend deep zenith (`vec3(0.034, 0.175, 0.44)` day / `vec3(0.006, 0.012, 0.034)` night) with bright horizon (`vec3(0.71, 0.91, 1.10)`) via `exp(-5.4 * pow(max(0.0, d.y), 0.91))`—much more realistic than linear `d.y` interpolation.
- **Dusk Forward Belt**: Inject warm sunset horizon scatter `vec3(1.48, 0.46, 0.115) * (0.52 + mu^5)` plus an elevated `h = 0.2` crimson band when `uSun.y` is near `[-0.24, 0.04]`.
- **Triple-Lobe Solar Corona & Disk**:
  `glow = 0.18 * mu^7 + 0.42 * mu^76 + 0.65 * mu^560` + crisp disk `16.0 * smoothstep(0.999933, 0.999968, mu)`.
- **Procedural Night Stars**: Project `d.xz / (1.0 + h) * 280.0` onto a hashed cell grid with radial Gaussian falloff `exp(-45.0 * r²)` gated by `uNight`.

## 3. 8 km Wind-Sheared High Cirrus Veil (`highClouds`)

- Intersect upper sky rays (`d.y > 0.001`) with an `8.0 km` altitude plane moving at `1.6×` wind drift:
  `p = eye.xz + (8.0 - eye.y) * d.xz / (d.y + 0.04) - uDrift * 1.6`.
- Rotate into a `~26°` wind-sheared basis `s = vec2(p.x + 0.49*p.y, p.y - 0.49*p.x)` and curl-warp anisotropic stretched `uDisplacement` fibers (`s * vec2(0.009, 0.058)`).

## 4. Discontinuity-Aware Bilateral Cloud Upsampling (`upsample`)

Never use raw hardware `texture(uClouds, uv)` across mountain silhouettes:

- Gather the `2×2` bilinear cloud texels from `uClouds` and their stored surface limits `uResolvedDepth.g * 48.0`.
- Multiply bilinear weights `w.x * w.y` by `compatibility(surface, dist)`.
- If all 4 neighbors lie on the opposite side of a depth edge (`mass <= 0.001`), fall back to the single closest-depth texel `closest`. This completely eliminates glowing cloud halos around dark mountain peaks.

## 5. Lower-Air Crepuscular Rays & Smooth-Shoulder Display Transform

- **10-Step Blue-Noise Jittered Lower Air (`lowerAir`)**:
  - For rays below `d.y < 0.47` when `eye.y < 0.975 km`, march 10 jittered steps up to `min(surface, 19.0 km)`, accumulating `lit += cloudShadow(p)` (and `uWeather.r` storm rain curtains when `uStorm > 0.01`).
  - Add forward-peaked sun shafts `uLight * (0.08 + 0.37 * mu^6) * (lit * 0.1 - 0.35) * fade * (len / 19.0)` **before** compositing foreground cloud transmittance (`clouds.rgb * uRange + clouds.a * lowerAir(...)`).
- **ACES Filmic Shoulder + Anti-Banding Grain**:
  - Apply Narkowicz ACES curve `(c * (2.51*c + 0.03)) / (c * (2.43*c + 0.59) + 0.14)`, gamma `1 / 2.2`, subtle radial vignette, and `(hash21(gl_FragCoord.xy) - 0.5) / 255.0` dither grain to prevent 8-bit sky banding.

## Reference Code

Read [references/sky-and-compositing.md](./references/sky-and-compositing.md) for complete `daylight()` JS ephemeris and `skyGLSL` fragment code.

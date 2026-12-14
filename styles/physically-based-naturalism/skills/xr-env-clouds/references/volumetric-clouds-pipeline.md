# Reference: Volumetric Cloud Shaders, Altitude Strip & Temporal Reconstruction

## 1. CPU Subtractive Altitude Threshold Strip (`heightStrip`)

```javascript
const clamp = (x, min = 0, max = 1) => Math.max(min, Math.min(max, x));
const mix = (a, b, t) => a + (b - a) * t;
function smooth(lo, hi, x) {
  const t = clamp((x - lo) / (hi - lo));
  return t * t * (3 - 2 * t);
}

export function heightStrip(stratus, storm) {
  const strip = new Uint8Array(4 * 128);
  function threshold(h, base, peak, end, minimum) {
    if (h <= base || h >= end) return 1;
    const foot = 1 - smooth(base, peak, h);
    const top = Math.pow(clamp((h - peak) / (end - peak)), 1.33);
    return mix(minimum, 1, foot + top);
  }
  for (let i = 0; i < 128; ++i) {
    const h = ((i + 0.5) * 4.8) / 128;
    const lower = threshold(
      h,
      1.08 - 0.25 * storm,
      1.44 - 0.31 * storm,
      3.48 - 1.42 * stratus + 0.64 * storm,
      0.42 - 0.025 * storm
    );
    const upper = threshold(h, 3.54, 3.8, 4.78, 0.44);
    const weight = h < 3.54 ? 1 : 0.53 + 0.23 * storm;
    strip.set([lower, upper, 0.97 - stratus * 0.12, weight].map(x => Math.round(x * 255)), i * 4);
  }
  return strip;
}
```

## 2. Shared Uniforms, Shadow Projection & Compatibility (`sharedGLSL`)

```glsl
precision highp float;
precision highp int;
precision highp sampler2D;
precision highp sampler3D;
in vec2 uv;
layout(location=0) out vec4 frag;
uniform sampler2D uDisplacement, uWeather, uProfile, uBlue, uShadow, uSurface;
uniform sampler3D uVolume;
uniform float uTime, uDay, uNight, uStorm, uCirrus, uDensity, uCover, uOffset;
uniform vec4 uLightning;
uniform float uSeed, uDetail, uStep, uFrame, uRange;
uniform vec3 uSun, uLight, eye;
uniform vec2 uDrift, uScale, uPreviousScale;
uniform mat3 uView, uPreviousView;
uniform int uMode;
uniform bool uReflection, uTerrain;
const float PI = 3.14159265359;
const float TOP = 4.8;

float sat(float v) { return clamp(v, 0., 1.); }
float sq(float v) { return v * v; }
vec3 ray(vec2 coord) { return normalize(uView * vec3((2. * coord - 1.) * uScale, 1.)); }
vec2 project(vec3 d, mat3 view, vec2 scale) {
    vec3 local = d * view;
    return .5 + .5 * local.xy / (max(local.z, .0001) * scale);
}
vec4 field(vec2 p) { return textureLod(uDisplacement, p, 0.); }

float limitAt(vec2 st, vec3 d) {
    float surface = textureLod(uSurface, st, 0.).a * 48.;
    if (uTerrain && !uReflection && d.y < 0.) surface = min(surface, eye.y / -d.y);
    return surface;
}
float compatibility(float a, float b) {
    float threshold = .16 + .045 * min(a, b);
    return 1. - smoothstep(threshold, 3. * threshold, abs(a - b));
}
vec2 lightSlope() { return uSun.xz / max(.155, uSun.y); }
vec2 shadowUV(vec3 p) { return (p.xz - uDrift - p.y * lightSlope()) / 32.; }
float cloudShadow(vec3 p) {
    vec2 s = textureLod(uShadow, shadowUV(p), 0.7).rg;
    return mix(1., min(1., max(s.g, s.r * exp(1.7 * p.y))), .92);
}
```

## 3. Weather, Density Carving, Shadow Moment, Raymarch & Reconstruction (`clouds.js`)

```glsl
// --- Density & Carving ---
vec2 sampleShape(vec3 p, out vec4 profile) {
    vec2 map = textureLod(uWeather, p.xz / 32., 0.).rg;
    profile = textureLod(uProfile, vec2(.5, p.y / TOP), 0.);
    vec2 bias = vec2(.50 - uCover, .66 - uCover * .88);
    vec2 c = smoothstep(vec2(-.18), vec2(.18), map - profile.xy - bias);
    return c * (1. - smoothstep(.97, 1., profile.xy));
}
vec3 warpCloud(vec3 p, float lod) {
    vec2 xy = textureLod(uDisplacement, p.xy * (4. / 32.) + .1, lod).rg - .5;
    vec2 xz = textureLod(uDisplacement, p.xz * (5. / 32.) + .37, lod).ba - .5;
    vec3 offset = vec3((xy.x + xz.x) * .70710678, xy.y, xz.y);
    return p + offset * (.22 * min(uDetail, 1.));
}
float carve(vec3 p, float shape, vec4 profile, float lod) {
    if (uMode == 1) return shape * profile.w;
    float smallLod = max(0., lod + 1.55);
    vec3 q = uMode == 2 ? p : warpCloud(p, smallLod);
    q.y -= .13 * uOffset;
    q.x += .09 * uOffset;
    vec2 billow = textureLod(uVolume, q * (9. / 32.), lod).rg;
    vec2 fine = textureLod(uVolume, q.zxy * (35. / 32.), smallLod).rg;
    float noise = dot(.5 - billow, vec2(1.13, .53)) + dot(.5 - fine, vec2(.34, .24));
    float edge = clamp(.48 + noise, .075, .96) * uDetail;
    float carved = smoothstep(edge, edge + .31 * profile.z, shape);
    return carved * profile.w;
}
float density(vec3 p, float lod) {
    if (p.y < .8 || p.y > TOP) return 0.;
    vec4 strip;
    vec2 c = sampleShape(p, strip);
    float base = max(c.x, c.y);
    return base > .001 ? carve(p, base, strip, lod) : 0.;
}

// --- Orthographic Shadow Moment Pass (384x384) ---
void shadowMain() {
    float T = 1., depth = TOP, dy = 4.0 / 32.;
    vec2 slope = lightSlope();
    float ds = dy * length(vec3(slope, 1.));
    for (int i = 0; i < 32; ++i) {
        float h = TOP - (float(i) + .5) * dy;
        vec2 xz = uv * 32. + slope * h;
        float extinction = density(vec3(xz.x, h, xz.y), 1.45) * uDensity;
        T *= exp(-extinction * ds);
        depth = mix(depth, h, sq(sq(T)));
        if (T < .002) break;
    }
    frag = vec4(exp(-1.7 * depth), T, 0., 1.);
}

// --- Quarter-Pixel Raymarch Pass (marchGLSL) ---
// Outputs: frag = vec4(radiance / uRange, T), rayDepth = vec2((1.-T)*sqrt(sat(depth/32.)), surface/48.)
// See SKILL.md sections 4 & 5 for full sunlightAt(), deckInterval(), and reconstructGLSL.
```

### Temporal Checkerboard Reconstruction (`reconstructGLSL`)

```glsl
uniform sampler2D uCurrent, uHistory, uRayDepth, uPreviousDepth;
uniform vec2 uTargetSize, uTile;
uniform vec3 uRelativeMotion;
uniform float uHistoryWeight;
uniform bool uValid;
layout(location=1) out vec2 resolvedDepth;

void main() {
    vec3 dir = ray(uv);
    float surface = limitAt(uv, dir);
    vec2 samplePixel = (gl_FragCoord.xy - .5 - uTile) * .5;
    ivec2 center = ivec2(floor(samplePixel + .5));
    ivec2 bound = textureSize(uCurrent, 0) - 1;
    vec4 lo = vec4(1e4), hi = vec4(-1e4), sum = vec4(0.), closest = vec4(0., 0., 0., 1.);
    float mass = 0., weighted = 0., best = 1e5;

    for (int y = -1; y <= 1; ++y) for (int x = -1; x <= 1; ++x) {
        ivec2 q = clamp(center + ivec2(x, y), ivec2(0), bound);
        vec2 depths = texelFetch(uRayDepth, q, 0).rg;
        vec4 c = texelFetch(uCurrent, q, 0);
        vec2 diff = abs(vec2(q) - samplePixel);
        float error = abs(48. * depths.g - surface);
        float score = error + .01 * dot(diff, diff);
        if (score < best) { closest = c; best = score; }
        float weight = compatibility(surface, 48. * depths.g);
        if (weight < .001) continue;
        lo = min(lo, c); hi = max(hi, c);
        vec2 k = max(vec2(0.), 1. - diff);
        weight *= k.x * k.y;
        sum += c * weight;
        mass += weight;
        weighted += weight * depths.r;
    }

    vec4 fresh = mass > .001 ? sum / mass : closest;
    float depth = mass > .001 && fresh.a < .999
        ? max(.025, 32. * sq(weighted / (mass * (1. - fresh.a))))
        : min(surface, 32.);
    resolvedDepth = vec2(sqrt(sat(depth / 32.)), surface / 48.);
    if (!uValid || mass < .001) { frag = fresh; return; }

    vec3 d = dir * depth + uRelativeMotion;
    vec2 old = project(d, uPreviousView, uPreviousScale);
    if (dot(d, uPreviousView[2]) <= 0. || any(greaterThan(abs(old - .5), vec2(.5)))) {
        frag = fresh; return;
    }
    vec2 previous = textureLod(uPreviousDepth, old, 0.).rg;
    float confidence = compatibility(surface, previous.g * 48.);
    confidence *= 1. - smoothstep(.007, .085, length(uRelativeMotion) / max(.01, depth));
    vec4 history = clamp(textureLod(uHistory, old, 0.), lo, hi);
    bool exact = all(equal(mod(floor(gl_FragCoord.xy), 2.), uTile));
    frag = mix(fresh, history, (exact ? .57 : .91) * uHistoryWeight * confidence);
}
```

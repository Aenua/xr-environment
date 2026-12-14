# Reference: Planar Lake Reflection Pass & Water Surface Shader

## 1. Host Mirror Camera Dispatch (`renderer.js`)

```javascript
// Allocate mirror & reflected targets at 0.45x of cloud resolution (tw, th):
const mw = Math.max(2, Math.ceil(tw * 0.45));
const mh = Math.max(2, Math.ceil(th * 0.45));
const mirror = target(mw, mh, 'surface');    // RGBA16F/RGBA8 + DEPTH_COMPONENT24, NEAREST
const reflected = target(mw, mh, 'cloud');   // RGBA16F/RGBA8 + RG16F rayDepth, LINEAR

// Per-frame dispatch before primary terrain & cloud passes:
const hasReflection = state.terrain && state.y < 2.4 && state.pitch < Math.atan(fy);
values.uHasReflection = hasReflection;

if (hasReflection) {
  values.eye = [state.x, -state.y, state.z];
  values.uView = view.map((v, i) => (i % 3 === 1 ? -v : v));
  values.uReflection = true;
  values.uSurface = mirror.texture;
  draw(passes.terrain, mirror);
  draw(passes.march, reflected);
  // Restore primary camera state
  Object.assign(values, {
    eye: [state.x, state.y, state.z],
    uView: view,
    uReflection: false,
    uSurface: surface.texture
  });
}
```

## 2. Fragment Water Shading (`lake` in `sky.js`)

```glsl
// Perturb the actual reflected image with small, wind-driven water normals.
// The virtual view is rendered from beneath the water plane (y = 0).
vec3 lake(vec3 d, float distanceKm) {
    vec2 p = eye.xz + distanceKm * d.xz;
    float light = cloudShadow(vec3(p.x, .0, p.y));
    float lod = clamp(log2(max(.01, distanceKm * 1.35)), 0., 6.);
    vec2 drift = uTime * vec2(.013, -.024);

    vec2 wave = textureLod(uDisplacement, p * vec2(.81, 3.75) + drift, lod).rg - .5;
    wave += .48 * (textureLod(uDisplacement, p * vec2(2.06, 8.3) - 1.65 * drift, lod + .6).ba - .5);

    vec3 base = mix(vec3(.002, .006, .013), vec3(.014, .079, .097), uDay);
    base *= (.73 + .27 * light) * (1. - .56 * uStorm);

    vec3 haze = mix(vec3(.015, .028, .06), vec3(.30, .46, .66), uDay) * (1. - .73 * uStorm);
    vec3 reflection = haze;

    if (uHasReflection) {
        vec2 coord = uv + wave * vec2(.018, .051) * (1. + uStorm) * smoothstep(.0, .13, -d.y);
        // Sample 0.8 texels inside the visible half-space so shoreline never leaks sky.
        coord.y -= .8 / float(textureSize(uMirror, 0).y);
        vec3 r = ray(coord);
        r.y = -r.y;
        vec4 land = textureLod(uMirror, coord, 0.);
        vec4 cloud = textureLod(uReflected, coord, 0.);
        vec3 bg = land.a < .99 ? land.rgb * uRange : highClouds(r);
        reflection = mix(cloud.rgb * uRange + cloud.a * bg, haze, smoothstep(1.2, 2.4, eye.y));
    }

    float fresnel = .022 + .978 * pow(sat(1. + d.y + .04 * wave.y), 5.);
    return mix(mix(base, reflection, fresnel), haze, 1. - exp(-distanceKm * .019));
}
```

## 3. XR Stereo Headset Note

In stereo WebXR / OpenXR (`left` and `right` eye views):
- Screen-space UV reflection lookup (`coord = uv + wave...`) must be rendered **per eye** (or projected via the mirrored eye's view-projection matrix `project(reflectDir, mirrorViewEye, scaleEye)`) so reflection disparity matches real optical depth (`eye_to_lake + lake_to_mountain`) and causes zero binocular vergence discomfort.

# Reference: Ephemeris, Analytic Sky, High Cirrus, Bilateral Upsample & God-Rays

## 1. Continuous Sun/Moon Ephemeris (`daylight` in `renderer.js`)

```javascript
const clamp = (x, min = 0, max = 1) => Math.max(min, Math.min(max, x));
const mix = (a, b, t) => a + (b - a) * t;
function smooth(lo, hi, x) {
  const t = clamp((x - lo) / (hi - lo));
  return t * t * (3 - 2 * t);
}

export function daylight(hour) {
  const a = (Math.PI * (hour - 6)) / 12;
  const solar = 1.08 * Math.sin(a);
  const night = 1 - smooth(-0.32, -0.09, solar);
  // Lift the moon seamlessly as the sun sets so one directional light always governs shadows.
  const alt = mix(solar, -solar, night);
  const az = -0.71 * Math.cos(a);
  const sun = [Math.sin(az) * Math.cos(alt), Math.sin(alt), Math.cos(az) * Math.cos(alt)];
  const day = smooth(-0.24, 0.39, Math.sin(solar));
  const bright = smooth(-0.126, 0.138, Math.sin(solar));
  const cool = smooth(0.025, 0.54, Math.sin(solar));
  const light = [
    mix(0.027, 1.08, bright),
    mix(0.038, mix(0.32, 1.0, cool), bright),
    mix(0.07, mix(0.105, 0.91, cool), bright),
  ];
  return { sun, day, light, night };
}
```

## 2. Full-Resolution Sky & Final Composite (`skyGLSL` in `sky.js`)

```glsl
uniform sampler2D uClouds, uResolvedDepth, uMirror, uReflected;
uniform bool uHasReflection;

float hash21(vec2 v) {
    vec3 p = fract(vec3(v.xyx) * vec3(.1031, .1030, .0973));
    p += dot(p, p.yzx + 33.33);
    return fract((p.x + p.y) * p.z);
}

vec3 atmosphere(vec3 d) {
    float h = max(.0, d.y);
    float mu = max(0., dot(d, uSun));
    float warm = (1. - uNight) * (1. - smoothstep(.0, .45, uSun.y));
    float toward = pow(mu, 5.);
    float dusk = warm * smoothstep(-.24, .04, uSun.y);
    vec3 zenith = mix(vec3(.006, .012, .034), vec3(.034, .175, .44), uDay);
    vec3 horizon = mix(vec3(.055, .078, .15), vec3(.71, .91, 1.10), uDay);
    horizon = mix(horizon, vec3(1.48, .46, .115) * (.52 + toward), dusk * .82);
    vec3 c = mix(zenith, horizon, exp(-5.4 * pow(h, .91)));
    c += dusk * vec3(.31, .065, .028) * exp(-sq((h - .2) * 4.)) * (.34 + toward);
    c += uDay * vec3(.065, .14, .24) * pow(1. - h, 2.);
    float glow = .18 * pow(mu, 7.) + .42 * pow(mu, 76.) + .65 * pow(mu, 560.);
    float sun = 16. * smoothstep(.999933, .999968, mu);
    c += (glow + sun) * uLight;
    if (uNight > .001 && h > .0) {
        vec2 st = d.xz / (1. + h) * 280.;
        float id = hash21(floor(st));
        float r = length(fract(st) - .5);
        float star = smoothstep(.963, 1., id) * exp(-45. * r * r);
        c += vec3(.39, .48, .69) * star * smoothstep(.02, .4, h) * uNight;
        c += vec3(.42, .52, .71) * sun * .12 * uNight;
    }
    c = mix(c, vec3(.18, .24, .31) * (.15 + .85 * uDay), uStorm * .70);
    return c;
}

vec3 highClouds(vec3 d) {
    vec3 bg = atmosphere(d);
    if (d.y <= .001) return bg;
    vec2 p = eye.xz + (8. - eye.y) * d.xz / (d.y + .04) - uDrift * 1.6;
    vec2 s = vec2(p.x + .49 * p.y, p.y - .49 * p.x);
    vec4 curl = field(s / 92.);
    vec4 n = field(s * vec2(.009, .058) + .077 * curl.ba);
    float veil = smoothstep(.44, .77, .53 * curl.g + .31 * n.r + .16 * n.b);
    float alpha = uCirrus * veil * smoothstep(.03, .24, d.y);
    vec3 lit = uLight * (1.06 + .77 * pow(max(0., dot(d, uSun)), 7.)) +
               mix(vec3(.02, .035, .07), vec3(.2, .37, .57), uDay);
    return mix(bg, lit, alpha);
}

vec4 upsample(float surface) {
    vec2 size = vec2(textureSize(uClouds, 0));
    vec2 p = uv * size - .5;
    ivec2 base = ivec2(floor(p));
    vec2 f = fract(p);
    vec4 sum = vec4(0.), closest = vec4(0., 0., 0., 1.);
    float mass = 0., best = 1e5;
    for (int j = 0; j <= 1; j++) for (int i = 0; i <= 1; i++) {
        ivec2 at = clamp(base + ivec2(i, j), ivec2(0), ivec2(size) - 1);
        vec4 c = texelFetch(uClouds, at, 0);
        float dist = texelFetch(uResolvedDepth, at, 0).g * 48.;
        vec2 w = 1. - abs(vec2(i, j) - f);
        float weight = compatibility(surface, dist) * w.x * w.y;
        float score = abs(dist - surface) + .015 * (1. - w.x * w.y);
        if (score < best) { best = score; closest = c; }
        sum += c * weight;
        mass += weight;
    }
    return mass > .001 ? sum / mass : closest;
}

vec3 lowerAir(vec3 d, vec3 color, float surface) {
    if (d.y > .47 || eye.y >= .975) return color;
    float len = min(surface, min(19., (.975 - eye.y) / max(.038, d.y)));
    float lit = 0., mist = 0.;
    float jitter = texelFetch(uBlue, ivec2(gl_FragCoord.xy) & 127, 0).r;
    for (int j = 0; j < 10; j++) {
        vec3 p = eye + d * (float(j) + jitter) * (len / 10.);
        lit += cloudShadow(p);
        if (uStorm > .01) {
            float bank = textureLod(uWeather, (p.xz - uDrift) / 32., 0.).r;
            mist += smoothstep(.52, .81, bank) * (.22 + .78 * sat(p.y));
        }
    }
    float fade = (1. - smoothstep(.15, .47, d.y)) * smoothstep(-.22, .02, d.y);
    vec3 fog = mix(vec3(.025, .034, .051), vec3(.38, .47, .56), uDay);
    color = mix(color, fog * .58, (1. - exp(-.073 * uStorm * mist * len / 10.)) * fade);
    float facing = pow(max(.0, dot(d, uSun)), 6.);
    return color + uLight * (.08 + .37 * facing) * (lit * .1 - .35) * fade * (len / 19.);
}

vec3 displayColor(vec3 c) {
    c = max(vec3(0.), c);
    c = (c * (2.51 * c + .03)) / (c * (2.43 * c + .59) + .14);
    return pow(clamp(c, 0., 1.), vec3(1. / 2.2));
}

void main() {
    vec3 d = ray(uv);
    vec4 land = textureLod(uSurface, uv, 0.);
    float surface = limitAt(uv, d);
    vec4 clouds = upsample(surface);
    if (uMode == 3) { frag = vec4(vec3(1. - clouds.a), 1.); return; }
    vec3 background;
    if (land.a < .99) background = land.rgb * uRange;
    else if (uTerrain && d.y < 0. && surface < 45.) background = lake(d, surface);
    else background = highClouds(d);
    if (surface > 20. && surface < 48.) {
        background = mix(background, highClouds(d), smoothstep(20., 45., surface));
    }
    vec3 color = clouds.rgb * uRange + clouds.a * lowerAir(d, background, surface);
    float vignette = 1. - .24 * dot(uv - .5, uv - .5);
    float grain = (hash21(gl_FragCoord.xy) - .5) / 255.;
    frag = vec4(displayColor(color * vignette) + grain, 1.);
}
```

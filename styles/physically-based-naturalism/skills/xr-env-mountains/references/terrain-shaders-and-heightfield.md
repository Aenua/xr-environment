# Reference: Alpine Heightfield, 4-Ring Geometry Clipmap & Geological/Canopy Shaders

## 1. Periodic 64 km Alpine Valley & Massif Heightfield (`heightfield.js`)

```javascript
export function makeHeightfield() {
  const size = 1536, span = 64;
  const data = new Float32Array(size * size);
  const gx = new Float32Array(8192), gz = new Float32Array(8192);
  let seed = 0x31c5719;
  for (let i = 0; i < gx.length; ++i) {
    seed ^= seed << 13;
    seed ^= seed >>> 17;
    seed ^= seed << 5;
    const angle = (seed * Math.PI) / 2147483648;
    gx[i] = Math.cos(angle);
    gz[i] = Math.sin(angle);
  }

  function noise(x, z, period, offset) {
    const u = x * (period / span) + offset * 0.173;
    const v = z * (period / span) + offset * 0.317;
    const i = Math.floor(u), j = Math.floor(v), mask = period - 1;
    const fx = u - i, fz = v - j;
    const sx = fx * fx * (3 - 2 * fx), sz = fz * fz * (3 - 2 * fz);
    const i0 = i & mask, i1 = (i + 1) & mask;
    const j0 = offset * 43 + 241 * (j & mask), j1 = offset * 43 + 241 * ((j + 1) & mask);
    const a = (i0 + j0) & 8191, b = (i1 + j0) & 8191;
    const c = (i0 + j1) & 8191, d = (i1 + j1) & 8191;
    const lo = (1 - sx) * (gx[a] * fx + gz[a] * fz) + sx * (gx[b] * (fx - 1) + gz[b] * fz);
    const hi = (1 - sx) * (gx[c] * fx + gz[c] * (fz - 1)) + sx * (gx[d] * (fx - 1) + gz[d] * (fz - 1));
    return 2.1 * (lo + sz * (hi - lo));
  }

  const smooth = t => {
    t = Math.max(0, Math.min(1, t));
    return t * t * (3 - 2 * t);
  };

  function massif(x, z, peak, shear) {
    const u = x + z * shear;
    return peak - Math.sqrt(0.41 * u * u + 0.255 * z * z);
  }

  for (let iz = 0; iz < size; ++iz) {
    const z = (iz + 0.5) * (span / size) - span * 0.5;
    for (let ix = 0; ix < size; ++ix) {
      const x = (ix + 0.5) * (span / size) - span * 0.5;
      const a = noise(x, z, 4, 33), b = noise(x, z, 8, 92);
      const c = noise(x, z, 16, 67), d = noise(x, z, 32, 29);
      const u = x + 0.79 * a + 0.43 * c + 0.12 * d;
      const v = z + 0.88 * b - 0.33 * c + 0.16 * d;
      const region = noise(u, v, 4, 15);
      const folds = noise(u, v, 8, 17);
      let h = 1.28 + 1.08 * region + 0.78 * a - 0.95 * Math.abs(folds) + 0.36 * b;

      const r2 = x * x + z * z;
      if (r2 < 529) {
        const valleyX = x + 0.39 * c + 0.27 * d + 0.12 * b;
        const valleyZ = Math.abs(z + 0.45 * c + 0.12 * d);
        const t = Math.min(6.75, valleyZ);
        let basin = 0.166 * (Math.abs(valleyX) + 0.029 * t * t - 1.315)
                    + 0.074 * Math.max(0, valleyZ - 6.75);
        basin += smooth(4.0 * basin) * (0.17 * c + 0.083 * d - 0.096 * b);
        if (z > 0) {
          basin = Math.max(basin,
            massif(u + 4.65, v - 11.6, 2.92, -0.5),
            massif(u + 6.7, v - 9.9, 2.45, 0.6),
            massif(u + 9.8, v - 7.6, 2.16, -0.26),
            massif(u - 5.85, v - 10.8, 3.00, 0.51),
            massif(u - 4.22, v - 9.65, 2.09, -0.43),
            massif(u - 9.25, v - 8.52, 2.57, 0.5));
        } else {
          basin = Math.max(basin,
            massif(u + 5.9, v + 9.7, 2.63, 0.52),
            massif(u - 6.4, v + 11.8, 2.9, -0.37),
            massif(u - 1.3, v + 13.7, 2.15, 0.16));
        }
        basin -= Math.max(0, Math.abs(valleyX) - 7) * 0.091;
        h = basin + (h - basin) * smooth((r2 - 169) / 360);
      }

      const e = noise(u, v, 16, 81), f = noise(u, v, 32, 58);
      const px = u + 0.27 * e + 0.078 * f, pz = v - 0.21 * e + 0.11 * f;
      const crags = 0.48 - 0.59 * Math.abs(e) - 0.35 * Math.abs(f)
         - 0.207 * Math.abs(noise(px, pz, 64, 49))
         - 0.116 * Math.abs(noise(px, pz, 128, 27))
         - 0.069 * Math.abs(noise(px, pz, 256, 91))
         - 0.036 * Math.abs(noise(px, pz, 512, 38))
         - 0.017 * Math.abs(noise(px, pz, 1024, 44));
      data[iz * size + ix] = h + crags * (0.08 + 0.94 * smooth((h + 0.1) / 1.67));
    }
  }

  function heightAt(x, z) {
    const u = (x / span + 0.5) * size - 0.5;
    const v = (z / span + 0.5) * size - 0.5;
    const i = Math.floor(u), j = Math.floor(v), a = u - i, b = v - j;
    const x0 = ((i % size) + size) % size, x1 = (x0 + 1) % size;
    const z0 = ((j % size) + size) % size, z1 = (z0 + 1) % size;
    const lo = (1 - a) * data[z0 * size + x0] + a * data[z0 * size + x1];
    const hi = (1 - a) * data[z1 * size + x0] + a * data[z1 * size + x1];
    return lo + (hi - lo) * b;
  }
  return { size, span, data, heightAt };
}
```

## 2. Clipmap Mesh & Unified Terrain/Canopy Shaders (`terrain.js`)

```javascript
export function makeTerrain(gl, heightfield) {
  const { size, span, data, heightAt } = heightfield;
  const cell = span / size;
  const heights = gl.createTexture();
  gl.bindTexture(gl.TEXTURE_2D, heights);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.R32F, size, size, 0, gl.RED, gl.FLOAT, data);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.NEAREST);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.NEAREST);

  const extent = 176, width = extent * 2 + 1;
  const vertices = [], indices = [];
  for (let stride = 1; stride <= 8; stride *= 2) {
    const base = vertices.length / 3;
    for (let j = -extent; j <= extent; j++) {
      for (let i = -extent; i <= extent; i++) {
        const x = Math.abs(j) === extent ? i - (i & 1) : i;
        const z = Math.abs(i) === extent ? j - (j & 1) : j;
        vertices.push(x * stride, z * stride, stride);
        if (i === extent || j === extent) continue;
        if (stride > 1 && Math.max(Math.abs(i + 0.5), Math.abs(j + 0.5)) < extent / 2) continue;
        const k = base + (j + extent) * width + i + extent;
        indices.push(k, k + width, k + 1, k + 1, k + width, k + width + 1);
      }
    }
  }
  const vao = gl.createVertexArray();
  gl.bindVertexArray(vao);
  gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer());
  gl.bufferData(gl.ARRAY_BUFFER, new Int16Array(vertices), gl.STATIC_DRAW);
  gl.enableVertexAttribArray(0);
  gl.vertexAttribPointer(0, 3, gl.SHORT, false, 0, 0);
  gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, gl.createBuffer());
  gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, new Uint32Array(indices), gl.STATIC_DRAW);
  gl.bindVertexArray(null);

  return {
    heights, cell, heightAt,
    draw() {
      gl.bindVertexArray(vao);
      gl.enable(gl.DEPTH_TEST);
      gl.drawElements(gl.TRIANGLES, indices.length, gl.UNSIGNED_INT, 0);
      gl.disable(gl.DEPTH_TEST);
      gl.bindVertexArray(null);
    }
  };
}
```

### Vertex Shader (`terrainVertex`)

```glsl
#version 300 es
precision highp float;
precision highp sampler2D;
layout(location=0) in vec3 offset;
uniform sampler2D uHeights;
uniform float uCell;
uniform mat3 uView;
uniform vec3 eye;
uniform vec2 uScale;
uniform bool uCanopy;
out vec3 worldPos;
out vec3 terrainNormal;
out vec2 crown;
out float canopyTint;

float elevation(vec2 grid) {
    return textureLod(uHeights, grid / vec2(textureSize(uHeights, 0)) + .5, 0.).r;
}
void projectGround() {
    vec3 p = (worldPos - eye) * uView;
    const float nearZ = .002, farZ = 56.;
    gl_Position = vec4(p.xy / uScale, ((farZ + nearZ) * p.z - 2. * farZ * nearZ) / (farZ - nearZ), p.z);
}
vec3 hashTree(vec2 cell) {
    vec3 u = fract(cell.xyx * vec3(.1031, .103, .0973));
    u += dot(u, u.yxz + 33.33);
    return fract((u.xxy + u.yzz) * u.zyx);
}
void spruce() {
    int id = gl_VertexID / 3;
    vec2 cell = floor(eye.xz / .017) + vec2(id % 320, id / 320) - 160.;
    vec3 pattern = hashTree(cell);
    vec2 pos = (cell + pattern.xy) * .017;
    vec2 grid = pos / uCell - .5;
    vec2 f = fract(grid);
    vec2 g = floor(grid) + .5;
    float h;
    if (f.x + f.y < 1.) {
        h = dot(vec3(1. - f.x - f.y, f), vec3(elevation(g), elevation(g + vec2(1, 0)), elevation(g + vec2(0, 1))));
    } else {
        h = dot(vec3(f.x + f.y - 1., 1. - f), vec3(elevation(g + 1.), elevation(g + vec2(0, 1)), elevation(g + vec2(1, 0))));
    }
    float distanceKm = length(vec3(pos.x, h, pos.y) - eye);
    float size = (.016 + .022 * pattern.z) * (1. - smoothstep(1.7, 2.7, distanceKm));
    size *= smoothstep(.004, .028, h) * (1. - smoothstep(.59, .9, h));
    if (size < .001) { gl_Position = vec4(0., 0., -2., 1.); return; }
    int corner = gl_VertexID % 3;
    crown = corner == 2 ? vec2(0., 1.) : vec2(float(corner * 2 - 1), 0.);
    canopyTint = pattern.z;
    vec2 xz = pos + uView[0].xz * crown.x * size * .24;
    worldPos = vec3(xz.x, h + (crown.y - .17) * size, xz.y);
    terrainNormal = vec3(0., 1., 0.);
    projectGround();
}
void main() {
    if (uCanopy) { spruce(); return; }
    crown = vec2(0.); canopyTint = 0.;
    vec2 grid = floor(eye.xz / (uCell * 8.) + .5) * 8. + offset.xy + .5;
    float h = elevation(grid);
    vec2 dx = vec2(1., 0.);
    terrainNormal = vec3(elevation(grid - dx) - elevation(grid + dx), 2. * uCell,
                         elevation(grid - dx.yx) - elevation(grid + dx.yx));
    vec2 dist = abs(grid - eye.xz / uCell);
    float blend = smoothstep(.70, .94, max(dist.x, dist.y) / (176. * offset.z));
    if (offset.z < 8. && blend > 0.) {
        vec2 delta = mod(offset.xy / offset.z, 2.) * offset.z * vec2(1., -1.);
        h = mix(h, .5 * (elevation(grid - delta) + elevation(grid + delta)), blend);
    }
    worldPos = vec3(grid.x * uCell, h, grid.y * uCell);
    projectGround();
}
```

### Fragment Shading Core (`terrainGLSL`)

```glsl
float relief(vec2 p) {
    return textureLod(uHeights, p / (uCell * vec2(textureSize(uHeights, 0))) + .5, 0.).r;
}
float terrainLight(vec3 p) {
    float occlusion = 0., t = .085;
    for (int i = 0; i < 10; i++) {
        vec3 q = p + uSun * t;
        occlusion = max(occlusion, (relief(q.xz) - q.y - .035) / t);
        t *= 1.68;
    }
    return mix(1., .10, smoothstep(.0, .13, occlusion));
}
// Inside main():
vec3 p = worldPos;
float distanceKm = length(p - eye);
if (uCanopy) {
    float fringe = .82 + .17 * sin(64. * crown.y + canopyTint * 3.);
    if (abs(crown.x) > fringe * (1. - crown.y)) discard;
    vec3 ambient = mix(vec3(.016, .03, .067), vec3(.39, .55, .81), uDay);
    vec3 tint = mix(vec3(.018, .048, .042), vec3(.046, .079, .049), canopyTint);
    float diffuse = sat(.33 * uSun.y + dot(uView[0], uSun) * crown.x - .19);
    vec3 color = tint * (ambient * .45 + uLight * diffuse * cloudShadow(p)) * (.47 + crown.y);
    color = mix(color, ambient, 1. - exp(-distanceKm * .020));
    frag = vec4(color * (1. - .6 * uStorm) / uRange, distanceKm / 48.);
    return;
}
vec3 n = normalize(terrainNormal);
vec3 face = normalize(cross(dFdx(worldPos), dFdy(worldPos)));
n = normalize(mix(n, face * sign(face.y), .24));
vec2 q = p.xz + p.y * vec2(.57, .33);
vec4 folds = texture(uDisplacement, q * .26) - .5;
vec4 rock = texture(uDisplacement, q * 1.52 + .08 * folds.rg) - .5;
vec4 grain = texture(uDisplacement, (p.xz - p.y * vec2(.4, .14)) * 7.5 + .08 * rock.ba) - .5;
if (p.y < 0. || distanceKm > 46.) discard;
vec2 detail = .72 * folds.rg + .81 * rock.rg + .50 * grain.rg;
n = normalize(n + vec3(detail.x, .25 * rock.a, detail.y));
float cap = p.y + .39 * n.y + .54 * folds.b + .23 * rock.z + .18 * grain.x;
float snow = smoothstep(1.66, 2.24, cap) * smoothstep(.32, .68, n.y + .29 * rock.x);
float exposed = smoothstep(.65, 1.3, p.y + .27 * folds.y + .20 * grain.a) + 1. - smoothstep(.52, .77, n.y);
vec3 forest = mix(vec3(.019, .042, .034), vec3(.104, .124, .060), smoothstep(.09, .47, folds.a + rock.b * .42 + grain.z * .44));
vec3 stone = mix(vec3(.080, .098, .11), vec3(.235, .212, .176), sat(.42 + folds.z + rock.w));
vec3 base = mix(forest, stone, sat(exposed));
base = mix(vec3(.09, .079, .065), base, smoothstep(.0, .008, p.y + grain.x * .009));
base = mix(base, vec3(.87, .93, 1.), snow);
base *= max(.25, 1. + (.74 * grain.y + .57 * rock.z + .26 * folds.g) * (1. - .84 * snow));
```

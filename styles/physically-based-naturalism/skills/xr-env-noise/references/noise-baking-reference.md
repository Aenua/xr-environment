# Reference: CPU Periodic 2D/3D Noise & Blue-Noise Synthesis

Complete reference implementation for WebGL 2 / XR procedural texture initialization.

```javascript
// All fields are periodic. Baking once on the CPU keeps the ray loop to texture reads.
export function makeNoiseTextures(gl) {
  let seed = 0x5EEDCAFE;
  function random() {
    seed ^= seed << 13;
    seed ^= seed >>> 17;
    seed ^= seed << 5;
    return (seed >>> 0) / 4294967296;
  }

  const byte = x => Math.max(0, Math.min(255, Math.round(x * 255)));
  const fade = x => x * x * x * (x * (6 * x - 15) + 10);
  const mix = (a, b, t) => a + t * (b - a);

  // Repeated border stores gradients; sample at texel centers so hardware
  // REPEAT + LINEAR filtering across the seam has identical spacing.
  function perlin(field, size, cells, amplitude, isVolume) {
    const row = cells + 1, plane = row * row;
    const count = isVolume ? plane * row : plane;
    const dx = new Float32Array(count);
    const dy = new Float32Array(count);
    const dz = new Float32Array(count);

    for (let k = 0; k < count; ++k) {
      const x = k % row, y = Math.floor(k / row) % row, z = Math.floor(k / plane);
      const src = (x % cells) + (y % cells) * row + (z % cells) * plane;
      if (src !== k) {
        dx[k] = dx[src]; dy[k] = dy[src]; dz[k] = dz[src];
      } else {
        const a = random() * Math.PI * 2;
        const h = isVolume ? random() * 2 - 1 : 0;
        const r = Math.sqrt(1 - h * h);
        dx[k] = Math.cos(a) * r; dy[k] = Math.sin(a) * r; dz[k] = h;
      }
    }

    const step = cells / size;
    const lines = [new Float32Array(size), new Float32Array(size)];
    let index = 0;
    for (let z = 0; z < (isVolume ? size : 1); ++z) {
      const w = isVolume ? (z + 0.5) * step : 0;
      const iz = Math.floor(w), tz = fade(w - iz);
      for (let y = 0; y < size; ++y) {
        const v = (y + 0.5) * step;
        const iy = Math.floor(v), fy = v - iy, ty = fade(fy);
        for (let slice = 0; slice <= (isVolume ? 1 : 0); ++slice) {
          const line = lines[slice], fz = w - iz - slice;
          const base = (iz + slice) * plane + iy * row;
          for (let x = 0; x < size; ++x) {
            const u = (x + 0.5) * step;
            const ix = Math.floor(u), fx = u - ix, tx = fade(fx);
            const a = base + ix, b = a + 1, c = a + row, d = c + 1;
            const top = mix(
              dx[a] * fx + dy[a] * fy + dz[a] * fz,
              dx[b] * (fx - 1) + dy[b] * fy + dz[b] * fz, tx
            );
            const bottom = mix(
              dx[c] * fx + dy[c] * (fy - 1) + dz[c] * fz,
              dx[d] * (fx - 1) + dy[d] * (fy - 1) + dz[d] * fz, tx
            );
            line[x] = mix(top, bottom, ty);
          }
        }
        for (let x = 0; x < size; ++x) {
          field[index++] += amplitude * mix(lines[0][x], lines[1][x], tz);
        }
      }
    }
  }

  // Inverted Worley F1 via reverse sphere splatting (saturates at 1 cell radius).
  const side = 96;
  function worley(cells, dist) {
    const radius = side / cells;
    const r2 = radius * radius;
    dist.fill(r2);
    for (let z = 0; z < cells; ++z)
      for (let y = 0; y < cells; ++y)
        for (let x = 0; x < cells; ++x) {
          const cx = (x + random()) * radius - 0.5;
          const cy = (y + random()) * radius - 0.5;
          const cz = (z + random()) * radius - 0.5;
          for (let k = Math.ceil(cz - radius); k <= cz + radius; ++k) {
            const depth = ((k + side) % side) * side;
            const dz2 = (k - cz) ** 2;
            const ry = Math.sqrt(r2 - dz2);
            for (let j = Math.ceil(cy - ry); j <= cy + ry; ++j) {
              const base = (depth + (j + side) % side) * side;
              const yz2 = dz2 + (j - cy) ** 2;
              const rx = Math.sqrt(r2 - yz2);
              for (let i = Math.ceil(cx - rx); i <= cx + rx; ++i) {
                const idx = base + (i + side) % side;
                dist[idx] = Math.min(dist[idx], yz2 + (i - cx) ** 2);
              }
            }
          }
        }
    for (let i = 0; i < dist.length; ++i) dist[i] = 1 - Math.sqrt(dist[i]) / radius;
  }

  function erosion() {
    const count = side ** 3;
    const rg = new Uint8Array(count * 2);
    const shape = new Float32Array(count), dist = new Float32Array(count);
    perlin(shape, side, 4, 0.64, true);
    perlin(shape, side, 8, 0.25, true);
    for (const [cells, gain] of [[4, 0.57], [8, 0.29], [16, 0.14]]) {
      worley(cells, dist);
      for (let i = 0; i < count; ++i) shape[i] += gain * dist[i];
    }
    for (let i = 0; i < count; ++i) rg[2 * i] = byte(shape[i]);
    shape.set(dist); // retains 16-cell Worley
    worley(32, dist);
    for (let i = 0; i < count; ++i) {
      rg[2 * i + 1] = byte(0.5 + 1.24 * (mix(shape[i], dist[i], 0.35) - 0.5));
    }
    return rg;
  }

  function displacementMap() {
    const field = new Float32Array(512 * 512);
    const rgba = new Uint8Array(4 * field.length);
    for (let c = 0; c < 4; ++c) {
      field.fill(0.5);
      for (let i = 0; i < 6; ++i) {
        perlin(field, 512, 8 << i, 0.59 * (0.56 ** i), false);
      }
      for (let i = 0; i < field.length; ++i) rgba[4 * i + c] = byte(field[i]);
    }
    return rgba;
  }

  function jitterMask() {
    const n = 128 * 128;
    const ranks = new Uint8Array(n), pool = new Uint16Array(n);
    const energy = new Float32Array(n), kernel = [];
    for (let i = 0; i < n; ++i) pool[i] = i;
    for (let j = -5; j <= 5; ++j)
      for (let i = -5; i <= 5; ++i)
        kernel.push(Math.exp(-(i * i + j * j) / (2 * 1.5 ** 2)));

    for (let k = 0; k < n; ++k) {
      if (k === n / 2) energy.fill(0);
      let best = 0, min = Infinity;
      for (let j = 0; j < 96; ++j) {
        const i = Math.floor(random() * (n - k));
        const score = energy[pool[i]];
        if (score < min) { best = i; min = score; }
      }
      const p = pool[best];
      pool[best] = pool[n - k - 1];
      ranks[p] = k < n / 2 ? k >> 6 : 255 - ((k - n / 2) >> 6);
      let tap = 0;
      for (let j = -5; j <= 5; ++j) {
        const row = (((p >> 7) + j) & 127) * 128;
        for (let i = -5; i <= 5; ++i) {
          energy[row + ((p + i) & 127)] += kernel[tap++];
        }
      }
    }
    return ranks;
  }

  function upload(size, format, internal, pixels, isVolume = false, nearest = false) {
    const target = isVolume ? gl.TEXTURE_3D : gl.TEXTURE_2D;
    const texture = gl.createTexture();
    gl.bindTexture(target, texture);
    if (isVolume)
      gl.texImage3D(target, 0, internal, size, size, size, 0, format, gl.UNSIGNED_BYTE, pixels);
    else
      gl.texImage2D(target, 0, internal, size, size, 0, format, gl.UNSIGNED_BYTE, pixels);
    gl.texParameteri(target, gl.TEXTURE_MIN_FILTER, nearest ? gl.NEAREST : gl.LINEAR_MIPMAP_LINEAR);
    gl.texParameteri(target, gl.TEXTURE_MAG_FILTER, nearest ? gl.NEAREST : gl.LINEAR);
    gl.texParameteri(target, gl.TEXTURE_WRAP_S, gl.REPEAT);
    gl.texParameteri(target, gl.TEXTURE_WRAP_T, gl.REPEAT);
    if (isVolume) gl.texParameteri(target, gl.TEXTURE_WRAP_R, gl.REPEAT);
    if (!nearest) gl.generateMipmap(target);
    gl.bindTexture(target, null);
    return texture;
  }

  return {
    volume: upload(side, gl.RG, gl.RG8, erosion(), true),
    displacement: upload(512, gl.RGBA, gl.RGBA8, displacementMap()),
    blue: upload(128, gl.RED, gl.R8, jitterMask(), false, true)
  };
}
```

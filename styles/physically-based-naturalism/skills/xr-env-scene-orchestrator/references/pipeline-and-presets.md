# Reference: WebGL 2 Pipeline Auto-Binder, FBO Allocator & Calibrated Weather Presets

## 1. Calibrated Weather Presets & Home Camera

```javascript
export const presets = {
  cumulus:  { hour: 15.75, cover: 0.37, density: 10.0, wind: 14, detail: 1.00, stratus: 0.00, cirrus: 0.04, storm: 0.00, seed: 10 },
  cirrus:   { hour: 11.50, cover: 0.14, density:  3.0, wind: 21, detail: 1.00, stratus: 0.86, cirrus: 0.79, storm: 0.00, seed:  3 },
  overcast: { hour: 14.00, cover: 0.64, density:  6.5, wind: 11, detail: 1.04, stratus: 1.00, cirrus: 0.15, storm: 0.28, seed:  4 },
  storm:    { hour: 16.50, cover: 0.58, density: 15.0, wind: 32, detail: 1.18, stratus: 0.12, cirrus: 0.40, storm: 1.00, seed:  2 },
  sunset:   { hour: 17.50, cover: 0.42, density: 10.0, wind:  9, detail: 1.00, stratus: 0.08, cirrus: 0.12, storm: 0.00, seed:  8 },
};

// Camera height in km above lake surface (y = 0), pitched slightly up to frame peaks + sky + water
export const homeCamera = { yaw: 0, pitch: 0.31, fov: 62, x: 0, y: 0.055, z: 0 };
```

## 2. Camera Basis & Storm Lightning Pulse

```javascript
export function viewBasis(yaw, pitch) {
  const x = Math.sin(yaw), z = Math.cos(yaw);
  const c = Math.cos(pitch), s = Math.sin(pitch);
  return [z, 0, -x, -x * s, c, -z * s, x * c, s, z * c];
}

export function lightning(time, storm) {
  const event = Math.floor(time / 11);
  const t = (time % 11) - 3;
  const pulse = t > 0 ? (1 - Math.exp(-11 * t)) * Math.exp(-2.6 * t) : 0;
  return [2.4 * Math.sin(5.4 * event - 0.51), 1.85, 3.8, 24 * pulse * (storm ** 3)];
}
```

## 3. FBO Target Allocator & Introspective Uniform Auto-Dispatcher

```javascript
function target(gl, storage, pixelType, hdr, w, h, kind = 'color') {
  const tile = kind === 'shadow' || kind === 'weather';
  const mips = kind === 'shadow';
  const texture = gl.createTexture();
  gl.bindTexture(gl.TEXTURE_2D, texture);
  gl.texImage2D(gl.TEXTURE_2D, 0, storage, w, h, 0, gl.RGBA, pixelType, null);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, mips ? gl.LINEAR_MIPMAP_LINEAR : gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, tile ? gl.REPEAT : gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, tile ? gl.REPEAT : gl.CLAMP_TO_EDGE);

  const fbo = gl.createFramebuffer();
  gl.bindFramebuffer(gl.FRAMEBUFFER, fbo);
  gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT0, gl.TEXTURE_2D, texture, 0);

  let rayDepth, zBuffer;
  if (kind === 'surface') {
    zBuffer = gl.createRenderbuffer();
    gl.bindRenderbuffer(gl.RENDERBUFFER, zBuffer);
    gl.renderbufferStorage(gl.RENDERBUFFER, gl.DEPTH_COMPONENT24, w, h);
    gl.framebufferRenderbuffer(gl.FRAMEBUFFER, gl.DEPTH_ATTACHMENT, gl.RENDERBUFFER, zBuffer);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.NEAREST);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.NEAREST);
  }
  if (kind === 'cloud') {
    rayDepth = gl.createTexture();
    gl.bindTexture(gl.TEXTURE_2D, rayDepth);
    gl.texImage2D(gl.TEXTURE_2D, 0, hdr ? gl.RG16F : gl.RG8, w, h, 0, gl.RG, pixelType, null);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
    gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT1, gl.TEXTURE_2D, rayDepth, 0);
    gl.drawBuffers([gl.COLOR_ATTACHMENT0, gl.COLOR_ATTACHMENT1]);
  }
  if (gl.checkFramebufferStatus(gl.FRAMEBUFFER) !== gl.FRAMEBUFFER_COMPLETE) {
    throw new Error(`Could not allocate ${w}x${h} render target`);
  }
  return { fbo, texture, rayDepth, zBuffer, w, h };
}
```

---
name: webgl-dot-art
description: Build pixelated but beautiful WebGL scenes made of thousands of glowing dots (point sprites) that drift, breathe and morph. Use when asked to make a dot-based, particle, pixel-style or glowing animated visual in a single HTML file, such as the baby's breath bouquet or the pomodoro digits.
---

# WebGL dot art

This skill describes the approach used in `index.html` (the bouquet) and
`pomodoro.html` (the timer). Both are single HTML files with no libraries:
raw WebGL 1, one `<canvas>`, and a plain `<script>`. Keep to that unless the
user asks otherwise.

## 1. Setup

```js
const cv = document.getElementById('gl');
const gl = cv.getContext('webgl', { antialias: true, alpha: false, preserveDrawingBuffer: true });
```

- `preserveDrawingBuffer: true` lets screenshots and tests read the canvas.
- Resize the backing store with device pixel ratio, capped at 2:

```js
function resize() {
  const DPR = Math.min(window.devicePixelRatio || 1, 2);
  cv.width = innerWidth * DPR; cv.height = innerHeight * DPR;
  gl.viewport(0, 0, cv.width, cv.height);
}
addEventListener('resize', resize); resize();
```

- Use a seeded random generator (`rand()` with an LCG) when the layout must be
  the same every visit. Use `Math.random()` for things that should vary.

## 2. Make the dots: points, not meshes

Each dot is one vertex drawn with `gl.POINTS`. Pack every vertex into a single
interleaved `Float32Array`, so one buffer and one draw call cover the whole scene:

```
position(3) colour(3) vector(3) seed(1) flag(1)   -> 11 floats, stride 44 bytes
```

or, for a flat 2D scene, as in the pomodoro timer:

```
fromXY(2) toXY(2) colour(3) seed(2)               -> 9 floats, stride 36 bytes
```

Bind with `gl.vertexAttribPointer(loc, size, gl.FLOAT, false, STRIDE, offset)`.
Use `gl.STATIC_DRAW` for fixed art and `gl.DYNAMIC_DRAW` plus `bufferSubData`
for anything that changes.

Give every dot a random `seed` in the vertex data. Use it to stagger
animation, add per-dot twinkle and break up any regularity.

## 3. Make the image: sample it from a shape

Rather than hand-placing dots, draw the shape on an offscreen 2D canvas and
sample it on a grid:

```js
tctx.fillText('24:57', 500, 150);                 // draw the shape
const d = tctx.getImageData(0, 0, 1000, 300).data;
for (let y = 0; y < 300; y += 5) for (let x = 0; x < 1000; x += 5)
  if (d[(y * 1000 + x) * 4 + 3] > 127) pts.push([(x / 1000 - 0.5) * 3.2, -(y / 300 - 0.5) * 0.96]);
```

Then shuffle `pts` so the morph looks organic, and fill a fixed number `N` of
dots: `pts[i % pts.length]` plus a small random jitter (about 0.004 world units).
Keep jitter small. Larger jitter turns the digits into noise.

The same approach works for any silhouette: text, a loaded image's alpha
channel, or a shape you draw with `arc` and `lineTo`.

## 4. Move the dots in the vertex shader

Keep the per-frame motion on the GPU. A small `flow()` function of sines and
cosines gives a smooth, organic drift:

```glsl
vec2 flow(vec2 p, float t){
  return vec2(
    sin(p.y*5.0 + t*0.8) + 0.5*sin(p.x*7.0 - t*0.6),
    sin(p.x*4.6 - t*0.7 + 1.3) + 0.5*sin(p.y*6.1 + t*0.5));
}
```

Add it with a small amplitude:

```glsl
p += 0.004 * flow(p, uT);
p += 0.0015 * vec2(sin(uT*2.3 + s*90.0), cos(uT*2.9 + seed2*70.0));
```

Two rules keep this looking good:

- **Amplitude is small** relative to dot spacing. If the drift is larger than
  about one spacing, the shape stops being readable.
- **Use a per-dot seed in every term** (`s*90.0`, `s*70.0`), so neighbouring
  dots don't move in lockstep.

For morphing between two shapes, pass `aFrom` and `aTo` and a uniform `uMorph`
from 0 to 1. Stagger each dot's start so the change ripples across the shape:

```glsl
float k = clamp(uMorph*1.7 - s*0.7, 0.0, 1.0);   // staggered per dot
k = k*k*(3.0 - 2.0*k);                             // smoothstep easing
vec2 p = mix(aFrom, aTo, k);
p.y += sin(k*3.14159) * 0.08;                      // optional arc while flying
```

Chosen so that `uMorph = 0` starts every dot and `uMorph = 1` finishes every dot.

## 5. Fit to the screen

Scale in the shader so the scene fits the window. Use the aspect ratio and cap
the scale:

```js
const asp = cv.width / cv.height;
const K = Math.min(1.0, 0.5625 * asp);             // text fills about 90% of the width
```

```glsl
gl_Position = vec4(p.x*uK/uAsp, p.y*uK, 0.0, 1.0);
```

Set point size as a fraction of canvas width so it stays right at any size:

```js
gl.uniform1f(U.uPs, 0.0042 * cv.width);            // roughly 1.25x the dot spacing
```

## 6. Two draw passes: crisp dots and a soft glow

Draw the scene twice with the same buffer:

```js
// Pass 1: crisp, alpha-blended dots
gl.enable(gl.BLEND); gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);
gl.uniform1f(U.uPsMul, 1); gl.uniform1f(U.uSoft, 2);
gl.drawArrays(gl.POINTS, 0, N);

// Pass 2: large, faint, additive glow around each dot
gl.blendFunc(gl.SRC_ALPHA, gl.ONE);
gl.uniform1f(U.uPsMul, 5); gl.uniform1f(U.uSoft, 1);
gl.uniform1f(U.uAlpha, 0.07 + 0.1 * pulse);
gl.drawArrays(gl.POINTS, 0, N);
```

The fragment shader decides the shape of each dot from `gl_PointCoord`:

```glsl
precision mediump float; varying vec4 vC; uniform float uSoft;
void main(){
  float a = vC.a;
  if (uSoft > 0.5) {
    float d = length(gl_PointCoord - 0.5) * 2.0;
    if (d > 1.0) discard;                          // outside the circle
    if (uSoft > 1.5) a *= 1.0 - smoothstep(0.55, 1.0, d);   // crisp round dot
    else             a *= (1.0 - d) * (1.0 - d);            // soft glow
  }
  gl_FragColor = vec4(vC.rgb, a);
}
```

Turn `DEPTH_TEST` off for flat 2D scenes. For the bouquet, which has depth,
keep it on and turn `depthMask` off during the glow pass.

## 7. Animation and state

- Use `requestAnimationFrame` with a clamped `dt`, so a backgrounded tab
  doesn't jump: `const dt = Math.min(0.05, (now - last) / 1000)`.
- Keep the simulation time separate from wall time, so a pause freezes the
  motion (`if (!paused) t += dt`).
- Pulse on a discrete event (such as each second) with `pulse = 1; pulse *= 0.93;`
  per frame, and feed `pulse` into the glow alpha and the flow amplitude.
- Ease visible values toward their targets each frame (`a += (target - a) * 0.08`)
  so state changes look smooth.

## 8. Colour and mood

- Use a small palette, such as three colours mixed per dot. Pick the colour in
  JS when the buffer is built, not in the shader.
- Pale whites with a little pink or blue read as soft and warm on black.
- Dim the whole scene (lower `uAlpha`) for "paused" or idle states rather than
  hiding it.
- Keep the background pure black when using additive glow. Colours fade into
  it cleanly.

## 9. Pitfalls

- **Dots look square:** you forgot the `uSoft` fragment branch, or
  `gl_PointCoord` is not used.
- **Digits or shape unreadable:** the jitter or flow amplitude is too big
  relative to the sampling step. Shrink them first, then shorten `MORPH_TIME`.
- **Morph looks jumpy:** the start of the next morph must be the end of the
  previous one. Copy `to` into `from` before writing the new `to`.
- **`getImageData` warnings in the console:** the GPU stall message from
  reading pixels is harmless. Sampling once per change, not per frame,
  avoids it.
- **Point size too big or too small on phones:** scale it from `cv.width`, not
  from a constant.
- **Too many dots:** 2,000 to 5,000 is comfortable on a phone. Above about
  10,000, check frame time before going further.
- **Shader precision:** `precision mediump float;` is enough in the fragment
  shader for colour and alpha.

## 10. Checklist for a new piece

1. Decide the silhouette (text, image alpha, or drawn shape) and sample it to
   `N` points.
2. Pack the vertices into one interleaved buffer with a seed per dot.
3. Write a vertex shader with a small flow drift, a fit scale and point size
   from canvas width.
4. Write the fragment shader with crisp, glow and discard branches.
5. Draw the crisp pass, then the additive glow pass.
6. Add state (time, pause, events) in JS and feed it to uniforms.
7. Test in a headless browser: check the console for errors and take a
   screenshot at the size people will view it.

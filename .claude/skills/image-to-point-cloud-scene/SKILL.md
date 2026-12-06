---
name: image-to-point-cloud-scene
description: Turn an uploaded picture of any object (a bouquet of something other than flowers, a tree, a cake, an animal, a car, a sea creature, etc.) into a single self-contained, animated WebGL point-cloud web page in the same style as the Virtual-Bouquet project. Use when the user uploads or points to an image and asks for a virtual, 3D, point-cloud or "like the bouquet" version of it, or wants the bouquet process redone with a different subject.
---

# Image to point-cloud scene

## What the reference project is

`index.html` at the repo root is a procedurally generated WebGL scene. It is not a photo and it contains no image files. It is built from thousands of coloured points, generated in JavaScript from a seeded random number generator, and drawn with a small vertex/fragment shader.

The look and behaviour to keep:

- Black background, a soft drifting motion in every point (`flow()` in the vertex shader), and mouse parallax (the scene rotates a little with the pointer).
- Solid dots for surfaces, a soft twinkling glow around some points, faint grey lines joining nearby surface samples, and fine "hair" lines on petals.
- Optional gentle music, generated with the Web Audio API. No audio files.
- Space pauses the animation.
- A link to `pomodoro.html` (the project's Pomodoro timer). Keep it unless the user asks otherwise.
- One file, no dependencies, so GitHub Pages can serve it as is. The deploy workflow in `.github/workflows/static.yml` uploads the whole repo.

The job is to keep that engine and replace the subject. The subject's parts are rebuilt from the primitives that already exist in the file.

## Inputs

- The image. Open it with the Read tool and look at it. You can see images directly.
- The subject name, if the user gave one. Otherwise, use what the picture shows.
- Optional preferences: title, whether to keep music and the Pomodoro link, and whether the page should replace `index.html` or sit beside it.

Default: write a new page to `scenes/<subject-slug>/index.html` and leave the existing bouquet alone. Only replace `index.html` if the user asks.

Never copy the photo into the output. The result is built from geometry and colours you read off the picture.

## Step 1: analyse the picture

Write these notes down before coding. Keep them in your scratch notes, not in the output.

1. **Subject and count.** One object, or a group? For example "a teddy bear", or "three cupcakes with a ribbon". Name the overall silhouette and whether it is radially symmetric (like a flower head), vertically symmetric (like a tree or a figure), or free-form.
2. **Parts.** List every visible part from the outside in and the top down. For each part, give its shape family (see Step 2), an approximate position in a box from -1 to 1 on each axis (x to the right, y up, z toward the viewer), its orientation, and its size relative to the whole.
3. **Colours.** Three to five dominant colours per part, as 0 to 1 RGB. You can estimate by eye, or run a quick palette extraction (PIL must be installed):

   ```bash
   python3 - <<'EOF'
   from PIL import Image
   im = Image.open("/path/to/photo.jpg").convert("RGB").resize((96, 96))
   q = im.quantize(colors=6).convert("RGB")
   for n, (r, g, b) in sorted(q.getcolors(10**5), reverse=True):
       print(n, round(r/255, 2), round(g/255, 2), round(b/255, 2))
   EOF
   ```

   The counts show how much of the picture each colour covers. Treat the background colour as background, not as a part.

4. **Lighting.** Where does the light come from in the photo? The scene's light direction is `LIGHT`. Change it only if the photo's light is clearly from another side.

## Step 2: map each part to a primitive

These building blocks already exist in `index.html`:

| Shape family | Existing function | Use it for |
|---|---|---|
| Flat, curved organ | `addPetal(fr, opts, mode, nPts, nHair)` with `petalSurface(o)` | petals, leaves, fins, ears, wings, sails, blades, scales, flags |
| Oriented placement | `frame(center, axis)` returns `pt(p)` and `dir(p)` | placing any local-coordinate part along a direction |
| Tube | `addStem(a, ctrl, b, rad, n, col)` and `bouquetStem(top, axis, rad, col)` | stems, trunks, limbs, tails, handles, cords, antennae |
| Branching cluster | `spray(p, dir, len, depth)` with `floret(p, size)` | foliage, trees, coral, antlers, bushes, fuzzy tufts |
| Dense round face | the phyllotaxis disc inside `addSunflower` | faces, buttons, eyes, centres of round things, cookies, fruit tops, planets |
| Radial spikes | `addStamens(fr, L)` | whiskers, spikes, grass, fringe, bristles, rays |
| Satin band and bow | `addRibbon(center)` | belts, scarves, ties, bows, bands |
| Filler halo | the loops in `addBabysBreath()` | filling space around the subject with a fine cloud |

One primitive is missing and you will often need it. Add it near the other helpers:

```js
// Solid volume: points inside an ellipsoid. Use for bodies, fruit, frosting, clouds, rocks.
function addBlob(c, r, col, n) {          // c = centre [x,y,z], r = radii [rx,ry,rz]
  for (let i = 0; i < n; i++) {
    const th = rnd(0, TAU), cz = rnd(-1, 1), sz = Math.sqrt(1 - cz * cz);
    const d = [sz * Math.cos(th), sz * Math.sin(th), cz];
    const diff = Math.max(0, dot(d, LIGHT));
    const sh = (0.35 + 0.75 * diff) * rnd(0.9, 1.1);
    const k = Math.cbrt(rand());          // 1 = surface only; cbrt(rand()) = filled volume
    put(PTS, [c[0] + d[0] * r[0] * k, c[1] + d[1] * r[1] * k, c[2] + d[2] * r[2] * k],
      col.map(x => Math.min(1, x * sh)), [0, 0, 0], rand(), 0);
    if (i % 60 === 0) surfSamples.push([c[0] + d[0] * r[0], c[1] + d[1] * r[1], c[2] + d[2] * r[2]]);
  }
}
```

**Worked example, the bouquet itself.** This is how the existing scene maps:

| Photo part | Primitive | Function |
|---|---|---|
| Sunflower head | phyllotaxis disc, two rings of ray petals, green bracts | `addSunflower` |
| Lily | two rings of three petals, plus 7 stamens | `addLily` |
| Baby's breath | recursive branching with florets at each tip | `addBabysBreath` / `spray` |
| Stems gathered at one point | tubes that all end at `TIE`, then at `ROOT_Y` | `bouquetStem` |
| Leaves | flat leaf petals in `'leaf'` mode | `addLeaf` |
| Bow and ribbon | satin band with loops and tails | `addRibbon` |

**Other subjects, to show the idea:**

- *Tree:* trunk with `addStem` (thick radius, brown). Canopy from several `spray()` calls fanned out from the top, or several `addBlob` clumps in greens. Falling leaves from `addLeaf`.
- *Cupcake:* a squashed `addBlob` for the case, a swirl of smaller `addBlob`s for the frosting, a small red `addBlob` for the cherry, and an `addRibbon` for the wrapper.
- *Teddy bear or animal:* `addBlob` for head and body, `addBlob` ears or `addPetal` ears tilted outward, `addSunflower`-style discs for eyes, and `addStem` for limbs.
- *Fish or sea creature:* an elongated `addBlob` for the body, `addPetal` in `'leaf'` mode for fins and tail, small `addBlob`s for bubbles.

### Pitfalls with `addPetal`

- `mode` only has real colour branches for `'lily'`, `'sun'` and `'leaf'`. Any other mode falls through to the lily colouring on the front face. To make a new colour, add a branch for your mode in `addPetal`.
- `HAIR_COL[mode]` is looked up for every mode. If you add a mode, add a `HAIR_COL` entry, or pass `nHair = 0`. Otherwise `hc[0]` throws.

## Step 3: lay out the scene

- **Coordinates.** The camera is fixed. x is right, y is up, and z points toward the viewer. Keep the subject roughly inside `|x| ≤ 1.3`, `|y| ≤ 1.3` and `-1 ≤ z ≤ 1`. The bouquet's stems reach y ≈ -2.15, so tall subjects can extend low. If the subject is tall or wide, adjust the scale in `frameLoop`, which currently sets `uF` (the projection scale).
- **Parts.** Give each part a centre and an axis. Build oriented parts with `frame(center, axis)` so they sit in the right direction, and pass local coordinates into `addPetal`.
- **Depth.** Parts that are in front need `z` larger than parts behind. Use `z` offsets of 0.1 to 0.5 between layers so they read as 3D.
- **Shading.** Shade every point as `colour * (ambient + k * max(0, dot(normal, LIGHT)))`. Use a small random factor (`rnd(0.9, 1.1)`) so the surface looks grainy, as the original does.
- **Density.** Target about 150,000 to 400,000 points in total. The bouquet is in this range. Count them by logging `PTS.length / 11` at the end of `buildScene()`, then remove the log. Points are 11 floats each: position (3), colour (3), vector (3), seed (1), flag (1).
- **Determinism.** Use `rand()` and `rnd()` for everything that builds the scene, so the layout is the same on every load. Change the seed `_s` for a different arrangement. Never use `Math.random()` in the builders. Only the music uses it.
- **Connecting lines.** Push a sample point into `surfSamples` for any surface you want joined by the faint grey lines. The line-drawing code at the end of `buildScene()` does the rest.

## Step 4: build the page

1. Create `scenes/<subject-slug>/index.html` by copying `index.html` from the repo root.
2. **Keep unchanged:**
   - the helper functions (`TAU`, `rand`, `rnd`, `clamp`, `smooth`, `mix3`, `norm`, `cross`, `dot`, `LIGHT`, `put`, `frame`)
   - `petalSurface`, `addPetal`, `addStem`, `bouquetStem`, `twig`, `floret`, `spray`, `addRibbon`, `addLeaf`
   - the WebGL block (`VS`, `FS`, `buf`, `bind`, `resize`), the pointer and keyboard handlers, the audio block, and `frameLoop`
   - the `#timer` link to `pomodoro.html`, unless the user says to remove it
3. **Replace:**
   - the `C` palette and the `HAIR_COL` entries with colours from the photo
   - the flower-specific builders you no longer need (`lilyOpts`, `addLily`, `addSunflower`, `addBabysBreath`, `addStamens`), or leave them unused and remove them later
   - the body of `buildScene()`. Keep the connecting-lines code at its end.
   - the `<title>` element
4. Keep `B` in step with the buffers you use. Everything goes into `PTS`, `HAIR`, `CONN` or `GLOW` through `put`, so the buffer list usually needs no change.
5. Make sure every vertex is added with `put(...)` (11 floats) and every line is added as a pair of vertices. The `HAIR` and `CONN` buffers are drawn as lines, so an odd count draws the wrong segments.

## Step 5: verify

Do not hand over the page without checking it runs and looks right.

1. **Load it headless.** Use the pre-installed Playwright Chromium (do not run `playwright install`):

   ```js
   // scratch file, outside the repo
   const { chromium } = require('playwright');
   (async () => {
     const browser = await chromium.launch({ args: ['--use-gl=swiftshader', '--enable-unsafe-swiftshader'] });
     const page = await browser.newPage({ viewport: { width: 1280, height: 800 }, deviceScaleFactor: 2 });
     const errors = [];
     page.on('console', m => { if (m.type() === 'error') errors.push(m.text()); });
     page.on('pageerror', e => errors.push(String(e)));
     await page.goto('file:///home/user/Virtual-Bouquet/scenes/<subject-slug>/index.html');
     await page.waitForTimeout(3000);
     await page.screenshot({ path: '<scratchpad>/scene-check.png' });   // write to the session scratchpad
     console.log(errors.length ? errors : 'no console errors');
     await browser.close();
   })();
   ```

   Put the script and the screenshot in the session scratchpad directory, outside the repo.

   If `gl` is `null`, WebGL did not start. Try the launch args above, and check that the file is served without the shader failing to compile. Shader compile errors are thrown at load and show in the console.

2. **Look at the screenshot.** Open it with the Read tool and compare it with the photo. Check that each part is in the right place and roughly the right colour, that nothing is off-screen, and that the subject is recognisable. Fix the layout if it is not.
3. **Check the point count and the console.** The console should show no errors. The point count should be in the target range.
4. **Check the motion.** Move the pointer in the script and confirm the view changes. Space should pause.

## Step 6: deliver

- Commit and push only when the user asks. Put the page on the branch the user names.
- Tell the user, in the final message:
  - the path of the new page
  - a short table of which photo parts map to which primitives
  - what you simplified or dropped, and why
  - which reading of the request you took (for example, that the bouquet page was left unchanged)
- Keep the README credit (divyashrma18's lily repository) if the new page is derived from this code.

## Things that go wrong

- **Blank screen.** Check the camera scale (`uF`), the point size (`uPs`), and whether every point is inside the view. Log the bounding box of `PTS` to check.
- **Subject too small or too big.** Adjust `uF` in `frameLoop`, or scale the coordinates in the builders.
- **Wrong or muddy colours.** Shading multiplies colour by `(ambient + diffuse)`. If everything is dark, raise the ambient term. Colours above 1 are clamped by `Math.min(1, …)`.
- **Parts that look flat.** Add depth with `z` offsets, add `rnd` jitter, and give petals a larger `k` (cupping) or `ruf` (ruffling).
- **Slow page.** Reduce the point counts in the builders. Large counts on petals and stems cost the most.
- **Lines that cross the subject.** Use fewer `surfSamples`, or only push samples on the outer surface.

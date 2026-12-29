---
name: 3d-animation-maker
description: Creates 3D animations from a description, as a single HTML file that plays in any modern browser, can be rotated with the mouse and exports to video. Use this skill whenever the user asks for a 3D animation, a looping 3D scene, an animated 3D logo, product, planet, character or object, a 3D background or an animated 3D explainer, even if they don't mention Three.js or a file format, including requests like "animate this in 3D", "make a 3D loop for Instagram", "crea un'animazione 3D" or "fammi un video 3D". Do not use it for 2D animation, video editing, playable games, 3D printing or CAD models, or work inside Blender or Unity.
metadata:
  version: "1.0.0"
  tags: "3d, animation, threejs, webgl, video, motion"
---

# 3D Animation Maker

Turn a description into a finished 3D animation: one HTML file with play, scrub, drag-to-rotate and "Save video" already working. Models are built in code from shapes, so no 3D files or software are needed.

## Workflow

1. **Settle the idea.** Pick one subject, one main action, a mood and a length. If the user left things open, choose and say what you chose; ask only when the subject itself is unclear. Write the timeline in a line or two before coding: "0-30% the box drops and bounces, 30-60% the lid opens, 60-100% confetti".
2. **Copy `assets/template.html`** to the output file, named after the subject. Replace only the block between `SCENE START` and `SCENE END`. The engine below it handles lights, resizing, controls, video export and errors, and has been tested, so rewriting it only adds bugs.
3. **Build the still first.** Get one good-looking frame before animating. A weak model doesn't improve by moving.
4. **Animate, then look.** Follow "Check the result" below.
5. **Deliver** the file with one or two sentences: what happens, and how to save the video. Offer one or two concrete variations.

For a fuller scene (procedural planet, rocket, smoke trail, moving camera), read the scene block in `examples/rocket-orbit.html`.

## Writing the scene

`CONFIG` sets title, `duration` in seconds, `loop`, `background`, `camera` and `exportSize` (`[1080, 1080]` square, `[1080, 1920]` vertical, `[1920, 1080]` landscape).

`buildScene(scene, { camera, renderer, key, rim })` creates the objects once and returns `(p, view) => { ... }`, called at every frame:

- `p` is the position in the animation, from 0 to 1.
- `view.position` and `view.target` move the camera. They reset to `CONFIG.camera` at every frame, so set or offset them, don't accumulate.

**Compute everything from `p`.** Don't use clocks, `Math.random()` or `x += speed` in the update. This is what makes scrubbing, video export and seamless loops work: the same `p` must always give the same frame.

Helpers already in the file: `material(color, options)`, `mesh(geometry, material, parent)` (with shadows), `segment(p, a, b)` for the progress of one part of the timeline, `ease.inOut / out / back / bounce`, `lerp`, `clamp`, `fract`, `seeded(n)` for repeatable random numbers, `TAU`.

```js
const open = ease.back(segment(p, .3, .5));   // the lid opens between 30% and 50%
lid.rotation.x = lerp(0, -1.9, open);
```

### Seamless loops

A loop works when `p = 0` and `p = 1` look identical:
- Rotation: a whole number of turns, `p * TAU * n`. Oscillation: `Math.sin(p * TAU * n)`, with `n` a whole number.
- Particles: give each one its own offset, `age = fract(p + i / count)`, and make it invisible at both ends of its life.
- One-off actions (something opens or assembles): undo them before the end, or set `loop: false`.

## Making it look good

- **Shape:** combine simple shapes into a clear silhouette. `LatheGeometry` makes bottles, cups and rockets; `ExtrudeGeometry` makes logos and flat shapes; `TubeGeometry` makes cables and paths. Add two or three details that make the subject recognizable.
- **Style:** choose one and keep it. Low-poly means `flatShading: true` with few faces; clay means high roughness and soft colors; product shots mean smooth shapes, low roughness and some `metalness`.
- **Color:** three to five colors, with the accent on the subject. Keep the background quiet and different in brightness from the subject.
- **Movement:** ease everything, since constant speed feels mechanical except for spinning and orbiting. Add anticipation before a big move, a small overshoot after it, and offset the timing of repeated objects by a few percent.
- **Camera:** one slow move at most. Keep the subject at roughly half to two thirds of the frame and check it never leaves it.
- **Light:** the template covers most scenes. Shadows reach about 8 units from the center, so build the scene at that scale, with subjects 1 to 4 units tall.
- **Text and logos:** draw text on a canvas and use it as a texture, or trace a simple logo as a `Shape`. Don't approximate a real brand's logo from memory: ask for the SVG.

## Check the result

Open the page in a browser if you have one. Local previews sometimes block the internet, which leaves the page on "Loading 3D…"; serve the folder on localhost instead.

1. The console has no errors.
2. `anim.seek(0.25)` jumps to a frame. Take screenshots at 0, .25, .5 and .75 and really look: is the subject recognizable, well framed and lit? Do parts float or cut into each other? Fix what you see.
3. `anim.checkLoop()` gives the percentage of pixels that jump when the loop restarts. It should be 0; look for the cause if it isn't.
4. Check a narrow window too, since many people will open it on a phone.
5. `anim.info.render` shows the load. Aim for under 200 calls and 300,000 triangles; use `InstancedMesh` for hundreds of copies.

If you can't open a browser, reread the scene for typos, unknown names and non-integer loop multiples, and tell the user you haven't seen it run.

## Limits to be open about

- The file loads Three.js 0.170 from cdnjs, so it needs the internet to start. For offline use, download that file and change the address in the import map to a local path, then serve the folder: browsers don't load local modules from a double-clicked file.
- "Save video" records one loop in real time, so the tab must stay visible. It gives MP4 or WebM depending on the browser, with no sound. Some embedded previews block downloads: open the file in a normal browser tab.
- Shapes built in code suit stylized scenes. For realistic people, animals or exact products, say so and suggest a stylized version, or ask for a GLB model. Loading one needs the `GLTFLoader` add-on, which the template doesn't include.

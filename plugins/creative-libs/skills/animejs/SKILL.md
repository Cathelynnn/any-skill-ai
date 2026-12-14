---
name: animejs
description: Animate DOM elements, CSS properties, SVG and JS objects with anime.js v4 (timelines, staggers, easings, SVG path drawing and morphing). Use when a web page, artifact or UI needs tweened motion outside of Remotion, or when the user mentions anime.js.
---

# anime.js (v4)

Upstream: https://github.com/juliangarnier/anime · Docs: https://animejs.com/documentation · License: MIT

## Install
```bash
npm i animejs
```
v4 uses named ESM imports. Old v3 code (`anime({ targets })`) does not work in v4.

## Core API
```js
import { animate, createTimeline, stagger, svg, utils } from 'animejs';

animate('.box', {
  x: 240,                 // translateX shorthand
  rotate: '1turn',
  opacity: [0, 1],        // from → to
  duration: 800,
  delay: stagger(80),     // per-element offset
  ease: 'outExpo',        // v4 easing names: in/out/inOut + Quad, Cubic, Expo, Back, Elastic...
  loop: false,
});

const tl = createTimeline({ defaults: { duration: 600, ease: 'outQuad' } });
tl.add('.title', { y: [-40, 0], opacity: [0, 1] })
  .add('.sub',   { opacity: [0, 1] }, '-=300');   // overlap 300ms

// SVG line drawing
animate(svg.createDrawable('path'), { draw: ['0 0', '0 1'], duration: 1500 });
// Morph one path into another
animate('#a', { d: svg.morphTo('#b'), duration: 1000 });
```
Controls: every animation/timeline has `.play() .pause() .restart() .reverse() .seek(ms)`.

## Tips
- In Remotion, do NOT let anime.js drive time by itself. Create with `autoplay: false` and call `.seek((frame / fps) * 1000)` every frame, or use Remotion's `interpolate`/`spring` instead.
- Animate `transform` and `opacity` for smooth 60fps. Avoid animating layout properties (width, top).
- `utils.set(target, props)` sets values without animating.

---
name: motion-canvas
description: Build code-driven explainer animations with Motion Canvas (TypeScript generator scenes, signals, tweens, Code/Latex nodes) and render them to video. Use when the user wants Motion Canvas specifically, or a programmatic animation tied to voiceover timing that is not a Remotion/React project.
---

# Motion Canvas

Upstream: https://github.com/motion-canvas/motion-canvas · Docs: https://motioncanvas.io/docs · License: MIT

## Start a project
```bash
npm init @motion-canvas@latest   # pick a name, then:
cd my-animation && npm install && npm start   # editor at http://localhost:9000
```
Rendering: in the editor open Video Settings → choose the exporter (image sequence, or FFmpeg/video with `@motion-canvas/ffmpeg`) → Render.

## Scene shape
```tsx
import {makeScene2D, Circle, Txt} from '@motion-canvas/2d';
import {createRef, all, waitFor, easeInOutCubic} from '@motion-canvas/core';

export default makeScene2D(function* (view) {
  const circle = createRef<Circle>();
  view.add(<Circle ref={circle} size={120} fill="#e13238" />);

  yield* circle().scale(2, 0.6, easeInOutCubic);         // tween: value, seconds, easing
  yield* all(circle().x(300, 1), circle().fill('#3b82f6', 1)); // run in parallel
  yield* waitFor(0.5);
});
```
Register scenes in `src/project.ts`: `makeProject({ scenes: [example] })`.

## Key ideas
- Time is driven by generators: `yield*` waits for an animation. Use `all`, `any`, `chain`, `sequence`, `loop`, `delay`.
- Signals (`createSignal`) are reactive values; props can be functions of other signals.
- `waitUntil('event-name')` creates draggable time markers in the editor to sync with voiceover. Add audio via `makeProject({ audio })`.
- Nodes: `Rect, Circle, Line, Txt, Img, Video, Code, Latex, Layout` (flexbox layout).

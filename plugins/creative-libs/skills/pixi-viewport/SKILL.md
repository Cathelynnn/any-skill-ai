---
name: pixi-viewport
description: Add a pannable, zoomable, draggable 2D camera/viewport to PixiJS apps with pixi-viewport (drag, pinch, wheel zoom, decelerate, bounce, clamp, follow, snap). Use for maps, infinite canvases, whiteboards, node graphs or 2D game worlds built with PixiJS.
---

# pixi-viewport

Upstream: https://github.com/pixijs-userland/pixi-viewport · License: MIT
Version note: pixi-viewport v6+ targets PixiJS v8. For PixiJS v7 use pixi-viewport v5.

```bash
npm i pixi.js pixi-viewport
```

```js
import { Application, Graphics } from 'pixi.js';
import { Viewport } from 'pixi-viewport';

const app = new Application();
await app.init({ resizeTo: window, background: '#111' });
document.body.appendChild(app.canvas);

const viewport = new Viewport({
  screenWidth: window.innerWidth,
  screenHeight: window.innerHeight,
  worldWidth: 4000,
  worldHeight: 4000,
  events: app.renderer.events,   // required in v8
});
app.stage.addChild(viewport);

viewport.drag().pinch().wheel().decelerate()
  .clamp({ direction: 'all' })
  .clampZoom({ minScale: 0.2, maxScale: 4 });

viewport.addChild(new Graphics().rect(0, 0, 200, 200).fill(0xff3366));
```

## Useful calls
- `viewport.moveCenter(x, y)`, `viewport.setZoom(scale, true)`, `viewport.fit()`, `viewport.fitWorld()`
- `viewport.animate({ position, scale, time, ease })` for camera moves
- `viewport.follow(sprite, { speed })`, `viewport.snap(x, y)`, `viewport.snapZoom({...})`
- Events: `moved`, `zoomed`, `drag-start`, `drag-end`, `clicked`
- Call `viewport.resize(w, h)` on window resize.
- `viewport.toWorld(screenPoint)` / `toScreen(worldPoint)` to convert coordinates.

---
name: d3-interpolate
description: Blend between two values of any type (numbers, colors, strings with numbers, arrays, objects, transforms, zoom views) with d3-interpolate. Use for custom tweening, color ramps, smooth chart transitions or when Remotion's interpolate only handles numbers.
---

# d3-interpolate

Upstream: https://github.com/d3/d3-interpolate · License: ISC

```bash
npm i d3-interpolate
```
An interpolator is a function `t ∈ [0,1] → value`.

```js
import {
  interpolate, interpolateNumber, interpolateRound,
  interpolateRgb, interpolateHsl, interpolateLab, interpolateHcl,
  interpolateString, interpolateArray, interpolateObject,
  interpolateTransformCss, interpolateZoom, interpolateBasis,
  piecewise, quantize,
} from 'd3-interpolate';

interpolate(10, 20)(0.5);                       // 15  (auto-picks type)
interpolateRgb('steelblue', 'brown')(0.5);       // "rgb(142, 92, 109)"
interpolateRgb.gamma(2.2)('red', 'blue');        // gamma-corrected
interpolateString('300px 12px', '500px 36px')(0.5); // "400px 24px"
interpolateLab('#fff', '#000');                  // perceptual color blend
piecewise(interpolateRgb, ['red', 'green', 'blue']); // multi-stop ramp
quantize(interpolateHcl('#f00', '#00f'), 5);     // 5 evenly spaced samples
interpolateZoom([x0, y0, w0], [x1, y1, w1]);     // smooth pan+zoom; has .duration
```

## With Remotion
```tsx
const t = interpolate(frame, [0, 30], [0, 1], { extrapolateRight: 'clamp' }); // remotion
const color = interpolateLab('#0ea5e9', '#f43f5e')(Easing.inOut(Easing.cubic)(t));
```
Pass `t` through an easing first; d3-interpolate itself is linear.

---
name: maath
description: Math helpers for three.js / react-three-fiber from pmndrs/maath — frame-rate independent damping, easing, random point distributions, buffer/vector/matrix/geometry utilities. Use for smooth camera or object motion, particle fields, or random sampling in 3D scenes.
---

# maath (pmndrs/math)

Upstream: https://github.com/pmndrs/maath · npm package name: `maath` · License: MIT

```bash
npm i maath
```

## Easing / damping (the most used part)
```js
import { easing } from 'maath';
useFrame((state, delta) => {
  easing.damp3(mesh.current.position, [x, y, z], 0.25, delta); // smoothTime, delta
  easing.dampE(mesh.current.rotation, [0, angle, 0], 0.25, delta);
  easing.dampC(material.color, '#ff0055', 0.2, delta);
  easing.dampLookAt(camera, target, 0.3, delta);
});
```
Also `damp` (scalar on obj[prop]), `damp2`, `damp4`, `dampQ` (quaternion), `dampS` (spherical), `dampM` (matrix).

## Random distributions
```js
import { random } from 'maath';
const points = random.inSphere(new Float32Array(5000 * 3), { radius: 1.5 });
random.onSphere(buf, { radius }); random.inCircle(buf2d, { radius });
random.inBox(buf, { sides: [1,1,1] }); random.inRect(...);
```
Feed into `<Points positions={points}>` from @react-three/drei.

## Others
`buffer` (map/lerp/swizzle typed arrays), `misc` (clamp, remap, lerp, fibonacciOnSphere, deg/rad), `geometry` (RoundedPlaneGeometry), `triangle`, `vector2/3`, `matrix`.

Note: in Remotion, `delta` is not frame-locked. Damping depends on history, so renders may differ per frame. Prefer deterministic `interpolate` for final video, and keep damping for interactive scenes.

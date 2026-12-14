---
name: threejs
description: Build 3D scenes in the browser with three.js (renderer, scene, camera, meshes, materials, lights, GLTF loading, controls, post-processing) and with react-three-fiber. Use for any WebGL/WebGPU 3D work, product viewers, 3D backgrounds, or 3D inside Remotion via @remotion/three.
---

# three.js

Upstream: https://github.com/mrdoob/three.js · Docs: https://threejs.org/docs · Examples: https://threejs.org/examples · License: MIT

```bash
npm i three          # + @types/three for TS
npm i @react-three/fiber @react-three/drei   # React way
```

## Minimal vanilla scene
```js
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(devicePixelRatio);
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 0.1, 100);
camera.position.set(0, 1, 4);
new OrbitControls(camera, renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff, 0x444444, 2));
const mesh = new THREE.Mesh(new THREE.BoxGeometry(), new THREE.MeshStandardMaterial({ color: 0x4f46e5 }));
scene.add(mesh);
new GLTFLoader().load('/model.glb', (g) => scene.add(g.scene));

renderer.setAnimationLoop((t) => { mesh.rotation.y = t / 1000; renderer.render(scene, camera); });
```

## React Three Fiber
```tsx
<Canvas camera={{ position: [0, 1, 4] }}>
  <ambientLight /> <directionalLight position={[3, 5, 2]} />
  <mesh rotation-y={angle}><boxGeometry /><meshStandardMaterial color="hotpink" /></mesh>
  <OrbitControls />   {/* drei */}
</Canvas>
```

## In Remotion
Use `<ThreeCanvas>` from `@remotion/three` and drive rotation/position from `useCurrentFrame()`. Never use `useFrame` or `setAnimationLoop` for timing in renders (see the remotion-markup `3d.md` rule).

## Tips
- Addons live in `three/addons/...` (no longer `examples/jsm`).
- Use `MeshStandardMaterial` + an environment map (`RoomEnvironment` / drei `<Environment>`) for good-looking PBR.
- Dispose geometries, materials and textures when removing objects.
- `WebGPURenderer` exists (`three/webgpu`) with TSL node materials; WebGL is still the safest default.

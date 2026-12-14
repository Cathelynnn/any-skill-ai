---
name: three-mesh-bvh
description: Speed up raycasting, collision and spatial queries on large three.js meshes with a bounding volume hierarchy (three-mesh-bvh). Use when raycasts/hover picking are slow, for mesh-vs-mesh intersection, closest-point queries, character collision against level geometry, or GPU path tracing setup.
---

# three-mesh-bvh

Upstream: https://github.com/gkjohnson/three-mesh-bvh · License: MIT

```bash
npm i three-mesh-bvh
```

## Fast raycasting (patch three once)
```js
import * as THREE from 'three';
import { computeBoundsTree, disposeBoundsTree, acceleratedRaycast } from 'three-mesh-bvh';

THREE.BufferGeometry.prototype.computeBoundsTree = computeBoundsTree;
THREE.BufferGeometry.prototype.disposeBoundsTree = disposeBoundsTree;
THREE.Mesh.prototype.raycast = acceleratedRaycast;

mesh.geometry.computeBoundsTree();
raycaster.firstHitOnly = true;      // much faster when you only need the nearest hit
```

## Direct BVH queries
```js
import { MeshBVH } from 'three-mesh-bvh';
const bvh = new MeshBVH(geometry);
bvh.intersectsSphere(sphere);
bvh.intersectsBox(box, boxToMeshMatrix);
bvh.intersectsGeometry(otherGeometry, otherToThisMatrix);
bvh.closestPointToPoint(point, target);
bvh.shapecast({ intersectsBounds, intersectsTriangle }); // custom traversal
```

## Notes
- Build the BVH once per static geometry. For deforming meshes use `bvh.refit()`.
- For skinned/morphed meshes use `StaticGeometryGenerator` to bake, then build.
- In React Three Fiber, drei offers `<Bvh>` to wrap a scene.
- Heavy builds can go to a worker via `GenerateMeshBVHWorker`.

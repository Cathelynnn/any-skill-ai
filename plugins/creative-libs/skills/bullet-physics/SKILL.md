---
name: bullet-physics
description: Simulate rigid bodies, soft bodies, collisions and robots with Bullet Physics — via PyBullet (Python) for quick sims/robotics/RL, or ammo.js (Bullet compiled to WASM) for physics in three.js web scenes. Use for falling/stacking objects, ragdolls, vehicles, or baking physics motion into an animation.
---

# Bullet Physics (bullet3 / PyBullet / ammo.js)

Upstream: https://github.com/bulletphysics/bullet3 · PyBullet quickstart guide is in `docs/` of the repo · License: zlib

## PyBullet (easiest)
```bash
pip install pybullet
```
```python
import pybullet as p, pybullet_data
p.connect(p.DIRECT)                       # p.GUI for a window
p.setAdditionalSearchPath(pybullet_data.getDataPath())
p.setGravity(0, 0, -9.81)
plane = p.loadURDF('plane.urdf')
cube  = p.loadURDF('cube_small.urdf', [0, 0, 2])
# or build shapes:
col = p.createCollisionShape(p.GEOM_SPHERE, radius=0.2)
ball = p.createMultiBody(baseMass=1, baseCollisionShapeIndex=col, basePosition=[0.3, 0, 3])

p.setTimeStep(1/240)
frames = []
for i in range(240 * 4):
    p.stepSimulation()
    if i % 8 == 0:                                  # 30 fps samples
        pos, orn = p.getBasePositionAndOrientation(cube)
        frames.append((pos, orn))                   # bake to JSON for Remotion/three.js/Blender
```
Also: `getContactPoints`, `applyExternalForce`, `setJointMotorControl2`, `loadURDF/loadMJCF/loadSDF`, `getCameraImage` for renders.

## Web (three.js)
Use `ammo.js` (Bullet → WASM). three.js has `three/addons/physics/AmmoPhysics.js` as a simple helper. For new web projects, Rapier (`@dimforge/rapier3d`) or `@react-three/rapier` is often simpler; same concepts.

## C++
Build with CMake (`cmake -B build && cmake --build build`), link `BulletDynamics BulletCollision LinearMath`. Core loop: `btDiscreteDynamicsWorld::stepSimulation(dt, maxSubSteps)`.

## Tips
- For deterministic video, simulate once and **bake** positions per frame, then play the baked data back (Remotion frames must be reproducible).
- Keep the fixed timestep small (1/240) and objects not too tiny or too fast, or they tunnel through each other. Enable CCD for fast objects.

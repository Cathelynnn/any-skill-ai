---
name: blender
description: Automate Blender from the command line and Python (bpy) — headless renders, scene building, importing/exporting GLB/FBX/OBJ, procedural modeling, batch conversions, and rendering frames for video. Use when a task needs real 3D modeling, Cycles/EEVEE rendering, or asset conversion for three.js.
---

# Blender (bpy scripting)

Upstream: https://github.com/blender/blender (mirror; main dev at projects.blender.org) · Docs: https://docs.blender.org/api/current/ · License: GPL (Blender itself; your scripts/output can be any license)

## Install (Linux, headless)
Download from https://www.blender.org/download/ and extract, or `snap install blender --classic`. `apt install blender` works but is often older.
Python module alternative: `pip install bpy` (needs the matching Python version).

## Headless run
```bash
blender -b scene.blend -o //out/frame_#### -F PNG -f 1        # render frame 1
blender -b scene.blend -s 1 -e 120 -a                          # render animation
blender -b --python build_scene.py -- --size 2                 # run script; args after --
blender -b --factory-startup --python-expr "import bpy; print(bpy.app.version_string)"
```
Engines: `-E CYCLES` or `-E BLENDER_EEVEE_NEXT` (4.2+). EEVEE needs a GPU/display; headless servers usually use Cycles on CPU.

## Script skeleton
```python
import bpy, sys
argv = sys.argv[sys.argv.index('--') + 1:] if '--' in sys.argv else []

bpy.ops.wm.read_factory_settings(use_empty=True)
bpy.ops.mesh.primitive_uv_sphere_add(radius=1, location=(0, 0, 1))
obj = bpy.context.active_object
mat = bpy.data.materials.new('Red'); mat.use_nodes = True
mat.node_tree.nodes['Principled BSDF'].inputs['Base Color'].default_value = (1, 0.1, 0.1, 1)
obj.data.materials.append(mat)

obj.location.z = 0; obj.keyframe_insert('location', frame=1)
obj.location.z = 3; obj.keyframe_insert('location', frame=60)

bpy.ops.object.camera_add(location=(6, -6, 4), rotation=(1.1, 0, 0.785))
bpy.context.scene.camera = bpy.context.active_object
bpy.ops.object.light_add(type='SUN', location=(4, 4, 8))

s = bpy.context.scene
s.render.engine = 'CYCLES'; s.cycles.samples = 64
s.render.resolution_x, s.render.resolution_y = 1920, 1080
s.render.filepath = '/tmp/out/frame_'
bpy.ops.render.render(animation=True)

bpy.ops.export_scene.gltf(filepath='/tmp/out/model.glb', export_format='GLB')  # for three.js
```

## Tips
- Prefer `bpy.data` (direct data API) over `bpy.ops` in loops; ops depend on context and are slow.
- Render to PNG sequences, then combine with FFmpeg (see the ffmpeg skill).
- Importers: `bpy.ops.import_scene.gltf`, `bpy.ops.wm.obj_import`, `bpy.ops.import_scene.fbx`.

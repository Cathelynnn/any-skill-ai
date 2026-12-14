# any-skill-ai

Kumpulan skill dan plugin buat Claude Code / Claude.

## Cara pasang
Di Claude Code:
```
/plugin marketplace add Cathelynnn/any-skill-ai
/plugin install remotion@any-skill-ai
/plugin install creative-libs@any-skill-ai
/plugin install explainer-videos@any-skill-ai
/plugin install explainer3d-reel@any-skill-ai
/plugin install elsewhere-shorts@any-skill-ai
```

## Isi
| Plugin | Skill | Sumber |
|---|---|---|
| `explainer-videos` | explainer-videos | upload sendiri |
| `explainer3d-reel` | explainer3d-reel (video cerita 3D, butuh API key VidLab + ElevenLabs) | upload sendiri |
| `elsewhere-shorts` | elsewhere-shorts (Shorts 3D pakai three.js, gratis, butuh Node + Chrome + ffmpeg) | kit dari Nico (@nicoovance), lisensi MIT |
| `remotion` | 14 skill Remotion (create, render, studio, markup, captions, maps, dll.) | disalin dari [remotion-dev/skills](https://github.com/remotion-dev/skills) @ `95b307d` (v4.0.549) |
| `creative-libs` | animejs, motion-canvas, d3-interpolate, maath, threejs, three-mesh-bvh, react-postprocessing, gl-react, pixi-viewport, blender, bullet-physics, tonejs, audiowaveform, ffmpeg-wasm, ffmpeg | ditulis sebagai panduan pakai; kode library-nya tetap di repo aslinya |

Repo library aslinya (anime, three.js, Blender, FFmpeg, dll.) **bukan** skill, jadi kodenya nggak disalin ke sini. Tiap skill di `creative-libs` nyantumin link upstream dan lisensinya.

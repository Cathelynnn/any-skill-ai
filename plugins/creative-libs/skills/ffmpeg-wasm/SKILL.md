---
name: ffmpeg-wasm
description: Run FFmpeg entirely in the browser with ffmpeg.wasm (@ffmpeg/ffmpeg 0.12+) — trim, convert, compress, extract audio, make GIFs, or encode canvas frames to video without a server. Use for client-side video tools; for servers prefer native FFmpeg.
---

# ffmpeg.wasm

Upstream: https://github.com/ffmpegwasm/ffmpeg.wasm · Docs: https://ffmpegwasm.netlify.app · License: MIT (wrapper); core is FFmpeg (LGPL/GPL depending on build)

```bash
npm i @ffmpeg/ffmpeg @ffmpeg/util
```

```js
import { FFmpeg } from '@ffmpeg/ffmpeg';
import { fetchFile, toBlobURL } from '@ffmpeg/util';

const ffmpeg = new FFmpeg();
ffmpeg.on('log', ({ message }) => console.log(message));
ffmpeg.on('progress', ({ progress }) => setPct(Math.round(progress * 100)));

const base = 'https://unpkg.com/@ffmpeg/core@0.12.10/dist/esm';
await ffmpeg.load({
  coreURL: await toBlobURL(`${base}/ffmpeg-core.js`, 'text/javascript'),
  wasmURL: await toBlobURL(`${base}/ffmpeg-core.wasm`, 'application/wasm'),
});

await ffmpeg.writeFile('in.mp4', await fetchFile(file));
await ffmpeg.exec(['-i', 'in.mp4', '-ss', '2', '-t', '5', '-vf', 'scale=720:-2', '-c:v', 'libx264', '-crf', '28', 'out.mp4']);
const data = await ffmpeg.readFile('out.mp4');
video.src = URL.createObjectURL(new Blob([data.buffer], { type: 'video/mp4' }));
```

## Notes
- Old 0.11 API (`createFFmpeg`, `ffmpeg.run`, `ffmpeg.FS`) is gone; use `load/exec/writeFile/readFile`.
- Multi-threaded core (`@ffmpeg/core-mt`) needs `SharedArrayBuffer`, i.e. headers `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`.
- Single-thread wasm is ~10–20x slower than native and memory is limited (~2 GB). Keep inputs small.
- With Vite, exclude it from pre-bundling: `optimizeDeps: { exclude: ['@ffmpeg/ffmpeg', '@ffmpeg/util'] }`.
- Many simple browser jobs are now faster with WebCodecs/Mediabunny (see remotion-multimedia).

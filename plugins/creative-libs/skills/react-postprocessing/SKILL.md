---
name: react-postprocessing
description: Add post-processing effects (bloom, depth of field, vignette, chromatic aberration, noise, SSAO, outline, glitch, tone mapping) to react-three-fiber scenes with @react-three/postprocessing. Use to make 3D renders look cinematic or stylized.
---

# react-postprocessing

Upstream: https://github.com/pmndrs/react-postprocessing · Docs: https://react-postprocessing.docs.pmnd.rs · License: MIT

```bash
npm i @react-three/postprocessing postprocessing
```

```tsx
import { Canvas } from '@react-three/fiber';
import { EffectComposer, Bloom, DepthOfField, Vignette, Noise, ChromaticAberration, ToneMapping }
  from '@react-three/postprocessing';
import { BlendFunction, ToneMappingMode } from 'postprocessing';

<Canvas>
  {/* scene ... */}
  <EffectComposer multisampling={4}>
    <Bloom intensity={1.2} luminanceThreshold={0.8} mipmapBlur />
    <DepthOfField focusDistance={0.02} focalLength={0.05} bokehScale={3} />
    <ChromaticAberration offset={[0.001, 0.001]} />
    <Noise opacity={0.03} blendFunction={BlendFunction.OVERLAY} />
    <Vignette offset={0.3} darkness={0.7} />
    <ToneMapping mode={ToneMappingMode.ACES_FILMIC} />
  </EffectComposer>
</Canvas>
```

Also: `SSAO`/`N8AO`, `Outline` + `Selection`/`Select`, `Glitch`, `Pixelation`, `DotScreen`, `Scanline`, `HueSaturation`, `BrightnessContrast`, `LUT`, `GodRays`, `SMAA`.

## Tips
- All effects merge into as few passes as possible, so order inside `<EffectComposer>` matters for blending.
- Selective bloom: give emissive materials `emissiveIntensity > 1` and `toneMapped={false}`, then raise `luminanceThreshold`.
- In Remotion (`@remotion/three`), effects with internal time (Noise, Glitch) can flicker between renders. Drive their props from the frame, or avoid them.

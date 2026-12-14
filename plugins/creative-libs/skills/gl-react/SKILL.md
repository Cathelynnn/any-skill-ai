---
name: gl-react
description: Write GLSL fragment shaders as React components and compose them into effect pipelines with gl-react (web via gl-react-dom, React Native via gl-react-native/expo). Use for image filters, transitions, generative 2D shader art, or GPU effects in a React app.
---

# gl-react

Upstream: https://github.com/gre/gl-react · License: MIT

```bash
npm i gl-react gl-react-dom      # web
npm i gl-react gl-react-expo     # Expo / React Native
```

```jsx
import { Shaders, Node, GLSL } from 'gl-react';
import { Surface } from 'gl-react-dom';

const shaders = Shaders.create({
  wave: {
    frag: GLSL`
      precision highp float;
      varying vec2 uv;
      uniform sampler2D t;
      uniform float time;
      void main() {
        vec2 p = uv + vec2(sin(uv.y * 20. + time) * 0.01, 0.);
        gl_FragColor = texture2D(t, p);
      }`,
  },
});

const Wave = ({ children: t, time }) => <Node shader={shaders.wave} uniforms={{ t, time }} />;

<Surface width={800} height={450}>
  <Wave time={seconds}>{'https://example.com/photo.jpg'}</Wave>
</Surface>
```

## Concepts
- `uv` (0..1) is the built-in varying. Uniforms come from the `uniforms` prop.
- Texture uniforms accept image URLs, other `<Node>`s (compose effects), video/canvas elements, or `<Bus>` for sharing.
- `<LinearCopy>`/`<NearestCopy>` copy a texture at a resolution.
- `gl-transitions` (same author) works with gl-react for slide transitions.

In Remotion, pass `time = frame / fps` so every frame renders the same way.

---
name: tonejs
description: Make interactive music and sound in the browser with Tone.js — synths, samplers, effects, the Transport clock, sequences/patterns and offline rendering to an audio buffer. Use for web music apps, generative soundtracks, UI sound, beat sequencers, or generating audio files for videos.
---

# Tone.js

Upstream: https://github.com/Tonejs/Tone.js · Docs: https://tonejs.github.io/docs · License: MIT

```bash
npm i tone
```

```js
import * as Tone from 'tone';

button.onclick = async () => {
  await Tone.start();                 // browsers require a user gesture before audio
  const synth = new Tone.PolySynth(Tone.Synth).toDestination();
  synth.triggerAttackRelease(['C4', 'E4', 'G4'], '8n');
};

// Effects chain
const reverb = new Tone.Reverb(3).toDestination();
const lead = new Tone.MonoSynth().connect(reverb);

// Sequencing on the Transport
Tone.getTransport().bpm.value = 110;
const seq = new Tone.Sequence((time, note) => lead.triggerAttackRelease(note, '16n', time),
  ['C4', 'Eb4', 'G4', null], '8n').start(0);
new Tone.Loop((time) => kick.triggerAttackRelease('C1', '8n', time), '4n').start(0);
Tone.getTransport().start();
```
Instruments: `Synth, AMSynth, FMSynth, MonoSynth, MembraneSynth (kick), MetalSynth, NoiseSynth, PluckSynth, Sampler, Player`.
Effects: `Reverb, FeedbackDelay, Chorus, Distortion, Filter, AutoFilter, Compressor, Limiter, BitCrusher`.

## Render to a file (offline)
```js
const buffer = await Tone.Offline(({ transport }) => {
  const s = new Tone.Synth().toDestination();
  transport.schedule((t) => s.triggerAttackRelease('C4', '4n', t), 0);
  transport.start();
}, 4);                                   // seconds
// buffer.get() → AudioBuffer; encode to WAV and use as <Audio> in Remotion
```

## Tips
- Always pass the `time` argument from callbacks into `trigger*` calls for sample-accurate timing.
- Change visuals in sync with `Tone.getDraw().schedule(() => {...}, time)`.
- Clean up with `.dispose()`.

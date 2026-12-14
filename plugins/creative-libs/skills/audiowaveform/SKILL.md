---
name: audiowaveform
description: Generate waveform data (JSON/binary .dat) or waveform PNG images from audio files with BBC's audiowaveform CLI, for audio editors, podcast players, peaks.js, or waveform visuals in videos. Use when you need precomputed peaks instead of decoding audio in the browser.
---

# audiowaveform (BBC)

Upstream: https://github.com/bbc/audiowaveform · License: GPL-3.0 (the tool; generated data is yours)

## Install
- Ubuntu: `sudo add-apt-repository ppa:chris-needham/ppa && sudo apt-get update && sudo apt-get install audiowaveform`
- macOS: `brew install audiowaveform`
- Docker: `docker run --rm -v "$PWD:/tmp/work" realies/audiowaveform -i in.mp3 -o out.json`
- Or build from source with CMake (needs libsndfile, libgd, libmad, libid3tag, boost).

## Commands
```bash
# Peaks data for the web (peaks.js / wavesurfer / custom canvas)
audiowaveform -i podcast.mp3 -o podcast.json --pixels-per-second 20 --bits 8
audiowaveform -i podcast.mp3 -o podcast.dat  -z 256 -b 8          # binary, 256 samples/pixel

# PNG image
audiowaveform -i song.wav -o wave.png -w 1920 -h 200 \
  --background-color 00000000 --waveform-color 3b82f6ff --no-axis-labels \
  --start 0 --end 30

# Per-channel output
audiowaveform -i stereo.wav -o out.json --split-channels
```
Inputs: WAV, MP3, FLAC, Ogg Vorbis, Opus (others: convert with ffmpeg first).

## JSON format
`{ version, channels, sample_rate, samples_per_pixel, bits, length, data: [min0, max0, min1, max1, ...] }` — pairs of min/max per pixel.

## Tips
- For Remotion, `@remotion/media-utils` (`visualizeAudio`, `getWaveformPortion`) can also do this at render time. Use audiowaveform for long files or server-side precomputing.
- `-z` (zoom, samples per pixel) and `--pixels-per-second` are alternatives; choose one.

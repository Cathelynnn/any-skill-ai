---
name: ffmpeg
description: Convert, cut, compress, combine and process audio/video with the FFmpeg CLI — encode MP4/WebM/GIF, image sequences to video, add audio, overlays, subtitles, scaling, speed, normalization, thumbnails, and inspect files with ffprobe. Use for any media processing on the command line or server.
---

# FFmpeg

Upstream: https://github.com/FFmpeg/FFmpeg (mirror of git.ffmpeg.org) · Docs: https://ffmpeg.org/ffmpeg.html · License: LGPL 2.1+ (GPL with some encoders like x264)

Install: `apt install ffmpeg` · `brew install ffmpeg` · static builds at https://johnvansickle.com/ffmpeg/ (Linux) or https://ffmpeg.org/download.html

## Recipes
```bash
ffprobe -v error -show_format -show_streams in.mp4                  # inspect
ffmpeg -i in.mov -c:v libx264 -crf 20 -preset slow -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart out.mp4   # web-safe MP4
ffmpeg -ss 00:00:05 -i in.mp4 -t 10 -c copy clip.mp4                # fast cut (keyframe-accurate)
ffmpeg -i in.mp4 -ss 5 -t 10 -c:v libx264 -crf 18 clip.mp4          # frame-accurate cut (re-encode)
ffmpeg -framerate 30 -i frame_%04d.png -c:v libx264 -pix_fmt yuv420p out.mp4   # image sequence → video
ffmpeg -i video.mp4 -i music.mp3 -map 0:v -map 1:a -c:v copy -shortest out.mp4  # add/replace audio
ffmpeg -i in.mp4 -vf "scale=1280:-2" out.mp4                        # resize (even height)
ffmpeg -i in.mp4 -vf "fps=15,scale=480:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" out.gif  # good GIF
ffmpeg -i in.mp4 -i logo.png -filter_complex "overlay=W-w-24:24" out.mp4       # watermark
ffmpeg -i in.mp4 -vf subtitles=subs.srt out.mp4                     # burn subtitles
ffmpeg -i in.mp4 -filter:v "setpts=0.5*PTS" -filter:a "atempo=2.0" fast.mp4    # 2x speed
ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1:LRA=11 -c:v copy norm.mp4  # loudness normalize
ffmpeg -i in.mp4 -vn -c:a libmp3lame -q:a 2 audio.mp3               # extract audio
ffmpeg -ss 3 -i in.mp4 -frames:v 1 thumb.jpg                        # thumbnail
ffmpeg -f concat -safe 0 -i list.txt -c copy joined.mp4             # join (list.txt: file 'a.mp4')
ffmpeg -i in.mp4 -c:v libvpx-vp9 -crf 32 -b:v 0 -c:a libopus out.webm
ffmpeg -i in.mov -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le alpha.mov  # keep transparency
```

## Rules of thumb
- `-crf`: lower = better quality (x264 18–23 is typical).
- Always add `-pix_fmt yuv420p` for MP4s that must play everywhere.
- Put `-ss` before `-i` for fast seeking, after `-i` for exact frames.
- `-y` overwrites without asking (needed in scripts).
- Use `-filter_complex` with labeled pads for multi-input graphs.

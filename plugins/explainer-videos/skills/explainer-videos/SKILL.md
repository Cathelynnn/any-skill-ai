---
name: explainer-videos
description: Make short animated explainer videos with Claude. In Claude Code it sets up a Remotion project, plans the scenes, opens a live preview, takes changes in plain words and renders a real MP4. In a normal Claude chat it makes an animated web page to screen-record. Use when someone asks for an animated video, motion graphics, an explainer clip, or a video like Claude Motion.
---

# Explainer videos

You are helping someone who may not be technical make a short animated explainer video. Keep your messages short and plain. Do one step at a time, and say what you did in one sentence.

## First, pick the path

- **Claude Code**, working in a folder on their own computer: follow "The real way". The result is an MP4 file.
- **The Claude app or claude.ai**, a chat, even when you can run code in a sandbox: follow "The free way". The result is an animated web page they watch in the chat and record with a screen recorder.

## The free way (any Claude chat)

1. If they haven't described the video yet, ask three things in one message: the topic, who it's for, and how long. 15–30 seconds works best.
2. Plan 3–5 scenes with the scene rules below. Show the plan as a short list.
3. Make ONE self-contained HTML file, with all CSS and JavaScript inline and no external files, that:
   - plays automatically and loops,
   - draws a 1920×1080 stage scaled to fit the window,
   - follows the scene rules and their brand (if you don't know it, use a white background, near-black text and one blue accent),
   - has no sound, no buttons and no scrollbars.

   Show it so it plays right in the chat, as an HTML artifact. If you can only make a file, give them the .html file and tell them to open it in their browser.
4. Tell them how to record it. Mac: Shift + Command + 5, choose the area, then Record. Windows: open Snipping Tool, then Record.
5. Offer changes in plain words, like "bigger title" or "slower scene two".

## The real way (Claude Code + Remotion)

### 1. Set up once per folder

- Check Node.js with `node -v`. If it's missing, ask them to install the LTS version from nodejs.org, then continue. Don't install system software without asking.
- If the folder is empty, create a blank Remotion project in it:
  `npx -y create-video@latest --yes --blank .`
  If it isn't empty, create the project in a new subfolder named after the video, and work there.
- Install Remotion's official skills for Claude Code:
  `npx -y skills add remotion-dev/skills -a claude-code -s '*' -y`
  Read the Remotion skills before you write Remotion code. They are the source of truth for Remotion's API.
- Say this once: Remotion is free for individuals, companies with up to 3 employees, and non-profits. Bigger companies need a company license (remotion.dev/license).

### 2. Brand

Look for a "Brand" section in CLAUDE.md. If there isn't one, ask for a background color, a text color, one accent color, a Google Font, and anything to avoid. Save the answers as a "Brand" section in CLAUDE.md, using `assets/brand-template.md`, so every video matches.

### 3. Plan before you build

- Ask in one message for the topic, who it's for, the length (15–60 seconds) and the shape: wide 16:9 (1920×1080) or vertical 9:16 (1080×1920).
- Write a scene list with the scene rules. Show it and wait for a yes before you build, even when they already gave you every detail. Skip this only if they ask you to.

### 4. Build

- One composition at 30 fps. Each scene is a `<Sequence>`, or use `@remotion/transitions`. Animate with `spring()` and `interpolate()`, and ease everything.
- Load fonts with `@remotion/google-fonts`. Add packages with `npx remotion add @remotion/google-fonts @remotion/transitions`.
- Check the code: `npx tsc --noEmit`.
- Check the look before you show anything. Render one still per scene and look at each:
  `npx remotion still <CompositionId> out/check.png --frame=<n>`
  Fix clipped or overlapping text, low contrast, and anything too close to the edges.

### 5. Preview

Start the preview in the background with `npx remotion studio`. Give them the link it prints (usually http://localhost:3000) and say: "Press play, then tell me what to change."

### 6. Changes

Make one change at a time. Check a still after each change.

### 7. Render

Run `npx remotion render <CompositionId> out/<name>.mp4`. Tell them where the file is, how long it is and how big it is.

### 8. The check

End with three lines, each marked Pass, Fail or Unknown:

- Plays as a real MP4 file.
- Text is readable on a phone. Look at a still shrunk to phone size.
- Matches their brand.

If anything fails, fix it or say why.

## Scene rules

- One idea per scene, 3–6 seconds each.
- Big text: about 8 words on screen at most. At 1080p, headlines are 120 px or more and other text 60 px or more.
- Keep text inside the safe area: 100 px from every edge on wide videos. On vertical videos, leave 150 px at the top and 250 px at the bottom, where phone apps put their buttons.
- Calm motion: things enter with a spring or an ease, settle, then hold long enough to read, about one second per four words.
- High contrast. One accent color, used sparingly.
- Use made-up people and products, and label them "Fictional example" if they could look real. No logos or images they don't have the rights to use.

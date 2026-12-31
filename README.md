# Gemini-Video — The Midnight Cover-Up

A 28-second vertical (`720×1280`, `24 fps`) Pixar-style 3D CG animated short built with [HyperFrames](https://github.com/heygen-com/hyperframes).

## Contents
- `index.html` — 28-second HyperFrames composition (camera moves, whip-pans, lamp flicker, tear animation, door-crack golden bloom, fairy-light bokeh, candle flicker, diamond sparkles, and audio mix)
- `assets/frames/` — 10 stylized 3D CG keyframe images (`756×1344`)
- `assets/audio/` — Synchronized 28s score bed (`score_bed.mp3`), Openverse CC0/CC BY SFX (`sfx_001`–`sfx_012`), and attribution in [`assets/audio/CREDITS.md`](assets/audio/CREDITS.md)
- `out/midnight-coverup-share.mp4` — Pre-rendered compressed preview (`5.3 MB`, H.264 CRF 21 + AAC)

## Run locally (Windows PowerShell)
```powershell
npx hyperframes preview                                  # Live browser editor
npx hyperframes render --quality draft -o out\draft.mp4  # Fast test render
npx hyperframes render --quality delivery -o out\final.mp4
```

## Notes
- `assets/frames/` covers `0:00–0:24` with dedicated shots; the button beat (`0:24–0:28`) re-frames and warm-grades `shot_04`, `shot_06a`, and `shot_01c`. Replace `assets/frames/` with dedicated hug/frosting-lick frames or short AI-generated MP4 clips anytime and re-render.
- Audio credit: `sfx_005.mp3` — *"cinematic boom 130730_06.wav"* by `klankbeeld` (CC BY 4.0, [Freesound #195790](https://freesound.org/people/klankbeeld/sounds/195790)).

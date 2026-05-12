# LOCKED PIPELINE

## Stage 1 — Keyframe (Nano Banana Pro)
- Model: nano_banana_2
- Resolution: 4K
- Aspect ratio: 16:9
- enhance_prompt: OFF
- Adapt Kling prompt from SCRIPT.md for still image
  (remove camera motion words, keep composition)
- Save to keyframes/scene-X-keyframe.png
- Nour approves before Stage 2

## Stage 2 — Video (Kling 3 Pro)
- Mode: Pro (highest quality)
- Duration: per scene spec
- Aspect: 16:9
- AUDIO: SILENT — no VO, no music in Kling
- Input: approved keyframe as start frame
- Full Kling prompt from SCRIPT.md
- Save to videos/scene-X-final.mp4
- Nour approves before next scene

## Stage 3 — Post (Nour in CapCut)
- Assemble clips, layer VO, layer music, add text overlays,
  color grade, export 16:9

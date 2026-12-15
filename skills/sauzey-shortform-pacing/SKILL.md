---
name: sauzey-shortform-pacing
description: Use when pacing, structuring, or polishing a YouTube Short, TikTok, reel, tutorial, or software demo edit in Sauzey Basic Edition using tight cuts, Overlay 1 B-roll, starter SFX timing, and clean audio loudness.
---

# Sauzey Short-Form & Explainer Pacing Playbook

Apply this repeatable editing structure when assembling videos in **Sauzey Basic Edition** (`sauzey-basic-editor`). Everything here uses features unlocked for free in Sauzey Basic.

## 1. The 2-to-3-Second Visual Reset Rule

Never leave a static frame or unbroken talking-head shot untouched for more than 2–3 seconds. Rotate between:
1. **Talking head / primary shot** trimmed cleanly at breath boundaries (no dead air before sentence starts).
2. **Overlay 1 (`lane: 0`) B-roll or UI screenshot:** Place product demos, diagrams, or cutaway proof over the voiceover (`size: 0.75–1.0` full cutaway or `0.35–0.45` picture-in-picture corner box with short `fadeIn`/`fadeOut` of 4–6 frames).
3. **Still-photo motion:** Give static screenshots subtle `Slow Zoom` or `Smooth Slide` keyframes so slides breathe instead of freezing.
4. **Short title callouts:** Use concise 2–5 word headlines (`animIn.kind: "pop"` or `"slideUp"`, `6–10` frames) right when a new point lands — avoid cluttering the screen with paragraphs.

## 2. Four-Lane Audio Mix (Clean & Punchy)

Keep audio separated cleanly across Sauzey's four lanes so nothing fights the voice:
- **`voice` (or `location`):** Primary speech, trimmed tight so sentence gaps stay <= 0.25s.
- **`music`:** Background bed at low base gain (`0.25–0.40`) with `duckMusic: true` (`duckLevel: 0.30`) so vocals stay intelligible automatically.
- **`sfx`:** Layer subtle CC0 sounds from `sounds/starter/` 2–3 frames *before* or right on visual beats:
  - `whooshes/` for B-roll / Overlay 1 transitions and slide-ins
  - `chimes/` or `reactions/` sparingly on key reveals or callout numbers
  - `impacts/` (`boom-soft.wav`, subtle hits) at section shifts — keep `gain` restrained (`0.35–0.65`)
- **Loudness target:** Enable `youtubeLoudness: true` (`-14 LUFS`) before final export so volume matches YouTube/social feeds cleanly.

## 3. Clean Captioning & Safe Framing

- Keep captions punchy (3–6 words per cue, 1–2 lines max) and time them strictly to spoken phrasing.
- For **Vertical `9:16` (`1080x1920`)**, keep Titles and Captions inside the center `y: 0.22–0.78` safe zone so platform UI overlays (like/comment/description bars) do not obscure text.
- Export `.srt` subtitles alongside the final `1080p` MP4 whenever optional transcripts help accessibility.

## 4. Pre-Export QA Checklist

Before running final `1080p` export in **Sauzey Basic**:
- Verify zero unintended black gaps between main `clips[]`.
- Verify every **Overlay 1** B-roll cut sits on `lane: 0` cleanly framed (`variant` matches `landscape` or `vertical`).
- Verify `music` has `duckMusic: true` if speech is present and `sfx` gain never drowns dialogue.
- Verify `exportSize` is `1080` (or `720`) with zero watermarks.

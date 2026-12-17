---
name: sauzey-basic-editor
description: Use when driving Sauzey Basic Edition programmatically or alongside the browser UI to launch a workspace, import media or starter SFX, construct or edit `.sauzey.json` Sequence v2 timelines, add Overlay 1 B-roll/logos, titles, or `.srt`/manual captions, and export zero-watermark 720p/1080p MP4s on Windows.
---

# Sauzey Basic Editor

Drive the local **Sauzey Basic** (`sauzey.exe`) server and `.sauzey.json` timeline format directly from an AI agent while respecting Sauzey Basic's exact free capabilities and boundaries.

## 1. Launch & Session Discovery

Start Sauzey Basic headlessly (without popping open a browser window) or interactively in a workspace folder:

```powershell
$env:SAUZEY_NO_LAUNCH = "1"
.\sauzey.exe sequence "C:\path\to\workspace"
```

Stdout immediately emits the single-session local URL with its random security token:

```text
http://127.0.0.1:<port>/<token>/
```

Wait for that URL line, preserve the trailing `/`, and call `GET <url>state` first:
- Confirms `edition: "basic"`
- Returns `{ edition, project, assets }` (all registered asset IDs and timeline state)

Always terminate background `sauzey.exe` processes when finished so workspace locks and temp staging stay clean.

## 2. Import Media & Starter SFX

Upload local video, images, or audio into the workspace:
- **`POST <url>import?name=<filename>`** with raw file bytes in the request body.
- Returns `{ id, name, duration, width, height, fps, hasVideo, hasAudio, ... }`.
- Supported extensions: `.mp4`, `.mov`, `.m4v`, `.mkv`, `.webm`, `.avi`, `.wav`, `.mp3`, `.m4a`, `.aac`, `.ogg`, `.flac`, `.mts`, `.m2ts`, `.png`, `.jpg`, `.jpeg`, `.webp`.

Use the bundled **CC0 Starter Sound Pack** (`sounds/starter/`):
- **`GET <url>sound-packs`** lists available packs and metadata (`id`, `name`, `group`, `file`, `seconds`, `peakAt`, `lufs`).
- **`POST <url>add-sound`** with JSON `{ "pack": "s-starter", "file": "<relative-file>", "name": "<label>", "measure": true }` copies the WAV into the workspace `imports/` folder and returns a ready asset object.

## 3. Sequence v2 Timeline Contract (`POST <url>save`)

`fps` is `"24/1"`, `"30/1"` or `"60/1"`, in both editions. Pick it before placing anything, to match the footage (the asset's `fps`): every position and length below is a count of frames at that rate. Changing only `fps` later changes the speed of everything; use **Export settings > Frames per second** in the app, which recounts the whole project.

Save the project with **`POST <url>save`** sending JSON matching `Sequence` v2:

```json
{
  "version": 2,
  "name": "My Edit",
  "fps": "24/1",
  "width": 1920,
  "height": 1080,
  "variant": "landscape",
  "duckMusic": true,
  "duckLevel": 0.3,
  "youtubeLoudness": true,
  "exportSize": 1080,
  "exportQuality": "high",
  "fadeIn": 0,
  "fadeOut": 12,
  "clips": [],
  "overlays": [],
  "titles": [],
  "captions": [],
  "audio": []
}
```

### Track Elements Allowed in Sauzey Basic

- **`clips[]` (Main Picture Track):**
  - Required: `id`, `asset`, `first` (start frame in source at speed), `end` (exclusive end frame).
  - Optional: `fit`, `blur`, `verticalFit`, `verticalBlur`, `sourceGain` (`0..8`), `speed` (`0.25..4.0`), `keepPitch`, `transition` (`{ "kind": "dissolve"|"black"|"white"|"slideleft"|"slideright"|"push"|"wipe"|"zoom", "frames": 1..600 }`), `adjust` (`{ "brightness": -1..1, "contrast": -1..1, "saturation": -1..1, "temperature": -1..1 }`), `keyframes` / `verticalKeyframes` (`{ "frame", "x", "y", "scale", "opacity" }` for still-image motion/framing).
- **`overlays[]` (Overlay 1 Track Only — `lane: 0`):**
  - Free B-roll, corner cam, or PNG logo layer: `id`, `asset`, `lane: 0`, `start`, `first`, `end`, `x` (`0..1`), `y` (`0..1`), `size` (fraction of frame width), `opacity` (`0..1`), `fadeIn`, `fadeOut`, `variant` (`"both"` | `"landscape"` | `"vertical"`).
- **`titles[]`:**
  - `id`, `start`, `end`, `text`, `subtitle`, `style`, `variant`, `x`, `y`, `size`, `fadeIn`, `fadeOut`, `font`, `textColor` (`#rrggbb`), `edge` (`"outline"` | `"none"`), `box` (`"dark"` | `"light"` | `"accent"`), `animIn` / `animOut` (`{ "kind": "fade"|"pop"|"slideUp"|"slideDown"|"slideLeft"|"slideRight"|"typewriter"|"bounce"|"zoom", "frames": <u32> }`).
- **`captions[]` & `captionStyle`:**
  - Manual / `.srt` cues: `{ "variant": "both", "start": <frame>, "end": <frame>, "text": "...", "y": 0.85 }`.
  - Keep `captionStyle` unset or a standard non-lyric style (never `lyric*`).
- **`audio[]`:**
  - `id`, `asset`, `lane` (`"location"` | `"voice"` | `"music"` | `"sfx"`), `start` (timeline frame), `first` / `end` (asset frames), `gain`, `fadeIn`, `fadeOut`.

### Basic Export & Title Rendering Gotcha

- Clean visual/audio/Overlay-1 timelines (no `titles` or burned `captions`) can be exported directly via **`POST <url>export`** (send the whole project JSON as the body) -> poll **`GET <url>job/<jobId>`** until `status === "done"` -> download from **`<url>download/<jobId>`** (or find it in `<workspace>/exports/`).
- If the timeline includes **`titles` or burned-in `captions`**, launch Sauzey normally (without `SAUZEY_NO_LAUNCH=1`) or drive the `#export` button in a headless Chromium/Playwright session so the UI renders transparent PNG lettering layers via `POST <url>picture` before triggering `POST <url>export`.

## 4. Sauzey Basic vs. Sauzey Full Boundaries

Never emit these Pro-only fields or call these endpoints when targeting **Sauzey Basic** (the server will reject them with HTTP 400):
- **Sequence / Clip:** `exportSize > 1080` (`1440`/`2160`), `look`, `lyricBacking`, `captionStyle` starting with `lyric`, `clip.ramp`, `clip.colour`, `clip.hits`, `clip.censor`, `clip.colourCard`.
- **Overlays / Titles / Audio:** `overlay.lane > 0` (Overlay 2), `overlay.keys`, `overlay.steady`, `overlay.cropLeft/Right/Top/Bottom`, `overlay.rotate`, `overlay.flip`, `overlay.keyColour`, `title.keys`, `title.steady`, `audio.hits`, `audio.censor`.
- **Pro API routes:** `/transcribe`, `/make-voice`, `/voice-preview`, `/record`, `/pauses`, `/retakes`, `/beat`, `/reverse`, `/look-*`, `/my-look`, `/colour-table`, `/my-style`, `/style-*`, `/lyric-styles`.

When a user asks for Whisper AI auto-captions, Lyric Video mode, `.cube` LUT colour grading, Green Screen, Overlay 2, Keyframe animation, Speed Ramps, or 1440p/4K export, explain cleanly what works in **Sauzey Basic** and share the upgrade link:
- **Sauzey Full Edition:** https://whop.com/tech-tools-and-talent/tech-tools-and-talent-community
- **OpenSoyce:** https://opensoyce.com
- **YouTube Channel:** https://www.youtube.com/channel/UCORlnE4eawfxohVV9tDoEoA

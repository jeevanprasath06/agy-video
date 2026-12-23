# Review — Upgraded 16:9 Master: Hungary 1514 (György Dózsa)

## Upgrades Over Original Reference Video
1. **Factual Bug Fixed (`08.35s–10.72s`)**: Covered the burned-in `"HUNGARY 1540"` typo cleanly with a bold opaque graphic-novel card (`HUNGARY 1514`) that zooms with the `10.25s` camera push into the scream.
2. **Resolution & Edge Polish**: Upscaled `848×478` source cleanly to `1280×720` (`lanczos` + subtle `unsharp` filter) inside a modular 6-Act HyperFrames composition (`act-1-hook` .. `act-6-epilogue`).
3. **Historical Context Plaques**: Added `GYÖRGY DÓZSA · BORDER CAPTAIN` (`13.15s`), `BY ROYAL ORDER · CRUSADE CANCELLED` (`54.0s`), `"THE PEASANT KING"` (`99.8s`), and `12 YEARS LATER · 1526 · KING JÁNOS SZAPOLYAI` (`193.9s`).
4. **Full Accessibility Subtitles**: Added 44 Whisper-synced subtitle lines (`compositions/captions.html`, `data-track-kind="captions"`) with text-sized dark scrims (`#FFF7E6` ivory for narration, `#FACC15` italic gold for character dialogue).
5. **Audio Loudness Mastering**: Normalized audio track with FFmpeg `loudnorm` (`I=-15 LUFS`, `TP=-1.0 dBTP`, `LRA=9`) vs original `-17.7 LUFS`.

## Measurements & Visual Inspection
- **`hyperframes check --json`**: `ok: true` with `0` lint errors/warnings, `0` runtime errors, `0` layout errors/warnings, `8/8` contrast checks passed, `598/598` craft samples clean.
- **Visual Frames Inspected**: `8.5s`, `9.5s`, `10.5s`, `56.0s`, `101.5s`, `178.6s`, `196.0s`, `199.67s`.
- **Audio Status (Measured, Not Heard)**: Verified on [dozsa-1514-upgraded.mp4](../export/dozsa-1514-upgraded.mp4) via `ffprobe` and `hyperframes audio`: `199.921s` duration (`1280×720`, `45000/1877 fps`, `162.4 MB`), integrated loudness `-15.2 LUFS` (short-term max `-11.8 LUFS`), true peak `-1.1 dBTP`, `0` clipping events. Contains the full normalized multi-voice drama, score, and battle SFX track.

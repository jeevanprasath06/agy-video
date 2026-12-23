# Review — Demo Reel: Victor Lustig Sold the Eiffel Tower Twice

## Creative Calls & Alternative Storylines Considered
- **Selected Storyline**: Victor Lustig selling the Eiffel Tower twice (Paris, 1925) — chosen because its satirical historical arc matches the fast comedic pacing of `style reference/WhatsApp Video 2026-12-22 at 4.46.12 PM.mp4` combined with the warm Franco-Belgian *ligne claire* artwork of `4.48.18 PM.mp4`.
- **Storylines Not Built**:
  1. *Pope Clement VIII Baptizes Coffee (1600)* — witty ecclesiastical twist, skipped for fewer distinct visual locations.
  2. *The Great Emu War (1932)* — humorous military satire, skipped in favor of Paris 1925 architectural & character storytelling.

## Measurements & Visual Inspection
- **`hyperframes check --json`**: `ok: true` with `0` lint errors, `0` runtime errors, `0` layout errors/warnings, `14/14` contrast checks passed, `172/172` craft samples clean.
- **Visual Sheets Inspected**: `review-beats.jpg`, `review-phone.jpg`, `review-seam-01.jpg`..`review-seam-05.jpg`, and updated frame snapshots at `2.1s`, `15.5s`, `19.4s`, `20.5s`, `21.25s`.
  - Fixed P0 caption stroke contrast (switched from thin `-webkit-text-stroke` to crisp 8-way dark ink outline + shadow) for legibility at 360 px phone width.
  - Fixed P0 `"SOLD × 2"` stamp placement in Scene 5 so it clears the bowler hat and face while staying in the 9:16 universal safe zone.
  - Expanded Scene 4B panel framing (`984×980`) to eliminate dead lower space.
- **Weakest Shot & Future Upgrade**: Scene 4B uses a cropped comic-panel framing (`619×457` source); with more time, regenerating Scene 4B as a full native 9:16 canvas and adding a quirky acoustic/pizzicato music bed (currently unadded because no HeyGen sign-in or MusicGen model is active) would elevate it further.
- **Audio Status (Measured, Not Heard)**: Verified on [demo-reel.mp4](../export/demo-reel.mp4) via `ffprobe` and `hyperframes audio`: `21.50 s` duration, integrated loudness `-14.9 LUFS`, true peak `-1.0 dBTP`, `0` clipping events. Contains `edge-tts` narration + 7 timed SFX hits across transitions and punchline beats; no background music track was added because no HeyGen sign-in or local MusicGen model is active.

# Reels Studio — Style Sheet (Analyzed from `style reference/`)

Derived from the 3 reference animations in `style reference/`:
1. **`WhatsApp Video 2026-12-22 at 4.46.12 PM.mp4`** (`478x850`, 9:16, 30 fps, 25.6s) — Satirical/comedic historical micro-story (2–3s shots, punchline ending).
2. **`WhatsApp Video 2026-12-22 at 4.47.16 PM.mp4`** (`848x478`, 16:9, ~24 fps, 199.9s) — Dramatic historical epic (high-contrast firelight vs. slate shadows, dialogue + battle SFX, symmetrical cold-open/epilogue structure).
3. **`WhatsApp Video 2026-12-22 at 4.48.18 PM.mp4`** (`720x1280`, 9:16, ~24 fps, 76.0s) — Warm emotional historical story (golden-hour *ligne claire* illustration, match-cut time jump).

---

## 1. Visual & Illustration Direction
- **Art Style**: Clean ink-outlined 2D illustration (*ligne claire* / European graphic-novel aesthetic). Consistent dark ink linework (`1.5px–3px` equivalent) with cel-shaded lighting and soft painterly backgrounds.
- **Color Palette**:
  - **Warm / Golden Hour (Default & Emotional)**: Warm parchment (`#F4E3C1`), golden amber (`#E8A849`), terracotta (`#C46B48`), slate blue shadows (`#2C3A47`), deep ink (`#1A1817`).
  - **Dramatic / Conflict**: Ember orange (`#FF6B1A`), crimson (`#9E2A2B`), charcoal smoke (`#1E1E24`), cool steel (`#5C6B73`).
- **Lighting**: Strong directional key light (sunbeams, candlelight, fireglow, desk lamp) with subtle atmospheric particles (dust motes, steam, embers, smoke).

## 2. Format & Safe Zones
- **Default Reel Canvas**: `1080x1920` (9:16), `30 fps`.
- **16:9 Dramatic Epic Canvas**: `1920x1080` (16:9), `24 fps` (`23.974` / `24000/1001` when matching film cadence).
- **Safe Margins**:
  - `9:16`: Keep key subjects and text inside `120–888px` horizontal (narrowing to `780px` below `y=840px`) and `288–1248px` vertical.
  - `16:9`: Keep primary text and subtitles inside `160–1760px` horizontal and `80–120px` from bottom (`y ≤ 980px`).

## 3. Captions & Typography
- **9:16 Reels**: Centered horizontally in lower-third (`y ~1118px`, above `1248px` floor), **2–5 words** per chunk, `Montserrat 800–900` in warm yellow (`#FACC15`) with crisp 8-way `#141210` dark ink outline and drop shadow—no box backgrounds.
- **16:9 Dramatic Narrative**: Bottom-centered cinematic subtitles (`80–110px` from bottom), warm parchment/ivory (`#FFF7E6`) or golden yellow (`#FACC15`) with dark ink outline + subtle dark gradient scrim if over bright highlights, `3–8 words` synced to Whisper timestamps.
- **Title Stamps / Historical Cards**: Bold geometric sans-serif (`Montserrat` / `Archivo Black`, uppercase, ink border or clean drop shadow). Always verify factual dates/names match spoken narration (e.g. `1514`, never mismatching VO).

## 4. Pacing, Camera & Transitions
- **Hook (0–3s)**: Start *in media res* at either an absurd premise or the climatic moment (e.g., torture crown cold-open → eye match-cut flashback), never slow title cards or "Hey guys" intros.
- **Shot Duration**:
  - Fast/comedic reels (`9:16`): **1.5s–3.0s** per shot.
  - Emotional/narrative stories: **2.5s–4.5s** per shot (`4.76s` ASL for 16:9 multi-act epics).
- **Camera Motion (never static)**: Every shot has continuous motion—slow Ken Burns push-in, lateral pan across crowds/landscapes, ground-level shake (`pebbles`), or symphonic slow dolly-out on epilogues.
- **Transitions**:
  - **Hard Cuts** timed to narration beats, character dialogue reactions, or audio onsets (`≥0.4` flux).
  - **Motivated Transitions**:
    - **Match-cut time jumps** (crying eye pullback, drawer sunlight sweep, fiery crown → real jeweled crown callback).
    - **Whip-pans & radial zoom-blurs** (`0.13–0.30s` with `blur(8-10px)`) to bridge locations or comedic interruptions.
    - **Elemental wipes** (foreground fire tongues, smoke, dust clouds) to cover scene shifts or mask off-screen action.

## 5. Audio, Voice & Sound Design
- **Voiceover**:
  - Comedic/punchy: Crisp, energetic narrator (`+5%` to `+10%` pace).
  - Dramatic/epic: Measured baritone narrator (`~130 WPM`) punctuated every `20–30s` by distinct character dialogue voices.
- **Music Bed**: Match act mood (ominous strings → heroic brass → mischievous pizzicato → driving war drums → tragic cello → liturgical organ) and duck under speech (`-18 dB` to `-22 dB`).
- **Loudness Target**: `-16 to -14 LUFS` integrated, true peak `≤ -1.0 dBTP`, `0` clipping.

## 6. 16:9 Dramatic Historical Epic Profile (From `4.47.16 PM.mp4`)
- **6-Act Narrative Architecture**:
  1. **Cold Open Hook (`0–5%`)**: Show the climax/consequence visually first (`warmth > 40`) → title card → eye/object match-cut rewind.
  2. **Origin & Rise (`5–18%`)**: Bright daylight (`luma ~120, warmth ~24`), duel/proof + wide sweeping panorama of followers.
  3. **Court Betrayal (`18–42%`)**: High-contrast interiors (`contrast > 55`), shot-reverse-shot + comedic villain dialogue breaks.
  4. **Uprising & Climax Clash (`42–74%`)**: Torchlight dusk (`pull-back`) → burning silhouette → earthquake tell (`bouncing pebbles`) → rapid multi-angle battle cuts.
  5. **Punishment / Payoff (`74–94%`)**: Elemental fire wipe returning to Cold Open palette (`warmth > 40`) using foreground fire/smoke to imply gore cleanly.
  6. **Symmetrical Epilogue (`94–100%`)**: Muted desaturated stone/cathedral (`sat ~0.33`), physical visual mirror of the opening shot (`crown` callback) + slow symphonic dolly-out.

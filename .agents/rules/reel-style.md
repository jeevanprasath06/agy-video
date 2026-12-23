# Reel Production Style Rule

When creating, scripting, animating, or rendering videos in this project (`agy-video/`), always follow [STYLE_SHEET.md](../../STYLE_SHEET.md) derived from the 3 reference animations in `style reference/` and the deep breakdown in [VIDEO_ANALYSIS.md](../../VIDEO_ANALYSIS.md) + [SCREENPLAY_SHOTLIST.json](../../SCREENPLAY_SHOTLIST.json):

1. **Visual Aesthetic**: Use clean ink-outlined 2D illustration (*ligne claire* / graphic-novel aesthetic) with dark ink outlines (`#141210`) and per-act lighting/warmth arcs (fire/amber `#E8A849`/`#FF6B1A` for danger/climax, bright daylight for triumph, high-contrast `#141210`/crimson/cobalt for court conflict, muted stone for epilogues). Never use generic neon SaaS gradients or floating glass cards unless requested.
2. **Hook & Pacing**: Open immediately *in media res* (0–3s hook—absurd premise or climatic moment, never black or slow logo intros). Keep `9:16` shots `1.5s–3.5s` and `16:9` epic beats `2.5s–5.0s` (`~4.7s` ASL). Every shot must have continuous camera motion (push-in, lateral pan, shake, or dolly-out).
3. **Transitions & Visual Storytelling**: Default to crisp hard cuts on narration/onset beats; break every `20–30s` of narration with character reactions or dialogue. Use motivated match-cuts (eye rewind, object/crown callback), whip-pans (`0.15–0.25s` blur), and elemental wipes (foreground fire/dust/steam) for act shifts.
4. **Captions & Titles**:
   - **9:16**: Centered lower-third (`~1118px`, above `1248px` floor), 2–5 words per chunk, bold `#FACC15` yellow with crisp 8-way `#141210` ink outline, zero background boxes.
   - **16:9**: Bottom-centered (`80–110px` from bottom), `#FFF7E6` or `#FACC15` with dark ink outline + subtle readability shadow.
   - **Factual Integrity**: Cross-check every on-screen date/name stamp against spoken VO (never repeat a date typo like `1540` vs `1514`).
5. **Audio & Master Levels**: Layer voiceover (`~130 WPM` epic / `+6%` punchy reel) with mood-matched music ducked `-18 dB` to `-22 dB` and transient-aligned SFX (`+1 frame` after visual hit). Target `-16 to -14 LUFS` integrated and `≤ -1.0 dBTP` true peak.
6. **Output**: Render `9:16` Reels (`1080x1920`, `30 fps`) or `16:9` epics (`1920x1080`, `23.974`/`24 fps`) into `export/`.

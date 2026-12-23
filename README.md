# AGY Video Studio

Local AI-assisted video production studio built with **HyperFrames**, **FFmpeg**, **OpenAI Whisper**, and **Edge TTS**.

## Structure
- [STYLE_SHEET.md](STYLE_SHEET.md) & [.agents/rules/reel-style.md](.agents/rules/reel-style.md) — Visual, caption, motion, and audio rules derived from `style reference/`.
- [VIDEO_ANALYSIS.md](VIDEO_ANALYSIS.md) & [SCREENPLAY_SHOTLIST.json](SCREENPLAY_SHOTLIST.json) — Complete shot-by-shot analysis and reusable JSON blueprint of the 1514 György Dózsa dramatic epic.
- [demo-eiffel/](demo-eiffel/) — Original 9:16 animated historical reel (*Victor Lustig Sold the Eiffel Tower Twice*), rendered to [export/demo-reel.mp4](export/demo-reel.mp4).
- [remake-dozsa/](remake-dozsa/) — Upgraded 16:9 HD HyperFrames composition for the 1514 György Dózsa epic (fixes `1540`→`1514` title typo, adds historical context plaques, 44 Whisper-synced subtitles, and `-15 LUFS` normalized audio).
- `style reference/` — Source reference videos used for style extraction.
- `export/` — Final rendered outputs (`dozsa-1514-upgraded.mp4` is excluded from Git due to GitHub's 100 MB limit and can be re-rendered from `remake-dozsa/`).
- `raw videos/` — Drop folder for raw source footage.

## Rendering Projects
```bash
# 9:16 Demo Reel
cd demo-eiffel && node ../.agents/skills/hyperframes/scripts/plugin-cli.mjs render --quality delivery -o ../export/demo-reel.mp4

# 16:9 Upgraded Master (requires source-hd.mp4 in remake-dozsa/assets/video/)
cd remake-dozsa && node ../.agents/skills/hyperframes/scripts/plugin-cli.mjs render --quality looks -o ../export/dozsa-1514-upgraded.mp4
```

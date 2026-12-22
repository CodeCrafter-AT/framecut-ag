# antigravity-master-video-editor

A **100% local, open-source Google Antigravity skill** that analyzes a reference video's exact frame-level cuts and audio beats, then sequences, speed-ramps, center-crops, color-grades (with 3D `.cube` LUTs), mixes beat-aligned SFX, and renders your raw clips to match it frame-for-frame — using Python 3.10+, FFmpeg, and low-RAM segment-by-segment processing.

Zero cloud uploads. Zero paid APIs. Zero manual clip renaming.

---

## 3-Step Quickstart

### 1. Run One-Time Setup
```bash
chmod +x .agents/skills/master-video-editor/scripts/setup.sh
.agents/skills/master-video-editor/scripts/setup.sh
```
This checks `ffmpeg` and `ffprobe`, creates `.venv/` (using `uv` if available, else `python3 -m venv`), installs dependencies, generates starter `.cube` LUTs and synthetic CC0 `.wav` SFX, detects your fastest hardware H.264 encoder (`h264_videotoolbox`, `h264_nvenc`, or `libx264`), and writes the result into `config.json`.

### 2. Verify With the Built-In Offline Demo (Optional)
```bash
.venv/bin/python .agents/skills/master-video-editor/scripts/generate_demo.py
.venv/bin/python .agents/skills/master-video-editor/scripts/analyze_ref.py \
  --input workspace/1_reference/ref.mp4
.venv/bin/python .agents/skills/master-video-editor/scripts/validate_clips.py \
  --clips-dir workspace/2_raw_clips
.venv/bin/python .agents/skills/master-video-editor/scripts/assemble_edit.py \
  --lut moody_desaturated
.venv/bin/python .agents/skills/master-video-editor/scripts/verify_render.py
```

### 3. Use It in Google Antigravity
Type `/master-video-editor` in chat! Your agent will:
1. Open the right workspace folders for you automatically.
2. Let you drop raw phone clips with their **original filenames** (or paste/drag file paths directly into chat).
3. Analyze cuts & beats, map clips in `workspace/4_output/clip_map.json`, render low-RAM segments, normalize loudness to `-14.0 LUFS`, and verify frame accuracy within 1 frame.

---

## Workspace Mode vs. Global Mode

- **Workspace Mode (recommended for projects):** Keep `.agents/skills/master-video-editor/` right here inside this repository. Antigravity discovers it automatically when you open this folder.
- **Global Mode (available in every project):** Copy the skill folder to your global config:
  ```bash
  mkdir -p ~/.gemini/config/skills
  cp -r .agents/skills/master-video-editor ~/.gemini/config/skills/
  ```
  Then run `~/.gemini/config/skills/master-video-editor/scripts/setup.sh`.

---

## Beginner Folder Guide

| Folder | What goes here |
| --- | --- |
| `workspace/1_reference/` | The video whose cuts, pacing, and vibe you want to match |
| `workspace/2_raw_clips/` | Your raw footage (no renaming needed — original filenames work!) |
| `workspace/3_music/` | Optional custom song/audio track (`.mp3`, `.wav`, `.m4a`, etc.) |
| `workspace/4_output/` | Your `edit_blueprint.json`, `clip_map.json`, `final_edit.mp4`, and `render_report.json` |
| `workspace/.cache/` | Temporary per-segment renders and extracted reference audio (auto-cleaned) |

---

## Optional Add-Ons

- **Custom 3D LUTs:** Drop any `.cube` file into `.agents/skills/master-video-editor/resources/luts/` and pass `--lut your_look_name`.
- **Custom Transition SFX:** Drop CC0 `.wav` files into `.agents/skills/master-video-editor/resources/sfx/`.
- **Fast Drafts:** Pass `--preview` to `assemble_edit.py` and `verify_render.py` for quick 720p reviews before rendering at full resolution.
- **Strict Short-Clip Check:** Set `"short_clip_policy": "fail_and_ask"` in `.agents/skills/master-video-editor/config.json` (or pass `--policy fail_and_ask`) to pause instead of speed-ramping clips shorter than their target slot.
- **Faster Python Setup:** Install [`uv`](https://docs.astral.sh/uv/) if you want near-instant virtualenv creation; `setup.sh` detects it automatically.

---

## License

MIT License — see [LICENSE](LICENSE). Starter LUTs and synthetic SFX are locally generated under CC0 / MIT terms (see [.agents/skills/master-video-editor/resources/CREDITS.md](.agents/skills/master-video-editor/resources/CREDITS.md)).

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Single video transcription (manual)
bash scripts/bilibili_transcript.sh "https://www.bilibili.com/video/BVxxxxx/"

# Batch transcribe all new videos in favorites folder
.venv/bin/python3 scripts/batch_transcribe.py

# Scan favorites folder (no transcription, just list new items)
.venv/bin/python3 scripts/bilibili_scanner.py

# Fill missing AI summaries (parallel)
.venv/bin/python3 scripts/fill_summaries.py

# Fill with custom worker count
.venv/bin/python3 scripts/fill_summaries.py --workers 8

# Database statistics
.venv/bin/python3 scripts/fill_summaries.py --stats

# Migrate old TXT files to SQLite
.venv/bin/python3 scripts/migrate_to_db.py

# Dry-run migration
.venv/bin/python3 scripts/migrate_to_db.py --dry-run

# Generate summary for specific video
.venv/bin/python3 scripts/generate_summary.py --bvid BVxxxxx

# Setup virtual environment (first time)
python3 -m venv .venv
.venv/bin/pip install openai-whisper requests python-dotenv
```

## Architecture

### Three-tier subtitle fallback

The core transcription engine (`scripts/bilibili_transcript.sh`) auto-degrades:
1. **CC subtitles** (zh-CN, zh-TW, en, ja, etc.) — 100% accuracy, instant
2. **Bilibili AI subtitles** (ai-zh, ai-en, ai-ja, etc.) — ~85-90% accuracy
3. **OpenAI Whisper** local STT — model selection based on GPU/VRAM

### Scan-Script / Cronjob / Agent three-body pattern

See `references/architecture.md` for full detail. The system has two operating modes:

```
Timer trigger → Scanner script (bilibili_scanner.py)
  → Calls Bilibili API, diffs against processed_videos.txt
  → Outputs JSON with new_videos array
  → Batch processor (batch_transcribe.py) iterates over new items
    → For each: calls bilibili_transcript.sh
    → On success: writes to SQLite, generates AI summary, renders TXT file
```

### Data flow

```
Bilibili API → Scanner script → batch_transcribe.py
  → bilibili_transcript.sh (3-tier fallback)
    → SQLite database (.db/transcripts.db) — authoritative data source
      → TXT file (~/workspace/knowledge/bilibili/YYYY/MM/) — presentation layer
```

### Project structure

```
scripts/
  bilibili_transcript.sh   — Core transcription engine (bash, 3-tier fallback)
  bilibili_scanner.py       — Favorites folder scanner (outputs JSON)
  batch_transcribe.py       — Batch transcription scheduler (retry, report CSV)
  transcript_db.py          — SQLite data layer (CRUD, render_txt)
  generate_summary.py       — AI summary generator (calls OpenAI-compatible API)
  fill_summaries.py         — Parallel batch summary backfill
  migrate_to_db.py          — One-time TXT → SQLite migration
  logger.py                 — Shared logging to ~/.openclaw/workspace/.auto-transcript-state/logs/
references/
  architecture.md           — Three-body architecture documentation
  bilibili-fav-api.md       — Bilibili favorites API reference
.db/
  transcripts.db            — SQLite database (not in git)
```

### Key design decisions

- **DB is source of truth**: `transcript_db.py` manages SQLite; TXT files are rendered from DB on demand. Never write to TXT and expect DB to sync (exception: file-mode summary generation in `generate_summary.py` also updates DB).
- **3-tier degradation**: Each tier is attempted independently; failure at one level drops to the next. Whispers AI subtitles have a fallback attempt for subtitles not shown in `--list-subs`.
- **Whisper model selection**: GPU ≥6GB VRAM → `medium`, GPU <6GB → `small`, CPU ≤30min → `base`, CPU >30min → `tiny`.
- **Cookie detection**: `yt-dlp --cookies-from-browser` probes Chromium/WSL Chromium/Windows Edge/Firefox/Brave paths; script v5.1+ checks first 5 lines to avoid version warning false positives.
- **Title validation**: `batch_transcribe.py` re-fetches titles from Bilibili API after batch complete and auto-fixes any that changed (updater renamed video).
- **Processed video tracking**: Dual mechanism — `processed_videos.txt` for fast scanner dedup, SQLite `bvid UNIQUE` for DB-level dedup.
- **Whisper failures skip retry**: In batch mode, if a video falls through to Whisper and fails, it's not retried (model loading is too slow to retry).

### Configuration (.env)

| Variable | Purpose |
|----------|---------|
| `FAV_MEDIA_ID` | Bilibili favorites folder ID (required for batch/scan) |
| `OPENAI_API_KEY` | API key for AI summaries (optional, any OpenAI-compatible) |
| `SUMMARY_API_URL` | Custom API endpoint (default: OpenAI) |
| `SUMMARY_API_MODEL` | Model name (default: `gpt-4o-mini`) |

### Output organization

- TXT files: `~/workspace/knowledge/bilibili/YYYY/MM/` (by video publish date)
- State files: `~/.openclaw/workspace/.auto-transcript-state/`
  - `processed_videos.txt` — dedup tracking
  - `transcript_report.csv` — batch transcription reports
  - `logs/transcript.log` — centralized logs via `logger.py`
- Database: `.db/transcripts.db` (project-local, WAL mode)

### Dependencies

- **Required**: `yt-dlp`, `ffmpeg`, Python packages (`openai-whisper`, `requests`, `python-dotenv` in `.venv/`)
- **Optional**: `opencc` (traditional→simplified Chinese), `chromium-browser` (Bilibili login for AI subtitles)

# Telegram Shorts Bot

Telegram bot for making vertical Shorts from a YouTube link or an uploaded video.

## Features
- `/shorts` — **Shorts video qilish**: accepts a YouTube link or an uploaded video and makes vertical 1080x1920 Shorts.
- Languages: English (en), Russian (ru), Uzbek (uz, Latin).
- `/start` works (welcome + language picker) but is not shown in the bot command menu.

## Local run (Windows)
1. Create and activate venv
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```
2. Install deps
```powershell
pip install -r requirements.txt
```
3. Install FFmpeg and make sure `ffmpeg` and `ffprobe` are on PATH.
4. Create `.env` from `.env.example` and set `BOT_TOKEN`.
5. Run
```powershell
.\.venv\Scripts\python.exe -m bot.main
```

## Environment variables
- `BOT_TOKEN` (required)
- `MAX_YOUTUBE_MINUTES` (default 180)
- `SHORTS_LAYOUT` = `blur` or `crop` (default `blur`)
- `WHISPER_MODEL` (default `small`)
- `WHISPER_DEVICE` (default `cpu`)
- `WHISPER_COMPUTE_TYPE` (default `int8`)
- `LLM_API_KEY` / `LLM_BASE_URL` / `LLM_MODEL` (optional)

## Railway deploy
This repo includes `Dockerfile` (recommended for Railway) because FFmpeg is required.

### Steps
1. Push this project to GitHub (`Fahkrik/Fahrik`).
2. In Railway, create a new project from the GitHub repo.
3. Railway should detect the Dockerfile automatically.
4. Add environment variable:
   - `BOT_TOKEN=...`
5. Deploy.

### Notes
- The bot uses **long polling** (no web server/port required).
- Railway filesystem is ephemeral; temp files are cleaned automatically by the bot.
- For public YouTube links, `yt-dlp` works without cookies in most cases. If a specific video is restricted/age-gated/private/region-blocked, it cannot be downloaded.

## Troubleshooting
- If Railway build fails on FFmpeg: use the included `Dockerfile` (it installs ffmpeg).
- If a YouTube link fails: try another public link; restricted videos may not be downloadable.
- If commands don’t update in Telegram immediately: restart the bot and reopen the bot chat.

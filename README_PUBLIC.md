# Video Reader Restart v4 (Sanitized Public Copy)

This is a sanitized public snapshot of a known-good build.

## Included
- Frontend (`index.html`)
- API server (`api/app.py`)
- Upload helpers (`api/youtube_uploader.py`, `api/drive_uploader.py`, `api/tiktok_uploader.py`)

## Removed for safety
- OAuth credentials and token files
- `.env`
- Generated media/log artifacts

## Setup
1. Create virtualenv and install requirements
2. Copy `.env.example` to `.env` and fill values
3. Add `client_secret.json` and complete OAuth via `api/youtube_auth.py`
4. Run API app and open `http://127.0.0.1:5002`

# Installation

## Prerequisites

- Python 3.10+
- X/Twitter Developer App (for OAuth2)
- Optional: Slack app/bot token (for alerts)

## 1) Clone and install

```bash
git clone <your-repo>
cd twitter_bot
pip install -r requirements.txt
python -m playwright install
```

Notes:
- Playwright installs a browser used for HTML-to-image screenshots for advisories.

## 2) Configure environment

Create a `.env` in the project root. See [Configuration](Configuration) for all keys.

Minimum for replying to mentions:
```env
TWITTER_API_KEY=...
TWITTER_API_SECRET=...
TWITTER_ACCESS_TOKEN=...
TWITTER_ACCESS_SECRET=...
TWITTER_BEARER_TOKEN=...
OPENAI_API_KEY=...
```

If using Gemini-based responses:
```env
GEMINI_API_KEY=...
```

If posting advisories with OAuth2 and media upload:
```env
X_CLIENT_ID=...
X_CLIENT_SECRET=...
# Optional override (default http://127.0.0.1:8731/callback)
X_REDIRECT_URI=...
```

## 3) Generate X OAuth2 tokens (once)

```bash
export X_CLIENT_ID=... X_CLIENT_SECRET=...
python get_tokens.py
```
This opens a browser for consent and saves tokens to `.x_tokens.json`.

## 4) Sanity checks

- Mentions reply loop:
```bash
python src/scripts/reply_mentions.py
# or
python -m src.scripts.reply_mentions
```

- Post advisories (example):
```bash
python -c "from src.scripts.post_advisories import post_advisories; post_advisories('2025-01-01','2025-01-01', middleware_url='https://your-middleware')"
```



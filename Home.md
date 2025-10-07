# Twity: AI Twitter Bot

<table>
  <tr>
    <td valign="top"><img src="images/tweety.png" alt="Tweety" width="250"></td>
    <td valign="top"><img src="images/twity_func.png" alt="Twity Functionality" width="550"></td>
  </tr>
</table>

An AI-assisted X/Twitter bot that replies to mentions with context-aware answers and posts daily scheduled content. It integrates OpenAI/Gemini for reasoning, applies guardrails, and supports scheduled jobs via Modal and Slack notifications.

## What this bot does

- AI-powered replies to mentions (≤280 chars, threaded)
- Summarizes URLs from the parent tweet for extra context
- Guardrails and blacklist checks before posting
- Daily scheduled posts with images generated from PDFs/HTML
- Optional Slack notifications with recent mentions

## Quick start

1) Install dependencies
```bash
pip install -r requirements.txt
python -m playwright install
```

2) Configure environment
Create a `.env` with required keys (see Configuration) and generate X OAuth2 tokens:
```bash
export X_CLIENT_ID=... X_CLIENT_SECRET=...
python get_tokens.py   # saves .x_tokens.json
```

3) Run mention replies locally
```bash
python src/scripts/reply_mentions.py
# or
python -m src.scripts.reply_mentions
```

4) Post advisories for a date range
```bash
python -c "from src.scripts.post_advisories import post_advisories; print(post_advisories('2025-01-01','2025-01-01', middleware_url='https://your-middleware'))"
```

5) Schedule on Modal (optional)
- Local test entrypoint: `python main.py`
- Scheduled functions defined in `main.py` (see Architecture, Development)

## Documentation

- [Installation](Installation)
- [Configuration](Configuration)
- [Architecture](Architecture)
- [API Reference](API)
- [Development](Development)
- [Contributing](Contributing)


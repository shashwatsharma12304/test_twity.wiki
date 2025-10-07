# Development

## Local workflows

- Reply to mentions:
```bash
python src/scripts/reply_mentions.py
# or
python -m src.scripts.reply_mentions
```

- Post advisories for today via local entrypoint:
```bash
python main.py
```

- Post advisories for a range:
```bash
python -c "from src.scripts.post_advisories import post_advisories; post_advisories('2025-01-01','2025-01-02', middleware_url='https://your-middleware')"
```

## Modal scheduling (optional)

- Define secrets/volumes per `main.py`
- Run jobs remotely with Modal CLI (see Modal docs)
- Image build steps install Playwright browsers for HTML rendering

## Logging & state

- Structured logging to stdout
- `last_replied.json` tracks the last processed tweet
- `mentions_slack.json` stores fetched mentions for Slack summaries

## Code style

- Python 3.10+, type hints preferred
- Keep functions small; use early returns
- Avoid catching exceptions without handling/logging

## Testing

- Add unit tests for text composition and parsing helpers
- Consider integration tests with mocked X/Twitter endpoints

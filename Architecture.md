# Architecture

```
src/
  bot/
    auth.py          # Twitter v1.1 OAuth1 + bearer utilities
    twitter_bot.py   # Mentions fetch, parent tweet, replies threading
    blacklist.py     # Simple blacklist checks
    guardrails.py    # Safety/quality checks
    utils.py         # URL summarization, helpers
    x_auth.py        # X OAuth2 (PKCE + refresh) + media upload headers
  scripts/
    reply_mentions.py  # Orchestrates mention processing and replies
    post_advisories.py # Fetch advisories, render images, upload media, post
    search_and_reply.py# Optional proactive search (disabled by default)
  bot_checker/
    checker.py       # Builds mention report payloads
    slack.py         # Slack client for notifications
```

`main.py` defines Modal functions for scheduling:
- `scheduled_twitter_bot`: mention replies every 5 minutes
- `scheduled_checker`: hourly Slack updates
- `scheduled_post_advisories`: daily advisory posting (6 AM UTC)
- `@app.local_entrypoint()`: local test entrypoint for advisories

## Reply flow

1. `TwitterBot.fetch_mentions(window)` pulls mentions, filters self-replies
2. Parent tweet is fetched for context; URLs are summarized
3. Guardrails run; blacklist checked
4. Key topics are extracted (OpenAI); details are fetched from a knowledge source
5. Replies generated (Gemini/OpenAI) and posted as a thread

## Advisories flow

1. `post_scheduled_content(start,end,middleware_url)` fetches content metadata
2. Assets downloaded from S3 (PDF/HTML)
3. First page rendered to JPEG (PyMuPDF/Playwright)
4. Images uploaded to X via v2 media endpoints
5. Post created with composed text + media IDs

## Key design choices

- Uses OAuth1 for simple reply posting; OAuth2 for modern media APIs
- Strict 280-char budgeting with marketing tag and optional hashtags
- Modular components for swapping LLM providers or guardrails

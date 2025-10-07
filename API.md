# API Reference

This page documents the reusable functions in the core `src/bot` directory and the example scripts that use them.

## Core Logic (`src/bot`)

### `config.py`
- `Config.get(*keys: str, default: Any = None) -> Any`
  - Loads and provides access to values from `config.json`.

### `guardrails.py`
- `Guardrails.check(query: str) -> bool`
  - Checks if a query is relevant to the domain specified in `config.json`.

### `utils.py`
- `get_urls_summary(parent_tweet_text: str) -> str`
  - Extracts URLs from a tweet and summarizes their content using a prompt configured in `config.json`.

## Example Implementations (`src/scripts`)

The files in this directory are meant to be run directly or scheduled. They are examples of how to use the core logic for a specific domain.

### `reply_mentions.py`
- `process_and_reply(username: str = None) -> None`
  - An end-to-end script that fetches mentions, validates them using `Guardrails`, extracts domain-specific entities (as defined in `config.json`), fetches details, and posts threaded replies.

### `post_advisories.py`
- `post_scheduled_content(...) -> PostAdvisoriesResult`
  - A script that fetches data from a middleware source, formats it using a template from `config.json`, and posts it as a scheduled tweet with images.

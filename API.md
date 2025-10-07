# API Reference

This page documents high-level entrypoints and primary functions used by the bot.

## Scripts

### src/scripts/reply_mentions.py
- `process_and_reply(username: str) -> None`
  - Fetches recent mentions for `username`
  - Runs guardrails + blacklist checks
  - Extracts CVE IDs, fetches CVE details, and generates threaded replies
  - Posts replies via `TwitterBot.post_tweet_thread`

### src/scripts/post_advisories.py
- `post_advisories(start_date: str, end_date: str, middleware_url: str, cta_url: str = "https://threatintel.transilience.cloud", access_token: Optional[str] = None, workdir: Optional[str] = None, verbose: bool = True) -> PostAdvisoriesResult`
  - Fetches advisory metadata from middleware
  - Downloads PDF/HTML from S3, renders images, uploads media, and posts
  - Returns summary object with successes, failures, and workdir

- `build_post(a: Advisory, cta_url: str) -> str`
  - Produces a 280-safe post string with hashtags and marketing text

## Core bot

### src/bot/twitter_bot.py
- `class TwitterBot(username: str, state_file: str = "last_replied.json")`
  - `fetch_mentions(time_in_minutes: int) -> List[Dict]`
  - `fetch_tweet_details(tweet_id: str) -> Optional[Dict]`
  - `fetch_parent_tweet(tweet_id: str) -> Optional[Dict]`
  - `get_user_details(user_id: str) -> str`
  - `post_tweet_thread(tweet_id: str, reply_texts: List[str]) -> None`

## Auth

### src/bot/auth.py
- `get_twitter_auth() -> Dict[str, Optional[str]]`
- `create_oauth_session() -> OAuth1Session`
- `get_transilience_api_key() -> Optional[str]`

### src/bot/x_auth.py
- `ensure_access_token(...) -> str`
- `assert_user_context_or_explain(access_token: str)`
- `get_oauth2_headers(token: str) -> Dict[str, str]`

## Checker & Slack

### src/bot_checker/checker.py
- `Checker.mapper(time_in_minutes: int) -> None`
- `Checker.prepare_slack_messages() -> List[str]`

### src/bot_checker/slack.py
- `Slack.send_simple_message(message: str, channel_id: str) -> Dict`
- `Slack.send_simple_message_with_title(title: str, message: str, channel_id: str) -> Dict`

## Modal entrypoints (main.py)

- `scheduled_twitter_bot()`
- `scheduled_checker()`
- `scheduled_post_advisories()`
- `main()` (local testing entrypoint)

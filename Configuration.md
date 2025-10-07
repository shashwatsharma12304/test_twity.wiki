# Configuration

Configure via environment variables (e.g., `.env`).

## Core (Twitter v1.1 posting + v2 reads)

| Key | Description | Required |
|---|---|---|
| `TWITTER_API_KEY` | API key (v1.1) | Yes |
| `TWITTER_API_SECRET` | API secret (v1.1) | Yes |
| `TWITTER_ACCESS_TOKEN` | Access token (v1.1) | Yes |
| `TWITTER_ACCESS_SECRET` | Access secret (v1.1) | Yes |
| `TWITTER_BEARER_TOKEN` | Bearer token (v2) | Yes |
| `BOT_USER_ID` | Bot account user ID (for mentions API) | Yes |

## AI Providers

| Key | Description | Required |
|---|---|---|
| `OPENAI_API_KEY` | Used for topic extraction and reply generation | Yes (if OpenAI used) |
| `GEMINI_API_KEY` | Used for multi-reply JSON generation | Yes (if Gemini used) |

## Advisory Posting (OAuth2 + S3 + middleware)

| Key | Description | Required |
|---|---|---|
| `X_CLIENT_ID` | X OAuth2 confidential client ID | Yes (for advisories) |
| `X_CLIENT_SECRET` | X OAuth2 confidential client secret | Yes (for advisories) |
| `X_REDIRECT_URI` | Callback (defaults to `http://127.0.0.1:8731/callback`) | No |
| `X_TOKENS_FILE` | Custom tokens path (defaults to `.x_tokens.json`) | No |
| `TI_S3_BUCKET` | S3 bucket for advisory assets (default `transiliencepublic`) | No |
| `TI_MIDDLEWARE_URL` | TI middleware base URL (s3files endpoint) | No |
| `BI_MIDDLEWARE_URL` | Optional BI middleware base URL | No |

## Slack (optional)

| Key | Description | Required |
|---|---|---|
| `SLACK_BOT_TOKEN` | Bot token for posting messages | Yes (if Slack used) |

## Other

| Key | Description | Required |
|---|---|---|
| `TRANSILIENCE_API_KEY` | Key for a specific knowledge source API | Yes (if that source is used) |

## Token generation flow

1) Set `X_CLIENT_ID` and `X_CLIENT_SECRET`
2) Run `python get_tokens.py`
3) The file `.x_tokens.json` is created; keep it secure. Advisory posting uses OAuth2 and will refresh tokens automatically.



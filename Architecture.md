# Architecture

The bot is designed with a clear separation between its reusable core logic and domain-specific, deployable scripts.

```
/
├── src/
│   ├── bot/           # Core, generic, domain-agnostic logic
│   │   ├── auth.py
│   │   ├── config.py    # Loads and serves config.json
│   │   ├── guardrails.py  # Config-driven topic validation
│   │   ├── models.py    # Pydantic models for LLM responses
│   │   └── utils.py     # Generic utilities (URL summarizer, etc.)
│   │
│   └── scripts/       # Example implementations for specific domains
│       ├── reply_mentions.py
│       └── post_advisories.py
│
└── config.json        # Central file to control the bot's domain and behavior
```

## Reply Flow

1.  A script (e.g., `reply_mentions.py`) fetches a mention.
2.  The `Guardrails` class in `src/bot` is called. It uses the `topic_field` from `config.json` to check if the mention is relevant.
3.  If relevant, the bot extracts key entities (like `CVE`s in the security example) based on the `entity_type` and `entity_id_format` in the config.
4.  Details for these entities are fetched from the `entity_details_url` defined in the config.
5.  An LLM generates a response using a system prompt constructed from the `expert_role` and `key_attributes` in the config.
6.  The final reply is posted to Twitter.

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

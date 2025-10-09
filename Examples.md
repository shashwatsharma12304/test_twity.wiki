# Examples
## Legal & Finance Bots 

This page shows two complete examples — **Legal Research bot** and **Finance Markets bot** — using the same codebase. You’ll:

1. pick a domain config,
2. set the required API keys/secrets,
3. test with `modal run`, and
4. deploy on a schedule with `modal deploy`.

> **Repo layout we assume**
>
> ```
> twity/
> ├─ config.json                       # active config (copy one of the examples here)
> ├─ config.example_legal.json
> ├─ config.example_finance.json
> ├─ requirements.txt
> ├─ main.py                           # Modal app (functions + schedules)
> └─ src/...
> ```

---

## 0) Prerequisites

* Python 3.11+
* A Modal account + CLI (`pip install modal`)
* An X (Twitter) developer account (for posting & reading mentions)
* An OpenAI API key

> **Install deps (local):**
>
> ```bash
> python -m venv .venv && source .venv/bin/activate
> pip install -r twity/requirements.txt
> pip install modal
> ```

---

## 1) Configure credentials (all in one `.env`)

Create `twity/.env` with **exact variable names** the code expects:

```bash
# === X (Twitter) — required ===
TWITTER_API_KEY=...
TWITTER_API_SECRET=...
TWITTER_ACCESS_TOKEN=...
TWITTER_ACCESS_SECRET=...
TWITTER_BEARER_TOKEN=...
BOT_USER_ID=...            # numeric ID of your bot account (see below)

# === OpenAI — required ===
OPENAI_API_KEY=...

# === Optional extras (enable features when present) ===
# If you proxy Perplexity or a search/RAG service:
PPX_ENDPOINT=https://<your-perplexity-or-proxy-endpoint>/api

# If you use Gemini summarization helpers:
GEMINI_API_KEY=...

# If you fetch entity details from your own API:
API_URL=https://your-service/api
API_KEY=...

# For daily advisories (only if you use the included task):
TI_MIDDLEWARE_URL=https://threatintel.yourdomain/api
BI_MIDDLEWARE_URL=https://marketintel.yourdomain/api
```

### How to obtain each key (official, current)

**Modal credentials (for CLI & CI)**

* The simplest way is interactive setup:

  ```bash
  python -m modal setup
  ```

  This logs you in and stores credentials locally. ([docs.slack.dev][1])
* For CI/non-interactive, generate tokens:

  ```bash
  modal token new
  ```

  This prints `MODAL_TOKEN_ID` and `MODAL_TOKEN_SECRET` you can export in CI. ([mode.com][2])

**X (Twitter) API keys and tokens**

1. Create a **Project & App** in the X developer portal and generate:

   * **API Key** & **API Key Secret** (a.k.a. consumer key/secret)
   * **Access Token** & **Access Token Secret** (OAuth 1.0a User Context)
   * **Bearer Token** (App-only)
     Official docs: App auth + user lookup. ([python.langchain.com][3])
2. Get your bot’s **numeric user ID**:

   ```bash
   curl -H "Authorization: Bearer $TWITTER_BEARER_TOKEN" \
     "https://api.x.com/2/users/by/username/<your_handle>"
   # -> JSON contains .data.id -> use as BOT_USER_ID
   ```

   Endpoint reference.

**OpenAI API key**

* Create a key in the OpenAI Platform → API keys page and copy it as `OPENAI_API_KEY`. ([Analytics Vidhya][4])

**Perplexity API key (only if you call it directly)**

* If you later use Perplexity’s API directly, generate a key in their API portal (Billing may be required), then set an env like `PERPLEXITY_API_KEY` in your own proxy. ([docs.perplexity.ai][5])

---

## 2) Load secrets into Modal

Create a Modal **Secret** named `TWITTER` from your `.env`:

```bash
modal secret create TWITTER --from-dotenv twity/.env
# You can list it later:
modal secret list
```

> This attaches environment variables securely to your Modal functions.

---

## 3) Choose a domain config

This repo uses a **single active config at `twity/config.json`** (the loader reads that exact path).

### A) Legal bot

1. Copy the example:

```bash
cp twity/config.example_legal.json twity/config.json
```

2. (Optional) Open `twity/config.json` and adjust messaging. The **latest design** has three root sections:

* `domain`: expert role, entity type/format, and the key attributes to extract
* `content`: marketing text, advisory templates/hashtags, `generic_reply_prompt`
* `bot`: username, polling intervals and per-thread limits

Example (trimmed):

```json
{
  "domain": {
    "name": "Legal Research & Case Law",
    "expert_role": "legal expert",
    "topic_field": "law, legal matters, regulations, or court decisions",
    "entity_type": "Case",
    "entity_type_plural": "Cases",
    "entity_details": "legal precedents and rulings",
    "entity_id_format": "[Year] Court [Number]",
    "key_attributes": ["jurisdiction", "case type", "ruling summary", "legal implications"]
  },
  "content": {
    "marketing_text": "Ask @YourLegalBot for quick legal insights and case analysis! Visit: https://yourlegalsite.com",
    "advisory_marketing": "Checkout our Legal Research Platform: https://research.yourlegalsite.com",
    "advisory_hashtags": ["#LegalNews", "#CaseLaw", "#LegalTech"]
  },
  "bot": {
    "username": "YourLegalBot",
    "mention_check_interval_minutes": 5,
    "max_replies_per_conversation": 3
  }
}
```

### B) Finance bot

1. Copy the example:

```bash
cp twity/config.example_finance.json twity/config.json
```

2. (Optional) Tune hashtags/templates. This config uses entities like **Tickers** and key attributes (price, range, market cap, etc.).

---

## 4) One-time Modal image & schedules (already coded)

You **don’t** need to write Modal boilerplate — it’s already in `twity/main.py`. It defines:

* `scheduled_twitter_bot` → replies to mentions every 5 minutes
* `scheduled_checker` → hourly health check/Slack notifier
* `scheduled_post_advisories` → daily advisories at 06:00 UTC (use only if required)

It builds a container image with your repo sources and installs dependencies. Schedules are declared via `modal.Cron(...)`. ([Neon][6])

---

## 5) Test run (one-off)

Use `modal run` to invoke a function **once** in Modal’s cloud:

```bash
# Reply to mentions once (Legal OR Finance depending on twity/config.json)
modal run twity/main.py::scheduled_twitter_bot
```

CLI reference.

> Tip: If you also plan to use the advisory task, you can dry-run the local entrypoint (posts “today” from your middleware URLs if set):
>
> ```bash
> modal run twity/main.py::main
> ```

---

## 6) Deploy (turn on the schedules)

When you’re happy with a test run, **deploy** the app. This activates the cron schedules on Modal:

```bash
modal deploy twity/main.py
```

Deploy reference. ([modalgpu.com][7])

> * `scheduled_twitter_bot` will now run every 5 minutes
> * `scheduled_checker` runs hourly
> * `scheduled_post_advisories` runs daily at 06:00 UTC

---

## 7) Swap domains any time

To switch from **Legal** to **Finance** (or vice-versa):

```bash
cp twity/config.example_finance.json twity/config.json
# or
cp twity/config.example_legal.json twity/config.json
modal run twity/main.py::scheduled_twitter_bot   # quick one-off check
modal deploy twity/main.py                       # re-deploy schedules (if changed)
```





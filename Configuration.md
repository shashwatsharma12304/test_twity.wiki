# Configuration

The bot's ability to adapt to different domains is controlled by `config.json`. By changing the values in this file, you can pivot the bot from a cybersecurity expert to a legal assistant, a financial analyst, or any other role without changing the core Python code.

The `scripts` directory contains examples that consume this configuration.

## How it Works

The core logic in `src/bot` reads from `config.json` at runtime. For example:
-   `guardrails.py` uses the `domain.topic_field` to validate incoming tweets.
-   `reply_mentions.py` (in scripts) uses `domain.expert_role` to build its LLM prompts.
-   `post_advisories.py` (in scripts) uses `content.advisory_hashtags` and `content.advisory_post_template` to format its scheduled posts.

## Example `config.json` (for Cybersecurity)

```json
{
  "domain": {
    "name": "Cybersecurity & Threat Intelligence",
    "expert_role": "cybersecurity expert",
    "topic_field": "Cloud/Internet/Computer or any kind of security",
    "entity_type": "CVE",
    "entity_id_format": "CVE-[Year]-[Number]"
  },
  "api": {
    "entity_details_url": "https://vulns.transilienceapi.com/cves/{entity_name}"
  },
  "content": {
    "advisory_post_template": "🚨 {title}\n[{severity}] {published_date}\n\n{description}",
    "advisory_hashtags": ["#ThreatIntelligence", "#CyberSecurity"]
  },
  "bot": {
    "username": "transilienceai"
  }
}
```

To adapt the bot, you would create a new config file (e.g., `config.legal.json`) and either load it by modifying `src/bot/config.py` or by setting an environment variable that points to your desired config.



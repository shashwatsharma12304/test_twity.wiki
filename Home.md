# Twity: AI Twitter Bot

![Tweety](images/tweety.png)

An AI-assisted X/Twitter bot that provides intelligent, context-aware replies to mentions and posts scheduled content. Its behavior is driven by a central configuration file, allowing it to adapt to any domain.

## Key Features

<img src="images/twity_func.png" alt="Twity Functionality" width="500" align="right">

- **Domain-Agnostic Core**: The bot's main logic is generic and directed by `config.json`.
- **Configurable AI Prompts**: All prompts for language models (OpenAI, Gemini) are loaded from the config.
- **Dynamic Content Posting**: Posts scheduled content based on templates and data sources defined in the config.
- **Configurable Guardrails**: Ensures the bot stays on-topic by checking mentions against a configurable domain.
- **Example Implementations**: The `scripts` directory provides clear, deployable examples (e.g., for cybersecurity) that use the core bot logic.

## Documentation

- [Installation](Installation)
- [Configuration](Configuration)
- [Architecture](Architecture)
- [API Reference](API)
- [Development](Development)
- [Contributing](Contributing)


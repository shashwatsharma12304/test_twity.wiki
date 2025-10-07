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

## Functional Diagram

The diagram below illustrates how a user mention is processed. The central `config.json` file dictates the prompts, API endpoints, and keywords used by the generic core logic.

```latex
\documentclass{standalone}
\usepackage{tikz}
\usetikzlibrary{shapes.geometric, arrows, positioning, fit}

\begin{document}
\begin{tikzpicture}[
    node distance=1.5cm and 2cm,
    every node/.style={align=center},
    input/.style={rectangle, rounded corners, draw, fill=blue!10, minimum height=1cm, minimum width=2.5cm},
    bot/.style={rectangle, rounded corners, draw, fill=green!10, minimum height=3cm, minimum width=3cm},
    core/.style={rectangle, draw, fill=yellow!10, dashed, minimum height=1cm},
    output/.style={rectangle, rounded corners, draw, fill=purple!10, minimum height=1cm, minimum width=2.5cm},
    config/.style={cylinder, shape border rotate=90, draw, fill=orange!10, minimum height=1.2cm, aspect=0.4},
    arrow/.style={-stealth, thick}
]

% Nodes
\node[input] (mention) {User Mention};
\node[bot, right=of mention] (twity) {Twity Bot};
\node[config, below=of twity, yshift=0.5cm] (config) {config.json};

% Core Logic Nodes inside a fitted node
\node[core, above right=0.2cm and 0.5cm of twity] (guardrails) {Guardrails};
\node[core, below=0.2cm of guardrails] (llm) {LLM Prompts};
\node[core, below=0.2cm of llm] (api) {API Calls};
\node[fit=(guardrails) (llm) (api), draw, rounded corners, fill=gray!5, label={[yshift=0.2cm]above:Core Logic}] (core_logic) {};

\node[output, right=of core_logic] (reply) {Generated Reply};

% Arrows
\draw[arrow] (mention) -> (twity);
\draw[arrow] (twity) -> (core_logic);
\draw[arrow, dashed] (config) -> (core_logic);
\draw[arrow] (core_logic) -> (reply);

\end{tikzpicture}
\end{document}
```
*This is a LaTeX/TikZ diagram. You can render it using any standard LaTeX compiler to see a visual representation of the flow.*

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

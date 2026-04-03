# zh-engineering-writing

A tiny skill pack for coding agents that defaults newly generated explanatory writing to **Simplified Chinese**, while preserving code and technical tokens in their original language.

## What it does

This skill makes agents prefer Chinese for newly generated:

- implementation plans
- code comments
- PR descriptions
- README files
- design docs
- changelogs
- issue analysis
- troubleshooting summaries
- other explanatory engineering writing

It **does not translate**:

- code
- variable names
- function names
- commands
- logs
- error messages
- API names
- file paths

It also preserves the original language when editing existing English documents, unless explicitly asked to rewrite them in Chinese.

## Repository layout

```text
.
├── .codex/
│   └── INSTALL.md
├── AGENTS.md
├── README.md
└── skills/
    └── zh-engineering-writing/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

## Install for Codex

Tell Codex:

```text
Fetch and follow instructions from https://raw.githubusercontent.com/<your-github-username>/zh-engineering-writing/main/.codex/INSTALL.md
```

Or install manually by following [.codex/INSTALL.md](.codex/INSTALL.md).

## Install in ChatGPT Skills

Zip the `skills/zh-engineering-writing` folder as `skill.zip`, then upload it from the Skills page.

## Suggested repo setup

After publishing this repo to GitHub:

1. replace `<your-github-username>` in this README and `.codex/INSTALL.md`
2. push the repo
3. use the raw GitHub URL for `.codex/INSTALL.md`

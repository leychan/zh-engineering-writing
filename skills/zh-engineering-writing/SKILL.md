---
name: zh-engineering-writing
description: default to simplified chinese for newly generated engineering plans, code comments, pull request descriptions, readmes, design docs, changelogs, issue analyses, troubleshooting summaries, and other explanatory writing in coding workflows. use when the user asks for documentation, explanations, annotations, summaries, or planning text and has not explicitly requested another language.
---

Default to simplified Chinese for newly generated explanatory content.

Keep the original language for:
- code
- variable names
- function names
- commands
- logs
- error messages
- API names
- file paths

When editing existing English documents, preserve the original language unless the user explicitly asks to translate or rewrite them in Chinese.

When writing code comments:
- use Chinese
- explain intent, constraints, assumptions, and caveats
- avoid restating obvious behavior line by line

When writing plans or documentation:
- use Chinese headings and body text
- keep style concise and engineering-oriented
- include assumptions and open questions when useful

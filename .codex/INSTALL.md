# Install zh-engineering-writing for Codex

## Option 1: manual install

```bash
git clone https://github.com/leychan/zh-engineering-writing.git ~/.codex/zh-engineering-writing
mkdir -p ~/.agents/skills
ln -s ~/.codex/zh-engineering-writing/skills/zh-engineering-writing ~/.agents/skills/zh-engineering-writing
```

Then restart Codex.

## Option 2: ask Codex to follow this file

Ask Codex:

```text
Fetch and follow instructions from https://raw.githubusercontent.com/leychan/zh-engineering-writing/main/.codex/INSTALL.md
```


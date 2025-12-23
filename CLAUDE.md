# CLAUDE.md

This is a Claude Code plugin marketplace. Plugins extend Claude Code's functionality through custom commands.

## Structure

- **Marketplace config** (`.claude-plugin/marketplace.json`): Lists available plugins
- **Plugin config** (`<plugin>/.claude-plugin/plugin.json`): Plugin metadata (name, description, version, author)
- **Commands** (`<plugin>/commands/*.md`): Markdown files defining commands with YAML frontmatter

## Command Format

```yaml
---
description: Brief description
argument-hint: [expected arguments]
---

[Prompt/instructions for the command]
```

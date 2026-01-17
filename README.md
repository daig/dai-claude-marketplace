# Dai's Claude Code Marketplace

Personal collection of Claude Code plugins.

## Installation

Add to your Claude Code settings (`~/.claude/settings.json` or `.claude/settings.json`):

```json
{
  "marketplaces": [
    {
      "source": "github",
      "repo": "daig/dai-claude-marketplace"
    }
  ]
}
```

Then enable plugins you want:

```json
{
  "plugins": [
    "dai-claude-marketplace/relay-graphql",
    "dai-claude-marketplace/plugin-dev"
  ]
}
```

## Available Plugins

| Plugin | Description |
|--------|-------------|
| **relay-graphql** | GraphQL fundamentals and Relay client for React/TypeScript |
| **plugin-dev** | Learn to develop Claude Code plugins - covers all 7 component types |

## Plugin Repositories

- [relay-graphql](https://github.com/daig/claude-relay-plugin) - GraphQL & Relay skills
- [plugin-dev](https://github.com/daig/claude-plugin-dev) - Plugin development guide

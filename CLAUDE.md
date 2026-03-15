# CLAUDE.md

## Plugin Version Management

When you make changes to a plugin, you **must** bump the `version` field in `.claude-plugin/plugin.json` before pushing. The marketplace uses this version to detect updates — if you don't bump it, users won't get the new version when they pull from the marketplace.

Use semver:
- **Patch** (1.0.0 → 1.0.1): typos, minor doc fixes
- **Minor** (1.0.0 → 1.1.0): new content, new skills, new MCP servers, meaningful changes
- **Major** (1.0.0 → 2.0.0): breaking changes to skill triggers or MCP server configuration

## Plugin Repositories

Each plugin lives in its own repo. See README.md for the full list and links.

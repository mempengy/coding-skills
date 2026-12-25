# External Plugins

This directory mirrors the layout of `anthropics/claude-plugins-official` and is reserved for vendored or wrapped third-party plugins (such as MCP server wrappers or external integrations).

For public GitHub skill repositories that do not need local wrapper files, plugins can also be referenced directly in `.claude-plugin/marketplace.json` using `"source": { "source": "github", "repo": "owner/repo" }` (or `"git-subdir"` with a pinned commit `sha`).

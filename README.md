# Tikner Code Plugins Marketplace

A curated marketplace of high-quality plugins for Tikner Code.

## Structure

- **`/plugins`** - Internal plugins developed and maintained by Thinking Agents Lab
- **`/external_plugins`** - Third-party plugins from partners and the community

## Installation

Plugins can be installed directly from this marketplace via Tikner Code's plugin system.

## Plugin Structure

Each plugin follows a standard structure:

```
plugin-name/
├── .tikner-plugin/
│   └── plugin.json      # Plugin metadata (required)
├── .mcp.json            # MCP server configuration (optional)
├── commands/            # Slash commands (optional)
├── agents/              # Agent definitions (optional)
├── skills/              # Skill definitions (optional)
└── README.md            # Documentation
```

## License

Please see each linked plugin for the relevant LICENSE file.

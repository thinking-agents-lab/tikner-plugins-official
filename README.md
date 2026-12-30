# Tikner Code Plugins Marketplace

A curated marketplace of high-quality plugins for Tikner Code.

## Structure

- **`/plugins`** - Internal plugins developed and maintained by Thinking Agents Lab
- **`/external_plugins`** - Third-party plugins from partners and the community

## Installation

Plugins can be installed directly from this marketplace via Tikner Code's plugin system:

```bash
tikner plugin install thinking-agents-lab/tikner-plugins-official terraform            # for this repository (.tikner/)
tikner plugin install thinking-agents-lab/tikner-plugins-official github -s user       # for all your repositories
tikner plugin list
tikner plugin remove terraform
```

The plugins are listed in [`.tikner-plugin/marketplace.json`](.tikner-plugin/marketplace.json). After installing one, `/mcp` in
Tikner Code shows its MCP server and whether it is connected. Some servers need a token of yours, read from your environment:
`GITHUB_PERSONAL_ACCESS_TOKEN` for `github`, and `TFE_TOKEN` (optional, HCP Terraform or Terraform Enterprise only) for `terraform`.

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

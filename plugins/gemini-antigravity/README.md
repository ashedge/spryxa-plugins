# Spryxa Official Plugin for Google Antigravity

Connect **Google Antigravity** (Gemini Agents) to [Spryxa](https://spryxa.ai) as a single toggleable plugin bundle containing Spryxa's Streamable HTTP MCP server, always-on safety rules, and six canonical marketing operator skills.

## What's Included

- **Plugin Manifest (`plugin.json`)**: Metadata, logo, and 3 starter prompts for Antigravity Customizations & Marketplace.
- **MCP Server (`mcp_config.json`)**: Connects to `https://app.spryxa.ai/mcp` via Streamable HTTP (OAuth 2.1).
- **Always-On Rules (`rules/AGENTS.md`)**: Enforces session bootstrap, draft-first social queues, and approval gates whenever the plugin is enabled.
- **6 Canonical Skills (`skills/`)**: `calling-spryxa-tools`, `driving-spryxa-outcomes`, `managing-spryxa-social`, `connecting-spryxa-platforms`, `running-spryxa-search`, and `running-spryxa-unattended`.

## Local Development / Install

Copy or symlink this folder into `~/.gemini/config/plugins/spryxa/`:

```bash
ln -s "$(pwd)/plugins/gemini-antigravity" ~/.gemini/config/plugins/spryxa
```

Then enable **Spryxa** on the Antigravity Customizations page and sign in via OAuth when prompted.

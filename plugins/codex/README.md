# Spryxa Official Plugin for OpenAI Codex & ChatGPT Dots

Connect **OpenAI Codex**, **ChatGPT Dots**, and **ChatGPT Apps / Connectors** to [Spryxa](https://spryxa.ai) via Spryxa's Streamable HTTP MCP server (`https://app.spryxa.ai/mcp`) and eight skills.

## Project shortcuts

Use the status and inbox skills to review the active project and pending decisions. These checks use read operations only. Access depends on your Spryxa role. For a limited tool list, begin with the current project and check which tools the connection exposes.

## What's Included

- **Plugin Manifest (`.codex-plugin/plugin.json`) & Marketplace (`.agents/plugins/marketplace.json`)**: Configures the remote Spryxa MCP server (`https://app.spryxa.ai/mcp`) and bundles all eight Spryxa skills.
- **Remote MCP Server (`.mcp.json`)**: OAuth 2.1 with PKCE `S256`, Dynamic Client Registration, and CIMD; also supports Spryxa agent keys (`spx_ak_...`) for headless or Responses API agents.
- **6 Canonical Skills (`skills/`)**: `calling-spryxa-tools`, `driving-spryxa-outcomes`, `managing-spryxa-social`, `connecting-spryxa-platforms`, `running-spryxa-search`, and `running-spryxa-unattended`.

## Installation

### OpenAI Codex

Enable the plugin in `.codex/config.toml` (or add the marketplace repo):

```toml
[plugins."spryxa@spryxa-official"]
enabled = true
```

Or connect the MCP server directly via CLI:

```bash
codex mcp add spryxa --url https://app.spryxa.ai/mcp
codex mcp login spryxa
```

### ChatGPT Dots & ChatGPT Connectors

1. In ChatGPT, open **Settings → Apps & Connectors → Advanced**, enable **Developer mode** (for write tools), and add **Spryxa** (or connect `https://app.spryxa.ai/mcp` with **OAuth**).
2. Sign in to Spryxa, choose the client or account scope plus starting project, and approve.
3. Attach the **Spryxa** plugin to your Dot and set standing rules so outward actions (publish, send, launch) always go through Spryxa's approval gate.

### OpenAI Responses API / Unattended Bots

Use a Spryxa agent key (`SPRYXA_AGENT_KEY`) with `server_url: "https://app.spryxa.ai/mcp"` and scope `allowed_tools` to the tools your bot needs.

## First Prompt

> Call `spryxa_get_session` and tell me what Spryxa can do for my active project.

[Privacy](https://spryxa.ai/privacy-policy) · [Terms](https://spryxa.ai/terms-of-service) · [Support](https://spryxa.ai/contact-us)

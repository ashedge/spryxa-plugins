# Spryxa Official Extension for Gemini CLI

Connect **Gemini CLI** to [Spryxa](https://spryxa.ai) via Spryxa's Streamable HTTP MCP server (`https://app.spryxa.ai/mcp`), custom `/spryxa:*` slash commands, and six canonical marketing operator skills.

## What's Included

- **Extension Manifest (`gemini-extension.json`)**: Configures the remote HTTP MCP server at `https://app.spryxa.ai/mcp`.
- **Context Playbook (`GEMINI.md`)**: Always-on Spryxa session bootstrap and approval-gate rules.
- **Slash Commands (`commands/spryxa/`)**:
  - `/spryxa:status` — check session, project capabilities, and pending approvals.
  - `/spryxa:audit` — inspect website conversion and SEO audit findings.
  - `/spryxa:social` — review or draft social content queue items.
  - `/spryxa:mission` — create, review, or monitor marketing missions.
- **6 Canonical Skills (`skills/`)**: `calling-spryxa-tools`, `driving-spryxa-outcomes`, `managing-spryxa-social`, `connecting-spryxa-platforms`, `running-spryxa-search`, and `running-spryxa-unattended`.

## Installation

```bash
gemini extensions install https://github.com/ashedge/spryxa-plugins
```

Or link locally during development:

```bash
gemini extensions link ./plugins/gemini-cli
```

Sign in via OAuth when prompted by Gemini CLI, then run `/spryxa:status` to verify your connection.

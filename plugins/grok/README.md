# Spryxa Official Plugin for Grok Bot & Grok Build

Connect **Grok Bot**, **Grok Build**, **grok.com**, and the **xAI Responses API** to [Spryxa](https://spryxa.ai) via Spryxa's Streamable HTTP MCP server (`https://app.spryxa.ai/mcp`) and six canonical marketing operator skills.

## What's Included

- **Plugin Manifest (`.grok-plugin/plugin.json`) & Marketplace (`.grok-plugin/marketplace.json`)**: Ready for Grok Bot, Grok Build, and submission to `xai-org/plugin-marketplace` and `grok.com/marketplace/submit-a-plugin`.
- **Remote MCP Server (`.mcp.json`)**: Points directly at `https://app.spryxa.ai/mcp` (Streamable HTTP with OAuth 2.1 or Spryxa agent keys).
- **6 Canonical Skills (`skills/`)**: Includes `running-spryxa-unattended` specifically designed for unattended Grok Bot / agent-key workflows with idempotency keys and approval-inbox routing.

## Installation

### grok.com & Grok Bot (Interactive OAuth)

1. Open **grok.com → Connectors → + Add connector → Custom** (or install **Spryxa** from the Grok Marketplace once listed).
2. Enter URL: `https://app.spryxa.ai/mcp`.
3. Sign in to Spryxa, choose your client or account scope and starting project, and approve.
4. For **Grok Business / Enterprise**, an admin adds the connector first in **console.x.ai → Grok Business → Connectors**.

### xAI API / Headless Grok Bot (Agent Key)

Create an agent key (`spx_ak_...`) in **Spryxa → Settings → Connections → AI agent keys** and pass it to the xAI Responses API:

```bash
curl https://api.x.ai/v1/responses \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "grok-4",
    "input": "Call spryxa_get_session and summarize this week in my Spryxa project.",
    "tools": [{
      "type": "mcp",
      "server_label": "spryxa",
      "server_url": "https://app.spryxa.ai/mcp",
      "authorization": "'"$SPRYXA_AGENT_KEY"'",
      "allowed_tools": [
        "spryxa_get_session",
        "spryxa_list_projects",
        "spryxa_get_insights_overview",
        "spryxa_get_site_analysis",
        "search",
        "fetch"
      ]
    }]
  }'
```

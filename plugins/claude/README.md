# Spryxa Official Plugin for Claude (Code, Cowork & Duet)

Connect **Claude Code**, **Claude Cowork**, and **Claude Duet** to [Spryxa](https://spryxa.ai) via Spryxa's Streamable HTTP MCP server (`https://app.spryxa.ai/mcp`) and eight skills.

## Project shortcuts

Use `/spryxa:status` to check the active project and its latest audit, and `/spryxa:inbox` to see pending decisions. These checks use read operations only. Access depends on your Spryxa role. For a limited tool list, begin with the current project and check which tools the connection exposes.

## What's Included

- **Remote MCP Server (`.mcp.json`)**: Connects to `https://app.spryxa.ai/mcp` using OAuth 2.1 (PKCE `S256`, Dynamic Client Registration, CIMD) or an agent key (`spx_ak_...`) for headless runs.
- **6 Canonical Skills (`skills/`)**:
  - `calling-spryxa-tools` — session bootstrap, exact tool names, read-before-write, confirmation handshake, call-budget rules.
  - `driving-spryxa-outcomes` — end-to-end marketing mission loop (brief → strategy sprint → approve → dispatch → monitor).
  - `managing-spryxa-social` — social content queue, drafting, scheduling, series, publishing, and performance.
  - `connecting-spryxa-platforms` — OAuth linking, health checks, repair, and disconnection for social/ad/CRM integrations.
  - `running-spryxa-search` — keyword research, rank tracking, backlinks, page speed, and AI-assistant visibility.
  - `running-spryxa-unattended` — autonomy policy, approval queue, idempotent retries, and reporting for Cowork/Duet/headless runs.

## Installation

### Claude Code

```bash
claude plugin marketplace add https://github.com/ashedge/spryxa-plugins
claude plugin install spryxa@spryxa-official
```

Then run `/mcp` inside Claude Code to sign in to Spryxa via browser OAuth.

For an unattended workflow, create a scoped agent key in **Spryxa → Settings → Connections → AI agent keys**. Use your automation host’s secret manager. Keep keys out of prompts, shell history and plugin configuration. The plugin uses browser sign-in and does not read keys from your machine.

### Data and permissions

The skills call the Spryxa server declared in this plugin. Spryxa can read project records, including personal data, and store requested work such as drafts and reports. A requested action can send data to services you have connected in Spryxa. Review the project, recipients and credit cost before approving an action. See the [connection guide](https://spryxa.ai/connect) and [retention policy](https://spryxa.ai/privacy-policy).

### Claude Cowork & Claude Duet

1. Add `https://app.spryxa.ai/mcp` in **Settings → Connectors → Add custom connector**.
2. Sign in to Spryxa and choose the client or account scope plus starting project.
3. For background/proactive Duet or Cowork tasks, configure your project's autonomy policy in Spryxa so spend and outward actions route cleanly to your Spryxa approval inbox.

## First Prompt

> Call `spryxa_get_session` and tell me what Spryxa can do for my active project.

[Privacy](https://spryxa.ai/privacy-policy) · [Terms](https://spryxa.ai/terms-of-service) · [Support](https://spryxa.ai/contact-us)

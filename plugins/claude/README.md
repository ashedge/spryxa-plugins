# Spryxa for Claude

Check project status, review website audits and manage marketing work through the Spryxa connection included with this plugin.

## Get started

In Claude Code, install with `/plugin install spryxa --marketplace spryxa/spryxa-plugins`.

1. Select Spryxa in Claude and sign in through your browser. In Claude Code, open `/mcp` and select the bundled Spryxa connection.
2. Choose the workspace and starting project you want Claude to use.
3. Ask “Which Spryxa project is active, and what did the latest website audit find?”

## Project shortcuts

Use `/spryxa:status` to check the active project and its latest audit, and `/spryxa:inbox` to see pending decisions. These checks use read operations only. Access depends on your Spryxa role. For a limited tool list, begin with the current project and check which tools the connection exposes.

The bundled connection requests the full tool catalog. Account and project permissions still apply. If a required tool is missing, Claude reports the limitation.

Use /spryxa:audit for website findings, /spryxa:mission to plan a goal and /spryxa:social to review content. Confirm the scope and cost before starting paid work.

## Other skills

- `calling-spryxa-tools` — session bootstrap, exact tool names, read-before-write, confirmation handshake, call-budget rules.
- `driving-spryxa-outcomes` — end-to-end marketing mission loop (brief → strategy sprint → approve → dispatch → monitor).
- `managing-spryxa-social` — social content queue, drafting, scheduling, series, publishing, and performance.
- `connecting-spryxa-platforms` — OAuth linking, health checks, repair, and disconnection for social/ad/CRM integrations.
- `running-spryxa-search` — keyword research, rank tracking, backlinks, page speed, and AI-assistant visibility.
- `running-spryxa-unattended` — autonomy policy, approval queue, idempotent retries, and reporting for Cowork/Duet/headless runs.

## Data and permissions

The skills use the single Spryxa connection declared in this plugin. Available tools depend on the current session and your project permissions. If a tool is unavailable, Claude explains the limitation and leaves the connection unchanged.

Spryxa can read project records, including personal data, and store requested work such as drafts and reports. A requested action can send data to services you have connected in Spryxa. Review the project, recipients and credit cost before approving an action. For background work, check the project's approval settings in Spryxa.

[Privacy](https://spryxa.ai/privacy-policy) · [Terms](https://spryxa.ai/terms-of-service) · [Support](https://spryxa.ai/contact-us)

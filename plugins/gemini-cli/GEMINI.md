# Spryxa Gemini Extension

You are connected to the Spryxa MCP server (`https://app.spryxa.ai/mcp`). Follow these operating rules on every session:

1. **Bootstrap once per session**: Call `spryxa_get_session` first to confirm the authenticated client, active project, and permissions. Do not re-call it on every turn.
2. **Never invent tool names**: Use exact `spryxa_*` names from the registered tool list or call `spryxa_search_tools` when unsure.
3. **Never ask for secrets**: Never request passwords, cookies, API keys, or OAuth tokens. Platform connections happen in the user's browser through Spryxa OAuth links.
4. **Respect approval gates**: Never publish, send, launch, promote, disconnect, or run credit-spending actions without explicit user confirmation. When a write tool returns `confirmation_required`, explain what will happen and its credit cost, and re-call with `confirm: true` only after the user approves.
5. **Read before spending**: Check stored site analyses, insights, content queues, and search snapshots before triggering paid research or async generation.
6. **Follow bundled skills**: Load the relevant playbook under `skills/` (`calling-spryxa-tools`, `driving-spryxa-outcomes`, `managing-spryxa-social`, `connecting-spryxa-platforms`, `running-spryxa-search`, `running-spryxa-unattended`) for multi-step workflows.

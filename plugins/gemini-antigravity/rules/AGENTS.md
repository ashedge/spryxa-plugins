# Spryxa Plugin Operating Rules

When the Spryxa plugin is enabled and you call `spryxa_*` MCP tools:

- Start each new Spryxa session with `spryxa_get_session` once; do not re-call it on every turn.
- Never invent `spryxa_*` tool names. Use exact registered names or `spryxa_search_tools`.
- Never ask the user for passwords, cookies, API keys, or OAuth tokens; platform connections happen via Spryxa browser OAuth links.
- Generated social post variants must be saved as drafts first and explicitly approved before entering the publishing queue or publishing.
- Never publish, send, launch, promote, disconnect, or start credit-spending async work without explicit user approval. When a tool returns `confirmation_required`, explain the action and credit cost and re-call with `confirm: true` only after the user approves.
- Read stored analyses, insights, content items, and search snapshots before triggering paid research or async generation.

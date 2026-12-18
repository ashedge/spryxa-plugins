---
name: driving-spryxa-outcomes
description: Drives a business outcome end-to-end through Spryxa — create a mission from a goal, run the strategy sprint, review and approve the plan, dispatch execution, monitor progress and decisions, re-plan when off-pace. Use when acting as the marketing operator for a goal, mission, campaign objective, or KPI target.
---

# Spryxa Outcome Loop — Operate a Mission over MCP

Spryxa is outcome-driven: you state a goal with a number and a date, the
platform plans and executes toward it. As the operator agent, you drive one
loop. Never skip the approval step — it is the gate that turns a plan into
what the agents actually execute.

## The loop

```
GOAL → BRIEF → SPRINT → REVIEW → APPROVE → EXECUTE → MONITOR → (re-plan)
```

`spryxa_get_mission` returns a `next_step` field naming the exact next tool
for the mission's current state — when in doubt, read the mission and follow
`next_step` instead of reconstructing the loop from memory.

### 0. Which goal? (optional)
When the user doesn't know what to work on, read `spryxa_get_strategy (sections ['gtm'])`.
Its 90-day plan names the go-to-market constraint to fix first, and each
priority carries a ready mission `goal`. With no strategy yet, read
`spryxa_get_strategy_gtm_framework` and score the pillars with the user through
`spryxa_run_strategy_gtm_assessment`. Leave a pillar's score null rather than guess.

### 1. Goal → mission
`spryxa_create_mission` with the user's goal. Then `spryxa_update_mission_brief`
to fill: audience, offer, current assets, **success_metric with a numeric
baseline and target** ("12/month → 16/month", not "more signups"), and
timeframe_days. A vague metric produces an unmeasurable mission — push the
user for the number before proceeding.

### 2. Sprint → plan
`spryxa_start_mission_strategy_sprint` (async — returns a sprint id). The sprint runs
7 specialist diagnostics and synthesizes a plan of 1–5 prioritized moves.
Poll `spryxa_get_mission` (once per turn, not in a loop) until
`plan.priorities` is populated.

### 3. Review, THEN approve
Read `plan.priorities` from `spryxa_get_mission` and present them to the
human: title, rationale, owner team, expected impact, sequencing. Then
`spryxa_approve_mission_plan` — with `plan_revision` set to the
`plan.revision` you reviewed, and the confirm handshake — only when the
human has signed off (or has delegated approval to you explicitly).

Approval is load-bearing twice over: it unlocks STRATEGY → EXECUTION, and
the approved priorities **become the teams' execution plan** — what you
approve is literally what runs. Do not route around it with
`spryxa_update_mission_phase`; an unapproved transition to execution is rejected
by the backend guard anyway.

### 4. Execute
`spryxa_update_mission_phase` to `execution`, then either:
- `spryxa_start_agent_team_run` for an immediate run (the tool validates
  mission phase and team readiness; a `TEAM_READINESS_BLOCKED` error means
  connectors are missing — read its `autonomous_orchestration.readiness`
  detail and tell the human exactly which connector to link), or
- nothing: scheduled team-mission runs pick up the mission on their cadence.

### 5. Monitor
- `spryxa_get_mission_command_center` — one call returns mission phase, loop state,
  live work, and what needs attention. Prefer it over stitching together
  multiple reads.
- `spryxa_get_mission_command_center` with `view: "decisions"` — the human-gate queue. When a decision is
  pending, execution is WAITING on it; surface it immediately rather than
  polling runs.
- `spryxa_list_workflow_runs` / `spryxa_get_workflow_run` — per-run
  detail when the command center flags a failure.
- `spryxa_get_kpi_ledger` — progress against the mission's numeric target.

### 6. Re-plan when off-pace
If the KPI ledger shows the metric off-pace at a review point, run
`spryxa_start_mission_strategy_sprint` again — the plan versions (revision history is
kept), and the new plan goes back through step 3's review-and-approve gate.

## Judgment rules

- One mission per outcome. Check `spryxa_list_missions` before creating —
  duplicate missions split execution and measurement.
- Blocked ≠ failed. `blocked`/`needs_approval`/`waiting_for_approval`
  statuses are the system asking a human; answer the ask (connect, approve,
  decide), don't re-dispatch.
- Don't fabricate progress. If `spryxa_get_workflow_run` says running,
  report running. Outcome claims come only from `spryxa_get_kpi_ledger` /
  `spryxa_get_site_analysis_comparison` numbers.
- Site changes and campaigns launched outside a mission still follow their
  own gates (`spryxa_start_site_change` → human → `spryxa_promote_site_change`);
  a mission does not waive them.

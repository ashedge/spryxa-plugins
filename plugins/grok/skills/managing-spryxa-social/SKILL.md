---
name: managing-spryxa-social
description: Manages a client's social media through Spryxa — review the content queue, generate and edit posts, schedule single posts and series, publish, and read performance. Use when a client asks about their social posts, content calendar, scheduling, publishing, or social performance on LinkedIn, Instagram, Facebook, or Twitter.
---

# Managing Spryxa Social

The operating rule: **the queue is the source of truth, and nothing publishes
without either the client's standing approval settings or an explicit
confirm.** You manage the calendar; the client owns the voice.

## Daily loop

1. `spryxa_list_content_review_queue` — what's drafted, scheduled, awaiting
   approval, failed. Triage failures first: a failed post is usually a
   disconnected account → switch to the connecting-spryxa-platforms skill.
2. `spryxa_list_content_items` / `spryxa_get_content_item` — read a piece
   before editing, scheduling, or judging it.
3. Act (below), then report by state: published / scheduled / awaiting the
   client's approval — never "done" for content that is still queued.

## Creating and editing

- `spryxa_start_content_generation` — new drafts. Give it the goal and platform;
  platform formats (aspect ratios, caption norms) are the backend's job, not
  yours to hand-tune.
- `spryxa_update_content_item` — revisions. Edit the draft; don't regenerate over
  small wording changes (regeneration costs credits and loses the client's
  edits).

## Scheduling and publishing

- One post: `spryxa_schedule_content_items` with one item (time in the
  CLIENT's timezone — confirm it if unknown).
- A cadence ("3 posts a week for the launch"): `spryxa_schedule_content_items`
  with every item — one call, not N schedule calls. It returns each item's
  content_item_id; report them.
- Immediate publish: `spryxa_publish_content_item` — confirmation-gated, and the
  gate is the feature: summarize what/where before confirming.

## Measuring

- `spryxa_list_site_analyses` — social performance rollups.
- `spryxa_get_email_audience` — who's engaging.
- Tie numbers back to the client's goal (the mission KPI if one exists —
  `spryxa_get_kpi_ledger`), not vanity totals.

## Judgment

- Voice edits beat regeneration; a client complaint about tone is feedback
  for `spryxa_update_content_item`, not a reason to re-generate the calendar.
- Don't schedule into a platform whose connection is down — check the queue's
  failure states or `spryxa_list_platform_connections` first.
- Approval-pending content belongs to the client; nudge, never bypass.
- Compliance-gated verticals (e.g. healthcare) have publication gates on the
  backend — a blocked publish with a compliance reason is final until a human
  clears it.

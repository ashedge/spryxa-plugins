---
name: running-spryxa-search
description: Runs search work in Spryxa — keyword research, rank tracking, competitor and backlink analysis, page speed, and AI-assistant visibility. Use when a client asks what to write about, where they rank, why traffic moved, how they compare to a competitor, who links to a site, why a page is slow, or whether AI assistants recommend them.
---

# Running Spryxa Search

Search data is paid, per request, from a third party. Two habits follow from
that and they are the whole skill: **read what is already stored before you buy
anything new**, and **never turn missing data into a number**.

## Read the free surfaces first

These never call the provider and cost nothing:

- `spryxa_list_seo_saved_keywords` — what the team already decided to target.
- `spryxa_list_seo_rank_trackers` / `spryxa_get_seo_rank_tracker` — recorded positions.
- `spryxa_run_seo_page_speed_test` with `history: true` — past measurements.
- `spryxa_get_seo_data_usage` — what this project has spent so far.

Before a fresh lookup, tell the user which query, URL or domain goes to
the external provider. Check that the user authorized this scope and spend.
A read can incur provider costs even when its Spryxa credit cost is zero.
Do not include credentials or private customer data in queries.

## Choosing a keyword

`spryxa_list_seo_keyword_ideas` has three modes and picking wrong wastes the call:

| Question | Mode |
|---|---|
| "What else is in this space?" | `ideas` — broad, takes many seeds |
| "What's the cluster around this topic?" | `related` — one seed, walks the graph |
| "What exact question should this page answer?" | `suggestions` — one seed, long tail |

Filter with `min_search_volume` and `max_difficulty` in the same call rather
than fetching everything and eyeballing it. Keep the winners with
`spryxa_update_seo_keyword_list` — an unsaved expansion has to be paid for again.

To check keywords you already have, use `spryxa_get_seo_keyword_metrics`, not a
fresh expansion.

## Tracking rank

`spryxa_create_seo_rank_tracker` is the only thing here that keeps spending after
you stop looking at it: every keyword is one billed request on every run. Before
creating one, say the arithmetic out loud — 50 keywords daily is ~1,500 requests
a month. Prefer weekly unless the client is mid-launch.

Read results with `spryxa_get_seo_rank_tracker`. Three fields carry the meaning:

- `current` is `null` when the keyword is outside the crawled depth. That is
  **"not in the top N"**, not position 101. Say it that way.
- `movement` distinguishes `entered` and `lost` from `improved` / `declined`.
  A keyword that dropped out of the results did not "decline by 12".
- `averagePosition` covers ranking keywords only. If it improved while
  `lost` went up, the average improved *because* a keyword disappeared — call
  that out rather than reporting the average as good news.

## Explaining a change

Traffic moved, and the client wants to know why. In order:

1. `spryxa_get_seo_rank_tracker` — did positions actually move, or is this
   seasonality on flat rankings?
2. `spryxa_get_seo_serp` on the affected keyword — an AI overview or featured
   snippet appearing above you changes clicks without changing position.
3. `spryxa_run_seo_page_speed_test` on the landing page — a regression here loses
   conversions on unchanged traffic.
4. `spryxa_get_seo_backlink_profile` with `view: "history"` — a flat backlink total
   can hide heavy churn; net velocity is where a lost-links story shows up.

## Sizing a competitor

`spryxa_get_seo_domain_overview` works on any public domain — point it at the
competitor, not the client. `overview` for size, `keywords` for what they win,
`pages` for which of their pages to beat, `competitors` for who else is in the
race. Then `spryxa_get_seo_backlink_profile` on their best page to see whether the
ranking is earned by links or by content you can outdo.

## AI visibility

`spryxa_get_seo_ai_visibility` measures mentions across many questions;
`spryxa_run_seo_ai_engine_query` runs one real buying question and shows whether the
client's domain is among the cited sources. The second one is what a client
believes, so lead with it and use the first for trend.

A brand the provider has never seen reports `null`, not `0`. Report that as
"no measured presence", never as "zero mentions" — one is an absence of data
and the other is a measurement.

## Judgment

- Everything is project-scoped so spend is attributable. Confirm the active
  project before a paid call, not after.
- An empty result is data. "No keywords matched that filter" is a finding;
  do not retry it three ways hoping for rows.
- If a call reports the search provider is not configured, that is an operator
  task (a `DATAFORSEO_API_KEY`), not something to work around.
- Never present an estimate as a measurement. Estimated traffic is a model,
  positions are observations, and clients act very differently on each.

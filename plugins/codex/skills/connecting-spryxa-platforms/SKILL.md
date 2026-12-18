---
name: connecting-spryxa-platforms
description: Manages a client's social and third-party platform connections in Spryxa — audit what is connected, link new accounts via OAuth, verify, repair expired connections, and disconnect. Use when a client asks to connect/disconnect LinkedIn, Instagram, Facebook, Twitter, Mailchimp, HubSpot, Google Ads, Klaviyo, or Reddit, when a tool fails with "Not connected", or when team readiness is blocked on a connector.
---

# Connecting Spryxa Platforms

Connections are the client's credentials — you broker OAuth links, you never
touch secrets. **Never ask for passwords, API keys, or tokens.** The user
approves every connection in their own browser.

## Audit first

`spryxa_list_platform_connections` (no arguments) — one call returns every
integration the ACTIVE PROJECT is connected to. A platform that is absent is
not connected for this project, even when another client in the same
organization has connected it — never report it as available. Start every
connection conversation here; never trial-call tools to discover connection
state.

## Connect a social, Search Console or ad account

Covers LinkedIn, Instagram, Facebook, Twitter, Google Search Console, and the
Google, Meta, LinkedIn and Reddit ad accounts.

1. `spryxa_connect_platform` with the platform → returns
   `authorization_url`, `connection_request_id` and a fallback
   `connection_page_url`.
2. Give the user the URL and tell them to approve in their browser.
3. After they say they've approved: `spryxa_get_platform_connection_status`
   with that `connection_request_id`. Check once per turn — OAuth takes as long as the human
   takes.
4. Confirm back the connected `account_name` so the user knows which account
   got linked.

## Connect another platform (Mailchimp, HubSpot, Klaviyo, GitHub…)

Same tool, but the link comes without a `connection_request_id`: verify with
`spryxa_list_platform_connections` after the user approves. Gmail and Constant
Contact email delivery connect only in Spryxa Settings; send the user there.

Reach for this flow reactively too: any tool error saying `Not connected: <platform>` means this flow, not a
retry.

## Repair

An expired connection stays listed in `spryxa_list_platform_connections` with
`status: "needs_reconnect"` (and `health: "expired"` under `connections`); a
revoked or unassigned one is absent. Either blocks the work that depends on it
(`TEAM_READINESS_BLOCKED`, publish failures). The repair is a fresh connect
flow for that platform — there is no token-refresh tool to hunt for.

## Disconnect

`spryxa_disconnect_platform` (confirmation-gated). Before
confirming, tell the user what stops working: scheduled posts to that
platform will fail, and teams whose readiness requires it will block.

## Judgment

- Connection state is per-project scope — confirm the active project before
  auditing or connecting (`spryxa_get_session` if unsure).
- One platform at a time: send one authorization URL, confirm it completed,
  then the next. Parallel OAuth links confuse users and expire.
- If OAuth never completes, the fix is on the user's side (wrong account,
  closed tab, denied consent) — re-send the same link once, then escalate to
  a human rather than generating links in a loop.

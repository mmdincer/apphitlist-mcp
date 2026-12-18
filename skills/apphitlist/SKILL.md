---
name: apphitlist
description: Research iOS App Store apps with the AppHitlist MCP server. Use when the user asks which new apps already make money, what earns the most in a category, which apps are climbing or entering the daily App Store charts, how hard a keyword is, where they rank, what competitors do, how much an app makes, how long an app's Meta ads have run, or what users complain about. Covers niche discovery, keyword research, rank tracking, competitor analysis, ad research, complaint-based opportunity finding and watchlist changes. Needs the AppHitlist MCP server connected.
---

# AppHitlist MCP

AppHitlist is an App Store research tool for indie developers. This skill tells you which of its 24 MCP tools to call for which question, how to chain them, which tools change the account, and how to read the results. Coverage is iOS only.

## Before you start

- The server is `apphitlist` (endpoint `https://apphitlist.com/api/mcp`). Send an API key as `Authorization: Bearer <key>` (the Cursor, VS Code, Codex and Claude Code setup is in the repository docs), or connect with OAuth. If its tools are not available, tell the user to connect it from https://apphitlist.com/dashboard/mcp. Never ask the user to paste a key into the chat and never write one into a file you create.
- A free key allows 20 tool calls per month. Plan the questions so each call counts, and say so when a task needs many calls.
- API keys are read-only unless the user created one with **Allow changes (write tools)**. OAuth tokens carry the scopes the consent screen showed. A write tool without the `mcp:write` scope returns `{"error": "write_scope_required"}` and changes nothing.
- Never call a write tool unless the user explicitly asked for that change. The write tools are `track_keyword`, `untrack_keyword`, `add_competitor`, `remove_competitor`, `follow_app`, `unfollow_app` and `set_alert_preferences`.

## Free vs Pro

| | Free key | Pro key |
|---|---|---|
| Revenue and downloads | Bands: `revenueRange` (for example `$10K–$25K`, `$1M+`) and `downloadsRange` (for example `5K–10K`) | One monthly figure: `latestRevenueUsd`, `latestDownloads` |
| Price, rating, rating count | Not returned | Returned by `find_top_earning_apps`, `search_apps`, `find_chart_movers`, `get_app`, `get_category_overview` and `get_competitor_analysis` |
| `get_app` extras | None | Price, currency, rating, in-app purchase flag, store URL, description, 30-day chart rank summary |
| Keyword, rank, competitor, report-complaint and ad tools | Return `{"error": "subscription_required", "upgradeUrl": ...}` (except the free showcase app's complaint themes, ads and screens) | Available |
| `follow_app` | Up to 3 apps with a write-enabled key | Unlimited with a write-enabled key |
| Limits | 20 calls a month | 60 calls a minute, no monthly cap |

How to behave:

- Free key: report bands as bands. Do not turn a band into a single number, a midpoint or a precise estimate. A `null` range means the app is below the lowest band, or the app shows no figure.
- Do not call a Pro-only tool on a free key to "try it": the call is spent and returns `subscription_required`. If the user needs it and you only know they are on a free key, say what the tool would give and that it needs Pro, or try once and report the result.
- Pro key: figures are single monthly numbers in USD (revenue) and counts (downloads). Say "monthly" every time.
- The `note` field in responses states that figures come from AppHitlist's own model. Present figures as AppHitlist figures, not as the developer's reported numbers.

## Which tool for which question

| User asks | Call |
|---|---|
| "What new apps are already earning?" "Any new hits in fitness?" | `find_new_winning_apps` (optional `category`, `limit`, `offset`) |
| "What earns the most in Finance?" "Biggest apps in a category" | `find_top_earning_apps` (optional `category`) |
| "What is climbing the charts this week?" "What just entered top grossing in the UK?" | `find_chart_movers` (`country`, `chart`, optional `category`, `date`, `days`) |
| "Find the app called X" or only a name or developer is known | `search_apps` (`query`) |
| "How much does X make?" "Tell me about this App Store link" | `get_app` (`app`: URL, numeric id or name) |
| "How is this whole category doing?" "Should I build in X?" | `get_category_overview` (`category`, optional `country`, `days`, `limit`) |
| "Read the latest new-winners report" | `get_new_winners_report` (optional `slug`, `fields`) |
| "How hard is the keyword X?" "What ranks for this term?" | `explore_keyword` (`term`, `country`, optional `limit`, `fields`), Pro |
| "What apps do I track?" "Which app is mine?" | `list_your_apps`, Pro |
| "Where does my app rank for its tracked keywords?" | `get_keyword_ranks` (`app`, optional `country`, `days`, `fields`), Pro |
| "How do I compare to my competitors?" "Which keywords do they rank for that I don't?" | `get_competitor_analysis` (`app`, optional `country`, `days`, `limit`, `fields`), Pro |
| "Which ads has X been running longest?" | `get_app_ads` (`app`), Pro |
| "Show the onboarding screens or paywall of X" | `get_app_screens` (`app`, optional `kind`), Pro |
| "Which apps have onboarding screens or paywalls?" | `find_screens` (`kind`: `onboarding` or `paywall`), Pro |
| "Which ads work in Food & Drink?" | `find_longest_running_ads` (optional `category`), Pro |
| "What do users hate about X?" | `get_app_complaints` (`app`), Pro |
| "What do users complain about in category Y?" "Pricing or billing complaints?" | `get_category_complaints` (`category`, optional `kind`), Pro |
| "Track this keyword for my app" | `track_keyword` (`app`, `term`, optional `country`), write + Pro |
| "Stop tracking that keyword" | `untrack_keyword` (`app`, `term`, optional `country`), write + Pro |
| "Add/remove this competitor for my app" | `add_competitor` / `remove_competitor` (`app`, `competitor`), write + Pro |
| "Follow / unfollow this app for alerts" | `follow_app` / `unfollow_app` (`app`), write |
| "Email me weekly / stop alert emails" | `set_alert_preferences` (`emailEnabled`, `frequency`), write + Pro |

Parameter facts, all verified against the tool schemas:

- `category` accepts a name ("Health & Fitness"), a short name ("fitness", "puzzle games") or a numeric genre id. On `category_not_found` the response lists valid names: pick one and retry.
- `app` accepts an App Store URL, a numeric id or a name. A name resolves to the top search match, so for common names run `search_apps` first and use the numeric id or URL. Personal tools need the app to be in Your Apps; otherwise they return `app_not_tracked` (use `list_your_apps` to see which apps are there).
- List tools take `limit` and `offset`; responses include `hasMore` (and `total` where known). Keep `limit` small on free keys.
- `fields`: `compact` (default) or `full`. `full` adds icon links and lookup time for `explore_keyword`; daily history for `get_keyword_ranks`; positioning map and recent activity for `get_competitor_analysis`; full section paragraphs for `get_new_winners_report`.
- `limit` ranges: 1–50 for `find_new_winning_apps`, `find_top_earning_apps`, `find_chart_movers` and the `get_competitor_analysis` gap limit; 1–10 for `search_apps`; 1–20 for the two ad tools; 1–24 for `get_app_screens`; 1–8 for `find_screens`; 1–30 for `get_category_complaints`; 1–20 for `explore_keyword`; 1–100 for `get_keyword_ranks`; 1–10 for `get_category_overview`.
- `find_chart_movers`: `chart` is `grossing` (default), `free` or `paid`; `country` is a two-letter code (default `us`, 36 supported); `days` is 1–28 (1 is day over day, 7 is week over week); `date` is `YYYY-MM-DD` in UTC, default latest.
- `find_new_winning_apps` leaves games out unless `category` is `Games`. If nothing matches, say so and offer another category, longer `days` or another country.
- `explore_keyword` supports 14 storefronts (us, gb, de, fr, ca, au, jp, kr, br, it, es, nl, mx, tw); an unsupported country returns `unsupported_country` with the list. Live lookups are cached for 24 hours.
- Category chart lists are not available everywhere: `us`, `gb`, `de` have grossing, free and paid; many mid-size countries have grossing and free; the rest only grossing. On `chart_not_available`, read the `hint` and retry with an overall list (no `category`) or another chart.

## Typical workflows

### Niche discovery (is there money in this space?)

1. `get_category_overview` for the category: new winners, top earners, this week's risers and new entries, and complaint themes on Pro. That is one call instead of four.
2. If the user only has a free key, `get_category_overview` still gives new winners, top earners and chart movers with ranges, plus a note that complaint themes need Pro.
3. Summarize: how many new winners, how crowded the top is, what kinds of apps rise, and which complaint theme repeats. Name specific apps with their `profileUrl`.

Cost: 1 call.

### Keyword research

1. `explore_keyword` for the exact term and country: popularity, difficulty, traffic, opportunity, top apps and related terms.
2. Use `fields: "full"` when you also want icon links or the full related list.
3. If the user wants to track the term, call `track_keyword` with their app, the normalized term and country (needs write + Pro).
4. Do not invent search volume: the tool reports a popularity score and a source (`apple_ads` or derived from search suggestions), not a monthly search count.

### Your app's keyword ranks

1. `list_your_apps` to find which app the user means (or accept their numeric id).
2. `get_keyword_ranks` for the app, optionally filtered by `country` and `days`, with `fields: "full"` for daily history.
3. Report latest rank, best rank and change (positive means climbed). `rank: null` means the app was outside the top 200 on the latest check.

### Competitor analysis

1. `get_competitor_analysis` for the user's app. `fields: "full"` adds the positioning map and recent new versions and ads.
2. If the comparison table is only the user's app, they have not added competitors yet; offer `add_competitor` only if the user asks for a change.
3. For a competitor that is not in the user's list, use `get_app`, `find_top_earning_apps`, `get_app_ads` and `get_app_complaints`.

### Ad research (Pro)

1. `find_longest_running_ads` for the category, or `get_app_ads` for one app.
2. Sort by `daysRunning`. Long-running active ads usually mean the ad pays for itself, so they are the best creative to study. Report `format`, `cta`, `platforms`, the hook in `title` and `body`, and `copies` (how many variants).
3. Treat short-lived ads as tests, not signals. Do not claim an ad's spend or results: only its runtime is known.

### Complaints to opportunity (Pro)

1. `get_category_complaints` for the category. Run it again with `kind: "billing"` or `"price"` if the user cares about monetization.
2. For the top two or three apps in the category (from `find_top_earning_apps`), `get_app_complaints` to see whether the category themes show up in the leaders.
3. Turn themes into opportunities: a theme with high `reviewCount` across many apps (see `exampleApps`) is a gap in the category. Pair it with step 1 of niche discovery: a gap in a category where new apps already earn is the strongest finding.

### Reports

`get_new_winners_report` returns the latest published report (or one by slug). `fields: "compact"` gives the lead and section headings; use `fields: "full"` for every paragraph. Share the `url`.

### Watchlist and alerts (write)

- `follow_app` adds an app to the watchlist; `unfollow_app` removes it. Free accounts can follow up to 3 apps (`save_limit` when full); Pro is unlimited.
- `set_alert_preferences` turns alert emails on or off and picks `daily` or `weekly`.
- Tell the user what changed and what will happen next (email alerts follow the watchlist; keyword ranks update once a day).

### Daily or weekly watch

`find_chart_movers` for the user's country and category, `days: 1` for a daily check, `days: 7` for a weekly one. Report risers (`previousRank` to `rank`, `change`) and new entries separately, and check any unknown app with `get_app`.

## Reading the results

- `profileUrl` links to the AppHitlist profile of the app: include it so the user can click through.
- Bands are coarse by design. Compare apps by band, say "same band" instead of ranking inside a band, and never compute growth rates or per-user figures from bands.
- Revenue is monthly and in USD. It is a model figure, not an audited one. Round claims accordingly ("roughly", "in the $50K–$100K band").
- `releasedAt` matters for "new winners": an old app that rose in the charts is a different story from a six-month-old app at $10K.
- Chart `change` is places climbed between the two chart dates; `comparedWith` tells you which earlier day was used. If `warning` is set, repeat it to the user: for countries outside the core markets a new entry can simply be new to AppHitlist's catalog.
- Complaint `reviewCount` counts 1 and 2 star reviews that mention a theme, not all reviews. Say "of the low-star reviews analysed", not "users in general".
- `daysRunning` is how long the ad has been active; `copies` is the number of variants of it.
- An empty list is a result: say the filter matched nothing and offer a wider one (no category, longer `days`, another country).
- Tool errors are JSON objects with an `error` field. If an argument fails validation, the call is rejected before the tool runs and does not spend a call.

## Errors

| Response | What to do |
|---|---|
| HTTP 401 or tool unavailable | The key is missing, mistyped or revoked: tell the user to create a new key |
| Input validation error text | Fix the argument against the tool schema and retry; no call was spent |
| "used all 20 free calls" message | Monthly cap reached. Give the reset time from the message and stop calling tools |
| "Rate limit reached" message | Pro rate limit (60 per minute): wait until the time given |
| `subscription_required` | The tool needs Pro: report that instead of retrying |
| `write_scope_required` | The key/token has no write scope: tell the user to create a write-enabled key or reconnect OAuth; nothing changed |
| `app_not_found` | Use `search_apps` and pass the numeric id |
| `app_not_tracked` | Add the app under Your Apps first (`list_your_apps` shows the current list) |
| `category_not_found` | Retry with a name from the returned `categories` |
| `chart_not_available` | Read `hint` and `latestChartDate`; retry with another chart or without `category` |
| `limit_reached`, `save_limit`, `same_app`, `keyword_not_tracked` | Write constraint; explain the limit and ask before removing anything |
| `unsupported_country`, `apple_search_busy`, `keyword_unavailable` | Retry with a supported storefront or after the given wait |
| `report_not_found`, `reports_unavailable` | No published report for that slug; list the available reports |

## What AppHitlist does not give you

Do not promise or invent anything outside the tools: no Android data, no store listing or paywall screens, no session or retention data, no download or revenue time series, no developer contact details, no ad spend figures. Keyword tracking works for the user's own apps; writing is limited to tracking keywords, competitors, watchlist apps and alert preferences. If a user asks for something else, say the MCP server does not provide it.

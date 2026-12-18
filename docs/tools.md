# Tool reference

Twenty-four tools. All return JSON text. Most successful responses carry a `note` field. Arguments are validated against the schemas below; an argument that fails validation is rejected before the tool runs with the client's input validation error and does not spend a call. Named errors are JSON objects with an `error` field.

## Plans and scopes

| Field | Free account | Pro |
|---|---|---|
| `revenueRange` | A band such as `$10K–$25K` or `$1M+` (null below $10K) | not returned |
| `downloadsRange` | A band such as `5K–10K` or `1M+` (null below 1K) | not returned |
| `latestRevenueUsd` | not returned | Monthly revenue as one number, or null if the app shows none |
| `latestDownloads` | not returned | Monthly downloads as one number, or null |
| `price`, `rating`, `ratingCount` | not returned | returned by `find_top_earning_apps`, `search_apps`, `find_chart_movers`, `get_app`, `get_category_overview` and `get_competitor_analysis` |

Tools marked **Pro** return `{"error": "subscription_required", "upgradeUrl": "..."}` for a free key. The call still counts against the 20 monthly calls.

**Write tools** need the `mcp:write` scope: an API key created with write access, or an OAuth token granted `mcp:write`. Without it they return `{"error": "write_scope_required", "hint": "..."}` and change nothing. Write tools are registered with MCP annotations (`readOnlyHint: false`, `destructiveHint: true` for removals).

## Shared parameters

### `category`

A category name (`"Health & Fitness"`, `"Finance"`, `"Food & Drink"`), a short name (`"fitness"`, `"puzzle games"`) or a numeric genre id. If the name is unknown or ambiguous the tool returns `{"error": "category_not_found", "categories": [...]}` with names to retry.

Valid names: Business, Weather, Utilities, Travel, Sports, Social Networking, Reference, Productivity, Photo & Video, News, Navigation, Music, Lifestyle, Health & Fitness, Games, Finance, Entertainment, Education, Books, Medical, Magazines & Newspapers, Food & Drink, Shopping, Developer Tools, Graphics & Design, and the game genres Action, Adventure, Casual, Board, Card, Casino, Family, Puzzle, Racing, Role Playing, Simulation, Strategy, Trivia, Word.

### `app`

An App Store URL (`https://apps.apple.com/.../id123456789`), a numeric App Store id, or an app name (1 to 200 characters). A name resolves to the best search match. Unknown apps return `{"error": "app_not_found"}`.

### `country`

A two-letter storefront code such as `us`, `gb`, `de`, `jp` or `tr`. Chart tools support 36 countries; keyword lookup supports 14 storefronts: `us`, `gb`, `de`, `fr`, `ca`, `au`, `jp`, `kr`, `br`, `it`, `es`, `nl`, `mx`, `tw`.

### Pagination

List tools take `limit` and `offset` (0 to 1000). `offset` pages through the same ordering. Responses include `hasMore` and, where known, `total`. Tools with pagination: `find_new_winning_apps`, `find_top_earning_apps`, `find_chart_movers`, `find_longest_running_ads`, `get_category_complaints`, `search_apps`, `get_app_ads`, `get_app_screens`, `find_screens`, `list_your_apps`, `get_keyword_ranks` and the keyword gaps of `get_competitor_analysis`.

### `fields`

`explore_keyword`, `get_keyword_ranks`, `get_competitor_analysis` and `get_new_winners_report` take `fields`: `compact` (default) or `full`. See each tool for what `full` adds.

## Read tools

### `find_new_winning_apps`

Apps released in the last 6 months that already earn $10K or more a month, highest first. Without a category, games are left out; pass `Games` to include them.

| Parameter | Type | Notes |
|---|---|---|
| `category` | string, optional | See above |
| `limit` | integer 1–50, default 20 | |
| `offset` | integer 0–1000, default 0 | |

Returns `category`, `offset`, `hasMore`, `apps[]` with `id`, `name`, `publisher`, `category`, `releasedAt`, `profileUrl` and the revenue and download fields for your plan.

### `find_top_earning_apps`

Highest-earning apps by monthly revenue, in one category or across all.

| Parameter | Type | Notes |
|---|---|---|
| `category` | string, optional | |
| `limit` | integer 1–50, default 20 | |
| `offset` | integer 0–1000, default 0 | |

Same row shape as above, plus `total`. Pro also gets `price`, `rating`, `ratingCount`.

### `find_chart_movers`

Daily App Store chart movement: apps that climbed the most places and apps that entered the list since an earlier day.

| Parameter | Type | Notes |
|---|---|---|
| `country` | enum, default `us` | Two-letter code. 36 countries: us, gb, de, fr, ca, au, jp, kr, br, tr, es, it, mx, tw, nl, se, ch, sg, hk, ae, sa, no, dk, pl, ru, in, id, th, nz, ie, at, be, za, il, cl, co |
| `chart` | `grossing` \| `free` \| `paid`, default `grossing` | |
| `category` | string, optional | Leave out for the overall list |
| `date` | `YYYY-MM-DD`, optional | UTC. Default: latest day |
| `days` | integer 1–28, default 1 | Compare with the newest chart at least this many days earlier: 1 is day over day, 7 is week over week |
| `limit` | integer 1–50, default 20 | Applies to risers and new entries separately |
| `offset` | integer 0–1000, default 0 | Applies to each list separately |

Returns `chartDate`, `comparedWith`, `listSize`, `offset`, `risers[]` (`rank`, `previousRank`, `change`, app fields) and `newEntries[]` (`rank`, app fields). A `warning` appears when there is nothing to compare with, or when a new entry may only be new to AppHitlist's catalog.

Coverage: overall lists exist for every chart kind in every country. Category lists: us, gb and de have grossing, free and paid; fr, ca, au, jp, kr, br, tr, es, it, mx, tw, nl, se, ch and sg have grossing and free; the other countries have grossing only. Raw daily lists are kept for 35 to 60 days. An unavailable chart returns `{"error": "chart_not_available", ..., "latestChartDate", "hint"}`.

### `search_apps`

Search by app or developer name.

| Parameter | Type | Notes |
|---|---|---|
| `query` | string 2–80 | Required |
| `limit` | integer 1–10, default 5 | |
| `offset` | integer 0–1000, default 0 | |

Returns `offset`, `hasMore`, `apps[]` with the same fields as above (Pro also gets `price`, `rating`, `ratingCount`). Free keys see the showcase app's monthly figure in full.

### `get_app`

One app. Free: base fields and revenue and download ranges. Pro adds `price`, `currency`, `rating`, `ratingCount`, `hasInAppPurchases`, `storeUrl`, the first 500 characters of the description and `rankSummary` (best and latest chart rank per chart over the last 30 days).

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Required |

### `get_category_overview`

One-call category snapshot.

| Parameter | Type | Notes |
|---|---|---|
| `category` | string | Required |
| `country` | two-letter chart country, default `us` | Chart movers section |
| `days` | integer 1–28, default 7 | Chart comparison window |
| `limit` | integer 1–10, default 5 | Rows per section |

Returns `newWinners[]`, `topEarners[]`, `chartMovers` (`available`, `chartDate`, `comparedWith`, `risers[]`, `newEntries[]`, warnings, or `available: false` with `latestChartDate` and `hint`) and, for subscribers, `complaints` (`appsAnalyzed`, `themes[]`). Free keys get a `complaintThemesNote` instead of complaint themes and ranges for revenue and downloads.

### `get_new_winners_report`

The latest published new-winners report, or one by slug.

| Parameter | Type | Notes |
|---|---|---|
| `slug` | string, optional | Leave out for the latest report |
| `fields` | `compact` \| `full`, default `compact` | compact: lead (first 2 paragraphs) and section headings; full: all lead paragraphs and section paragraphs |

Returns `report` (`slug`, `title`, `asOf`, `description`, `url`, `lead[]`, `sections[]`) and `reports[]` (available slugs, titles, dates, links). An unknown slug returns `{"error": "report_not_found", "reports": [...]}`; no reports returns `"reports_unavailable"`.

### `find_longest_running_ads` (Pro)

Active Meta (Facebook and Instagram) ads that have been running the longest. Long-running ads usually mean the ad pays for itself.

| Parameter | Type | Notes |
|---|---|---|
| `category` | string, optional | |
| `limit` | integer 1–20, default 10 | |
| `offset` | integer 0–1000, default 0 | |

Returns `offset`, `hasMore`, `ads[]` with `app` (`id`, `name`, `category`, `profileUrl`), `title`, `body`, `format`, `cta`, `linkUrl`, `platforms`, `startedAt`, `daysRunning`, `copies`, longest running first.

### `get_app_ads` (Pro)

Active Meta ads for one app, longest running first.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Required |
| `limit` | integer 1–20, default 10 | |
| `offset` | integer 0–1000, default 0 | Applied to the longest-running list |

Returns `appId`, `offset`, `totalAds` and `ads[]` (`title`, `body`, `format`, `cta`, `linkUrl`, `platforms`, `startedAt`, `endedAt`, `daysRunning`, `copies`).

### `get_app_screens` (Pro)

Onboarding screens and paywalls for one app, in flow order. A free key can call this for the showcase app.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Required |
| `kind` | `onboarding` \| `paywall`, optional | Leave out for both |
| `limit` | integer 1–24, default 12 | |
| `offset` | integer 0–1000, default 0 | |

Returns `appId`, `kind`, `offset`, `total`, `hasMore` and `screens[]` (`kind`, `position`, `title`, `imageUrl`).

### `find_screens` (Pro)

Browse onboarding screens or paywall screens across apps. Each row is one app with its screens in flow order. A row returns the first screens of that flow; `screenCount` can be higher, and `get_app_screens` pages through the rest.

| Parameter | Type | Notes |
|---|---|---|
| `kind` | `onboarding` \| `paywall` | Required |
| `limit` | integer 1–8, default 4 | Apps per page |
| `offset` | integer 0–1000, default 0 | |

Returns `kind`, `offset`, `total`, `screenTotal`, `hasMore` and `apps[]` with `id`, `name`, `publisher`, `category`, `profileUrl`, `latestRevenueUsd`, `latestDownloads`, `rating`, `ratingCount`, `screenCount` and `screens[]` (`kind`, `position`, `title`, `imageUrl`).

### `get_category_complaints` (Pro)

The most common complaint topics from 1 and 2 star reviews across all apps in one category. Each topic shows how many reviews and apps mention it, with example apps.

| Parameter | Type | Notes |
|---|---|---|
| `category` | string | Required |
| `kind` | `product` \| `billing` \| `price`, optional | Only complaints of that kind |
| `limit` | integer 1–30, default 15 | |
| `offset` | integer 0–1000, default 0 | |

Returns `offset`, `hasMore`, `appsAnalyzed` and `themes[]` (`theme`, `kind`, `reviewCount`, `appCount`, `exampleApps[]`).

### `get_app_complaints` (Pro)

Top complaint themes from one app's 1 and 2 star reviews. The free showcase app is available to free keys.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Required |

Returns up to 10 `themes[]` with `theme`, `summary`, `kind` and `reviewCount`.

### `explore_keyword` (Pro)

Keyword research for one App Store search term in a supported storefront.

| Parameter | Type | Notes |
|---|---|---|
| `term` | string 2–60 | Required |
| `country` | two-letter storefront, default `us` | One of the 14 keyword storefronts |
| `limit` | integer 1–20, default 10 | Top apps and related terms |
| `fields` | `compact` \| `full`, default `compact` | full adds icon links and `lookedUpAt` |

Returns `term`, `country`, `popularity` (Apple Ads score or derived from search suggestions), `popularitySource` (`apple_ads` or `estimate` value from search suggestions), `difficulty`, `appsCount`, `trafficScore`, `opportunity`, `topApps[]` (`rank`, `appId`, `name`, `publisher`, `rating`, `ratingCount`, `inDb`, and for catalog apps `profileUrl` plus the revenue and download fields for your plan) and `related[]`. Live lookups are cached for 24 hours. Unsupported countries return `{"error": "unsupported_country", "countries": [...]}`; Apple busy returns `apple_search_busy` with `retryAfterSeconds`; unavailable lookup returns `keyword_unavailable`.

### `list_your_apps` (Pro)

Apps in your Your Apps list, so an assistant can find the right app before checking ranks or competitors.

| Parameter | Type | Notes |
|---|---|---|
| `limit` | integer 1–50, default 20 | |
| `offset` | integer 0–1000, default 0 | |

Returns `total`, `offset`, `hasMore`, `limitPerAccount` and `apps[]` (`id`, `name`, `publisher`, `category`, `profileUrl`, `country`, `keywordCount`, `addedAt`, `sync`).

### `get_keyword_ranks` (Pro)

Latest App Store search rank for the tracked keywords of one of your apps.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Your app (URL, id or name); must be under Your Apps |
| `country` | two-letter code, optional | Leave out for every tracked storefront |
| `days` | integer 7–90, default 30 | Window for best rank, change and history |
| `limit` | integer 1–100, default 50 | |
| `offset` | integer 0–1000, default 0 | |
| `fields` | `compact` \| `full`, default `compact` | full adds `history[]` (`date`, `rank`) |

Returns `app`, `country`, `days`, `total`, `offset`, `hasMore` and `keywords[]` (`term`, `country`, `rank`, `observedOn`, `previousRank`, `bestRank`, `change` where positive means climbed and negative means fell). `rank` is null when the app was outside the top 200. An app not in Your Apps returns `app_not_tracked`.

### `get_competitor_analysis` (Pro)

Compare one of your apps with its tracked competitors.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Your app (URL, id or name); must be under Your Apps |
| `country` | two-letter code, optional | Storefront for keyword gaps; defaults to your app's storefront |
| `days` | integer 1–180, default 30 | Window for recent activity |
| `limit` | integer 1–50, default 20 | Keyword gaps to return |
| `offset` | integer 0–1000, default 0 | Keyword gaps offset |
| `fields` | `compact` \| `full`, default `compact` | full adds `positioning[]` and `recentActivity[]` |

Returns `app`, `country`, `competitors[]` (`id`, `name`, `publisher`, `category`, `isBase`, `profileUrl`, `activeAds`, figures, and Pro price/rating fields), `keywordGaps` (`offset`, `hasMore`, `items[]` with `term`, `popularity`, `baseRank`, `competitors[]` with `appId`, `name`, `rank`), and in full mode `positioning[]` (rating count vs rating, size = revenue) and `recentActivity[]` (`new_version` and `new_ad` events). An app not in Your Apps returns `app_not_tracked`.

## Write tools

Write tools change your account and need the `mcp:write` scope. Without it they return `write_scope_required`. Unless noted they also need Pro.

### `track_keyword` (Pro, write)

Add a keyword to the keyword tracking of one of your apps.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Your app (URL, id or name) |
| `term` | string 2–100 | Keyword to track (normalized to lowercase) |
| `country` | two-letter code, default `us` | |

Returns `ok`, `id`, `appId`, `term`, `country`, `alreadyTracked`, `trackedKeywords` and `limit`. Adding an already tracked term is idempotent. A full app (25 keywords) returns `limit_reached` with `scope: "keywords"`; an app not in Your Apps returns `app_not_tracked`.

### `untrack_keyword` (Pro, write, destructive)

Stop tracking a keyword. Past ranks stay in history.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Your app (URL, id or name) |
| `term` | string 2–100 | Tracked keyword term |
| `country` | two-letter code, default `us` | |

Returns `ok`, `appId`, `term`, `country`, `trackedKeywords`, `limit`. An unknown term returns `keyword_not_tracked`.

### `add_competitor` (Pro, write)

Add a competitor app to one of your apps.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Your app (URL, id or name) |
| `competitor` | string | Competitor app (URL, id or name) |

Returns `ok`, `appId`, `competitor` (`id`, and `name` when resolved by name) and `limits` (`perBase` 10, `perUser` 50). Adding the app itself returns `same_app`; a full list returns `limit_reached` with `scope: "base"` or `"user"`; an already tracked competitor is idempotent.

### `remove_competitor` (Pro, write, destructive)

Remove a competitor app from one of your apps.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | Your app (URL, id or name) |
| `competitor` | string | Competitor app (URL, id or name) |

Returns `ok`, `appId`, `competitor` (`id`). Removing a competitor that is not tracked succeeds without error.

### `follow_app` (write)

Add an app to your watchlist so email alerts report its rank, ads and revenue changes. Free accounts can follow up to 3 apps; Pro has no limit.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | App to follow (URL, id or name) |

Returns `ok`, `appId`, `followed` (watchlist count) and, for free accounts, `limit`. At the free limit it returns `save_limit` with `limit` and `upgradeUrl`. Following an already followed app is idempotent.

### `unfollow_app` (write, destructive)

Remove an app from your watchlist.

| Parameter | Type | Notes |
|---|---|---|
| `app` | string | App to unfollow (URL, id or name) |

Returns `ok`, `appId`, `followed`.

### `set_alert_preferences` (Pro, write)

Turn email alerts for followed apps on or off and choose the daily or weekly digest. Supply at least one field.

| Parameter | Type | Notes |
|---|---|---|
| `emailEnabled` | boolean, optional | Send email alerts |
| `frequency` | `daily` \| `weekly`, optional | Digest frequency |

Returns `ok`, `emailEnabled`, `frequency`.

## Errors and limits

| Result | Meaning |
|---|---|
| HTTP 401 or tool unavailable | Missing, invalid or revoked key/token |
| Input validation error text | Argument failed the input schema; the tool did not run and no call was spent |
| "used all 20 free calls" message | Monthly free limit reached; resets at the start of the next UTC month |
| "Rate limit reached" message | More than 60 calls in a minute on Pro; retry after the time given |
| `subscription_required` | The tool needs Pro: report that instead of retrying |
| `write_scope_required` | The key or token lacks `mcp:write`; no change was made |
| `app_not_found` | Use `search_apps` and pass the numeric id |
| `app_not_tracked` | Add the app under Your Apps first; `list_your_apps` lists tracked apps |
| `app_not_found`, `category_not_found` | See above |
| `chart_not_available` | Read `hint` and `latestChartDate`; retry with another chart or without `category` |
| `limit_reached`, `save_limit`, `same_app`, `keyword_not_tracked` | Write tool constraints; see the tool sections |
| `unsupported_country`, `apple_search_busy`, `keyword_unavailable` | Keyword lookup errors; retry or use a supported storefront |
| `report_not_found`, `reports_unavailable` | Report lookup errors |

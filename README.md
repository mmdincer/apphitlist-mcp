# AppHitlist MCP

<a href="https://www.producthunt.com/posts/apphitlist-2?embed=true&utm_source=badge-featured&utm_medium=badge&utm_souce=badge-apphitlist-2" target="_blank" rel="noopener noreferrer"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1329625&theme=light" alt="AppHitlist - Find apps that already make money before you build | Product Hunt" width="250" height="54" /></a>

Connect Claude, Cursor, ChatGPT and other MCP clients to [AppHitlist](https://apphitlist.com/?utm_source=github&utm_medium=repo&utm_campaign=apphitlist-mcp&utm_content=readme-intro), an App Store research tool for indie developers. Ask your assistant which new apps already earn money, which apps are climbing the daily charts, how hard a keyword is, who your competitors rank against, how long an app's Meta ads have run, and what users complain about.

AppHitlist exposes a **remote MCP server** with 24 tools. There is nothing to install or run locally. This repository holds the setup guide, the tool reference, a prompt library and an agent skill. It is not the server source code.

- Endpoint: `https://apphitlist.com/api/mcp` (streamable HTTP)
- Auth: OAuth 2.1 (PKCE, dynamic client registration) or an API key as `Authorization: Bearer <key>` (the `x-api-key` header also works)
- REST API: `https://app.apphitlist.com/api/v1/tools` (same tools, keys and limits) and the `@apphitlist/cli` command-line client
- Registry name: `com.apphitlist/mcp` ([`server.json`](server.json))

## Quick start

1. Create a free AppHitlist account and an API key on the [MCP page](https://apphitlist.com/dashboard/mcp?utm_source=github&utm_medium=repo&utm_campaign=apphitlist-mcp&utm_content=readme-key). A key starts with `ahl_` and is shown once. You can have up to 5 active keys. Keys are read-only unless you tick **Allow changes (write tools)** when creating them.
2. Add the server to your client. Replace `YOUR_API_KEY` with your key.

**Claude Code**

```bash
claude mcp add --transport http apphitlist https://apphitlist.com/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

**Cursor** (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "apphitlist": {
      "url": "https://apphitlist.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Clients that support remote MCP OAuth can connect to the same URL without a key; the consent screen asks for read access and, when the client requests `mcp:write`, lists the write permission. Other clients (VS Code, Codex CLI, Claude Desktop, Claude and ChatGPT connectors) are in [docs/clients.md](docs/clients.md). Keep keys out of files you commit: use an environment variable where your client supports it.

3. Ask something: *"Find new winning apps in fitness."*

## Tools

| Tool | Use it for | Plan |
|---|---|---|
| `find_new_winning_apps` | Apps released in the last 6 months that already earn $10K or more a month | Free and Pro |
| `find_top_earning_apps` | Highest-earning apps, in one category or across all | Free and Pro |
| `find_chart_movers` | Daily chart risers and new entries, 36 App Store countries | Free and Pro |
| `search_apps` | Find an app or developer by name | Free and Pro |
| `get_app` | One app by App Store URL, id or name | Free and Pro |
| `get_category_overview` | One-call category snapshot: new winners, top earners, chart movers, complaints | Free and Pro |
| `get_new_winners_report` | Latest published new-winners report, or one by slug | Free and Pro |
| `find_longest_running_ads` | Active Meta ads that have run the longest | Pro |
| `get_app_ads` | Active Meta ads for one app | Pro |
| `get_app_screens` | Onboarding screens and paywalls for one app | Pro |
| `find_screens` | Browse onboarding screens or paywalls across apps | Pro |
| `get_category_complaints` | Common complaint topics from 1 and 2 star reviews in a category | Pro |
| `get_app_complaints` | Complaint themes for one app | Pro |
| `explore_keyword` | Keyword research: popularity, difficulty, traffic, opportunity, top apps, related terms | Pro |
| `list_your_apps` | Apps in Your Apps with keyword counts and links | Pro |
| `get_keyword_ranks` | Tracked keyword ranks for your app, with best rank, change and daily history | Pro |
| `get_competitor_analysis` | Comparison table, keyword gaps, positioning map and recent competitor activity | Pro |
| `track_keyword` | Add a keyword to your app's keyword tracking (write) | Pro + write |
| `untrack_keyword` | Stop tracking a keyword (write) | Pro + write |
| `add_competitor` | Add a competitor to one of your apps (write) | Pro + write |
| `remove_competitor` | Remove a competitor (write) | Pro + write |
| `follow_app` | Add an app to the watchlist for email alerts (write) | Free up to 3, Pro unlimited |
| `unfollow_app` | Remove an app from the watchlist (write) | Write |
| `set_alert_preferences` | Turn alert emails on or off and pick daily or weekly (write) | Pro + write |

Parameters, defaults, output shapes and errors are in [docs/tools.md](docs/tools.md). List tools take `limit` and `offset`; pagination responses include `hasMore`. `explore_keyword`, `get_keyword_ranks`, `get_competitor_analysis` and `get_new_winners_report` take `fields=compact|full`.

## Free and Pro

| | Free account | Pro |
|---|---|---|
| Calls | 20 tool calls per month | No monthly cap, 60 calls per minute |
| Revenue and downloads | Ranges (`revenueRange`, `downloadsRange`) | One monthly figure (`latestRevenueUsd`, `latestDownloads`), not a range |
| Price and ratings | Not included | Included in search, top earners, chart movers and app details |
| Ads, screens, paywalls, complaints, keyword, rank and competitor tools | Return `subscription_required` | Included |
| Write tools | Need a write-enabled key; `follow_app` works up to 3 apps | All write tools need a write-enabled key or OAuth `mcp:write` |

Revenue and download figures come from AppHitlist's own model. See the [pricing page](https://apphitlist.com/pricing?utm_source=github&utm_medium=repo&utm_campaign=apphitlist-mcp&utm_content=readme-pricing) for current plans.

## Scopes and write tools

| Scope | Grants |
|---|---|
| `mcp` | Read tools (and `follow_app` needs `mcp:write`; every write tool does) |
| `mcp:write` | Read tools plus `track_keyword`, `untrack_keyword`, `add_competitor`, `remove_competitor`, `follow_app`, `unfollow_app` and `set_alert_preferences` |

- API keys are read-only unless created with write access.
- OAuth tokens carry the scopes the consent page shows; read-only clients cannot escalate to `mcp:write`.
- Without the write scope a write tool returns `{"error":"write_scope_required","hint":"..."}` and makes no change.
- Write tools are registered with MCP annotations (`readOnlyHint: false`, `destructiveHint: true` for removals). Clients that ask for approval show the action before it runs.

## Agent skill and prompt library

[`skills/apphitlist/SKILL.md`](skills/apphitlist/SKILL.md) teaches an AI agent which tool to call for which question, how to chain them for niche discovery, keyword research, competitor analysis, ad research, complaint analysis and write actions, and how to read the output. Copy the `skills/apphitlist` folder into your agent's skills directory, for example `.claude/skills/` or `.cursor/skills/`.

Ready-made prompts are in [docs/prompts.md](docs/prompts.md).

## REST API and CLI

The same tools are served over plain HTTP at `https://app.apphitlist.com/api/v1/tools`:

```bash
curl https://app.apphitlist.com/api/v1/tools
curl -X POST https://app.apphitlist.com/api/v1/tools/find_new_winning_apps \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category":"fitness","limit":5}'
```

The request body is a JSON object of tool arguments; the response is the same JSON object the MCP tool returns. Limits and scopes match the MCP server. See [docs/api.md](docs/api.md) for status codes, the CLI package and examples.

## Install as a plugin

This repository is an [Agent Plugins](https://open-plugins.com/plugin-builders/specification) package: `plugin.json`, `mcp.json`, and the skill in `skills/apphitlist/`. Cursor Directory also reads [`.mcp.json`](.mcp.json). LobeHub reads [`lhm.plugin.json`](lhm.plugin.json).

The committed MCP entry is URL-only: `https://apphitlist.com/api/mcp`. It has no API key and no `Authorization` header. OAuth and API keys stay in the client, as in the quick start above.

```bash
npx skills add mmdincer/apphitlist-mcp
```

## Other

- Not the server code: the MCP server runs inside the AppHitlist app and its source is not published here.
- Issues with this guide: open an issue on this repository. Account or billing questions: use the contact page on [apphitlist.com](https://apphitlist.com/?utm_source=github&utm_medium=repo&utm_campaign=apphitlist-mcp&utm_content=readme-footer).
- License: [MIT](LICENSE) for the content of this repository. The AppHitlist service and its data are subject to the service terms on the site.

# REST API

The REST API serves the same tools as the MCP server, with the same API keys, OAuth tokens, scopes and call limits.

- Base URL: `https://app.apphitlist.com/api/v1`
- Auth: `Authorization: Bearer <API key or OAuth access token>`; `x-api-key: <API key>` also works for keys
- Response: the same JSON object the MCP tool returns

## List tools

```bash
curl https://app.apphitlist.com/api/v1/tools
```

Returns `tools[]` with `name`, `title`, `description`, `write` and `destructive`.

## Call a tool

`POST /api/v1/tools/<name>` with a JSON object of arguments:

```bash
curl -X POST https://app.apphitlist.com/api/v1/tools/find_new_winning_apps \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category":"fitness","limit":5}'
```

```bash
curl -X POST https://app.apphitlist.com/api/v1/tools/explore_keyword \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term":"habit tracker","country":"us","fields":"full"}'
```

Write tools need a write-enabled key or an OAuth token with `mcp:write`:

```bash
curl -X POST https://app.apphitlist.com/api/v1/tools/track_keyword \
  -H "Authorization: Bearer YOUR_WRITE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"app":"123456789","term":"habit tracker"}'
```

Tool names and arguments are in [docs/tools.md](tools.md).

## Status codes

| Status | Body | Meaning |
|---|---|---|
| 200 | Tool result | Success |
| 400 | `{"error":"invalid_input","issues":[...],"hint":"..."}` or another named error | Invalid arguments or a tool constraint |
| 401 | `{"error":"unauthorized",...}` | Missing, invalid or revoked key/token |
| 403 | `subscription_required`, `write_scope_required`, `save_limit` | Plan or scope does not allow the tool; no change was made |
| 404 | `tool_not_found` or a `*_not_found` / `app_not_tracked` error | Unknown tool or app |
| 422 | `chart_not_available`, `keyword_unavailable`, `unsupported_country` | Data not available for that country, chart or term |
| 429 | `monthly_limit`, `daily_limit`, `rate_limit` or `apple_search_busy` | Call limit hit; `resetAt` (or `retryAfterSeconds`) says when to retry |
| 500 | `internal_error` | Unexpected failure |

Call limits match the MCP server: 20 calls a month on a free account, 60 calls a minute on Pro. Invalid input is rejected before usage is counted.

## CLI

The `@apphitlist/cli` package wraps the same endpoint. Build it from the AppHitlist monorepo or install it where published:

```bash
export APPHITLIST_API_KEY=ahl_your_key
apphitlist tools
apphitlist find_new_winning_apps --category fitness --limit 5
apphitlist explore_keyword --term "habit tracker" --country us --fields full
apphitlist call track_keyword --app 123456789 --term "habit tracker"
```

Arguments are a JSON object or `--key value` flags (`true`, `false` and integers are parsed). `APPHITLIST_API_URL` overrides the API origin (default `https://app.apphitlist.com`). The command prints the JSON response and exits non-zero when the response carries an `error` field.

## OAuth

The REST API accepts the same OAuth access tokens as the MCP server (`Authorization: Bearer ahlo_at_...`). Discovery documents are served on the app origin: authorization server metadata at `/.well-known/oauth-authorization-server`, protected-resource metadata at `/.well-known/oauth-protected-resource/api/mcp`. Scopes: `mcp` (read) and `mcp:write` (read and change).

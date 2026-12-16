# Client setup

Endpoint: `https://apphitlist.com/api/mcp` (streamable HTTP). Send an API key as `Authorization: Bearer <key>` (or `x-api-key: <key>`). OAuth 2.1 is supported on the same URL for clients that open the browser consent flow (PKCE S256, dynamic client registration, refresh tokens). API keys are read-only unless created with write access; OAuth clients get write access only when the consent screen grants `mcp:write`.

Create a key on the [MCP page](https://apphitlist.com/dashboard/mcp?utm_source=github&utm_medium=repo&utm_campaign=apphitlist-mcp&utm_content=clients) (free account). Every example uses the placeholder `YOUR_API_KEY`. Never commit a real key.

## Claude Code

```bash
claude mcp add --transport http apphitlist https://apphitlist.com/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

## Cursor

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "apphitlist": {
      "url": "https://apphitlist.com/api/mcp",
      "headers": { "Authorization": "Bearer ${env:APPHITLIST_API_KEY}" }
    }
  }
}
```

Set `APPHITLIST_API_KEY` in your shell environment, or put the key in the header directly if the file stays out of version control. Restart Cursor after changing environment variables.

## VS Code

`.vscode/mcp.json`. The `inputs` entry makes VS Code ask for the key once and store it, so the file has no secret:

```json
{
  "inputs": [
    { "type": "promptString", "id": "apphitlist-key", "description": "AppHitlist API key", "password": true }
  ],
  "servers": {
    "apphitlist": {
      "type": "http",
      "url": "https://apphitlist.com/api/mcp",
      "headers": { "Authorization": "Bearer ${input:apphitlist-key}" }
    }
  }
}
```

## Codex CLI

`~/.codex/config.toml`:

```toml
[mcp_servers.apphitlist]
url = "https://apphitlist.com/api/mcp"
bearer_token_env_var = "APPHITLIST_API_KEY"
```

Export `APPHITLIST_API_KEY` before starting Codex.

## Claude Desktop

Claude Desktop's config file starts local (stdio) servers, so bridge the remote server with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote). In `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "apphitlist": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://apphitlist.com/api/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": { "AUTH_HEADER": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Claude and ChatGPT connectors (OAuth)

Clients that support remote MCP connectors with OAuth can add the server URL directly without an API key. Enter `https://apphitlist.com/api/mcp`, sign in to AppHitlist, and review the consent screen:

- Read permission (`mcp`): the same App Store data your account can see.
- Write permission (`mcp:write`): only when the client asks for it; lets the agent track keywords, add or remove competitors, follow or unfollow apps and update alert preferences.

The consent screen lists the write permission separately. You can cancel there and nothing is granted. MCP clients that ask for approval show each write tool call before it runs; you can also decline there.

## Other clients

Any MCP client that supports streamable HTTP and either bearer headers or OAuth works. Point it at the endpoint above. Gateways that cannot set `Authorization` can send `x-api-key: YOUR_API_KEY`.

Write tools need a key created with **Allow changes (write tools)** on the MCP page. Read-only keys return `{"error": "write_scope_required"}` for those tools and change nothing.

## Check it works

Ask: *"Find new winning apps in fitness."* The first call also confirms the key. A `401` means the key is missing, mistyped or revoked: create a new one.

## Limits

20 tool calls per month on a free account, 60 calls per minute on Pro. When a limit is hit the tool returns a message with the reset time instead of data. Invalid arguments are rejected before the tool runs and do not spend a call.

# Client configuration

Server URL: `https://mcp.qelka.com/mcp` (Streamable HTTP). Every request carries your API key in the `Authorization` header as `Bearer <key>`.

Replace `sk_live_your_key` below with a key from the dashboard (create a free account at https://qelka.com/signup). A `sk_test_` key returns simulated answers and spends no credits.

## Claude Code

```sh
claude mcp add --transport http qelka https://mcp.qelka.com/mcp \
  --header "Authorization: Bearer sk_live_your_key"
```

Check it with `claude mcp list`.

## Claude Desktop

Claude Desktop starts local servers from `claude_desktop_config.json` (Settings > Developer > Edit Config). The `mcp-remote` bridge connects it to the remote server and adds the header:

```json
{
  "mcpServers": {
    "qelka": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.qelka.com/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer sk_live_your_key" }
    }
  }
}
```

The header value goes through an environment variable because some systems split arguments on spaces. Node.js must be installed for `npx`. Restart Claude Desktop after saving.

## Cursor

In `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "qelka": {
      "url": "https://mcp.qelka.com/mcp",
      "headers": { "Authorization": "Bearer sk_live_your_key" }
    }
  }
}
```

## Other clients

Any client that supports remote Streamable HTTP servers with custom headers works with the same URL and header. Clients that only support local (stdio) servers can use the `mcp-remote` command shown for Claude Desktop.

OAuth is not supported yet.

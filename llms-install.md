# Installing the Family Trees MCP server

This is a hosted remote MCP server. There is nothing to clone, build or run, and no API key.

- URL: `https://familytreesapp.com/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 in the browser (dynamic client registration, PKCE). The user signs in to Family Trees and picks one tree.

## Cline

```json
{
  "mcpServers": {
    "family-trees": { "type": "streamableHttp", "url": "https://familytreesapp.com/mcp", "disabled": false, "autoApprove": [] }
  }
}
```

If the client can't sign in to remote servers, use the `mcp-remote` bridge, which opens the browser for you:

```json
{
  "mcpServers": {
    "family-trees": { "command": "npx", "args": ["-y", "mcp-remote", "https://familytreesapp.com/mcp"] }
  }
}
```

## Check it works

Call `get_family` with `{}`. It should return the people in the tree the user picked.

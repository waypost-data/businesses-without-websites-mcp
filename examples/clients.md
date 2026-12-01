# Connecting Businesses Without Websites to MCP clients

Server URL:

```
https://mcp.apify.com/?tools=waypost-data/businesses-without-websites
```

Sign in to Apify when your client asks (OAuth), or send `Authorization: Bearer <APIFY_TOKEN>`.

## Claude (claude.ai, Claude Desktop)
Settings → Connectors → Add custom connector → paste the URL.

## Claude Code
```bash
claude mcp add --transport http no-website-leads "https://mcp.apify.com/?tools=waypost-data/businesses-without-websites"
```

## Cursor: `~/.cursor/mcp.json`
```json
{ "mcpServers": { "no-website-leads": { "url": "https://mcp.apify.com/?tools=waypost-data/businesses-without-websites" } } }
```

## VS Code: `.vscode/mcp.json`
```json
{ "servers": { "no-website-leads": { "type": "http", "url": "https://mcp.apify.com/?tools=waypost-data/businesses-without-websites" } } }
```

## With an API token instead of sign-in (any client that supports headers)
```json
{
  "mcpServers": {
    "no-website-leads": {
      "url": "https://mcp.apify.com/?tools=waypost-data/businesses-without-websites",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```
Get a token in Apify Console → Settings → API & Integrations. Keep it secret.

## Clients that only run local (stdio) servers
Use the `mcp-remote` bridge:
```json
{ "mcpServers": { "no-website-leads": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.apify.com/?tools=waypost-data/businesses-without-websites"] } } }
```

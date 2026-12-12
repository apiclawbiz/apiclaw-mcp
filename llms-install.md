# Install APIClaw MCP

APIClaw is a hosted remote MCP server — nothing to install or run locally.
Add this server to the MCP client config, replacing the placeholder with the user's APIClaw API key from https://apiclaw.biz:

```json
{ "mcpServers": { "apiclaw": { "url": "https://apiclaw.biz/mcp", "headers": { "Authorization": "Bearer YOUR_APICLAW_API_KEY" } } } }
```

The server can list available models, check request quota, and issue chat completions through the flat-rate gateway.

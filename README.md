# APIClaw MCP Server

[![APIClaw MCP connector](https://glama.ai/mcp/connectors/io.github.apiclawbiz/apiclaw/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.apiclawbiz/apiclaw)

Registries: [Official Registry `io.github.apiclawbiz/apiclaw`](https://registry.modelcontextprotocol.io/v0/servers?search=apiclawbiz%2Fapiclaw) · [MCPHub](https://www.mcphub.app/registry/apiclawbiz/apiclaw-mcp) · [Glama](https://glama.ai/mcp/connectors/io.github.apiclawbiz/apiclaw)

Hosted MCP (Model Context Protocol) server for [APIClaw](https://apiclaw.biz), the flat-rate OpenAI-compatible AI API gateway: one key for 33 AI coding models (Claude Fable 5, Opus 5.5, Sonnet 5, GPT-6 Sol, GPT-6.2 Sol, GLM, Kimi, Qwen, DeepSeek, MiniMax), priced per request (by requests per day) instead of per token. Plans $19-$129/month, 500-8,000 requests/day, free 50-request trial (no card). A flat-rate alternative to per-token billing for Claude Code, Cursor, Codex and other coding agents.

## Endpoint
- URL: `https://apiclaw.biz/mcp`
- Transport: Streamable HTTP (hosted, remote — nothing to install)
- Auth: Bearer API key header (your APIClaw API key)
- Official MCP Registry: `io.github.apiclawbiz/apiclaw`

The server can list available models, check your request quota, and issue chat completions through the gateway.

## Connect
Claude Code: `claude mcp add --transport http apiclaw https://apiclaw.biz/mcp --header "Authorization: Bearer YOUR_APICLAW_API_KEY"`
Cursor / Claude Desktop / VS Code: add an mcpServers entry named apiclaw with url https://apiclaw.biz/mcp and an Authorization Bearer header with your APIClaw API key.

## Links
- Website: https://apiclaw.biz
- MCPHub: https://www.mcphub.app/registry/apiclawbiz/apiclaw-mcp
- Glama: https://glama.ai/mcp/connectors/io.github.apiclawbiz/apiclaw
- Sister product: [JenVid](https://jenvid.com) AI image/video studio, MCP at https://jenvid.com/mcp (docs: https://jenvid.com/docs/mcp)

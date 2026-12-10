# APIClaw MCP Server

Hosted MCP (Model Context Protocol) server for [APIClaw](https://apiclaw.biz), the flat-rate OpenAI-compatible AI API gateway: one key for Claude, GPT, Gemini, DeepSeek, Qwen, Kimi, GLM and 100+ models, priced by requests per day instead of per token. Plans $19–$129/month, 500–8,000 requests/day, free 50-request trial.

## Endpoint

- URL: `https://apiclaw.biz/mcp`
- Transport: Streamable HTTP (hosted, remote — nothing to install)
- Auth: APIClaw API key

Connect it from any MCP client that supports remote servers (Claude, Codex, Cursor and others) by adding the endpoint URL above with your APIClaw key. The server can list available models, check your request quota, and issue chat completions through the gateway.

Also published on the Official MCP Registry as `io.github.apiclawbiz/apiclaw`.

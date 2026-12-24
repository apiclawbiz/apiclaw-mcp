---
name: apiclaw
description: Use when user wants to call or compare 100+ AI models via one OpenAI-compatible gateway, or check quota/status. NOT for billing changes.
---
Connect MCP https://apiclaw.biz/mcp with Bearer API key. List models, choose by task, issue completion or report quota. Free trial 50 requests, no card. https://apiclaw.biz

# APIClaw

APIClaw is a hosted MCP server and OpenAI-compatible gateway for 100+ models (Claude, GPT, Gemini, DeepSeek, Qwen, Kimi, GLM and others) behind one API key, billed flat-rate per request instead of per token. Use this skill to discover which models are currently available, run a chat completion on a chosen model, compare answers from several models on the same prompt, or report the account's remaining quota and plan status.

## Setup

- Endpoint: `https://apiclaw.biz/mcp` (Streamable HTTP, hosted and remote — nothing to install).
- Auth: send the user's APIClaw API key as a Bearer token (`Authorization: Bearer YOUR_API_KEY`). Never print, log, or commit the key.
- No key yet: point the user to https://apiclaw.biz — the free trial is 50 requests with no card required. Do not create an account or change billing on the user's behalf.
- OpenAI-compatible REST alternative: base URL `https://apiclaw.biz/v1`, so existing OpenAI SDK code works by changing the base URL and key.

## Tools

- `list_models` — live catalog with model IDs, context windows, modalities, and the per-request price class. Always call this first instead of guessing model IDs from memory; the catalog changes as providers release models.
- `chat_completion` — run one completion. Required: `model` and `messages`. Optional: `temperature`, `max_tokens`, `system` prompt, and streaming where the client supports it.
- `get_quota` / account status — remaining requests for the current period, plan tier, and reset date.

## Workflow

1. Call `list_models` and filter by what the task needs: long context for large documents, vision models for image input, fast/cheap models for classification or extraction, frontier reasoning models for hard coding or analysis.
2. State the model you picked and why in one line before calling it, so the user can redirect you.
3. Issue the completion with the user's prompt unchanged in substance. Keep the system prompt short and task-specific.
4. Return the model's answer, naming the model that produced it. For comparisons, run the identical prompt on each model, then summarize where they agree, where they differ, and which answer best fits the user's criteria — do not silently merge them into one unattributed answer.
5. If the user asks about usage, call the quota/status tool and report remaining requests, plan, and reset date exactly as returned.

## Choosing a model

- Quick answers, summarization, translation, extraction: a fast small model is usually enough and preserves quota.
- Code generation, debugging, multi-step reasoning: prefer a frontier coding/reasoning model.
- Very long inputs: check the context window from `list_models` before sending; chunk or summarize if the input exceeds it.
- Images or screenshots: only send them to models the catalog marks as vision-capable.

## Errors and limits

- 401/403: the key is missing, malformed, or revoked — ask the user to check the key; do not retry with a guessed key.
- 429 or quota exhausted: report the quota status and reset date, and stop rather than retrying in a loop.
- Model not found: re-run `list_models`; the ID may have been renamed or retired, then retry once with the closest current equivalent and tell the user about the substitution.
- Timeouts on long generations: retry once, then offer a faster model.

## Guardrails

- Read-only for account matters: checking quota and status is fine; never upgrade, downgrade, cancel, or change payment details.
- Each completion consumes quota, so avoid speculative or duplicate calls, especially comparison runs across many models — confirm the model list first when more than three models are involved.
- Treat model output as unverified: flag uncertainty for factual, medical, legal, or financial content instead of presenting it as authoritative.

Docs: https://apiclaw.biz/docs/mcp · Pricing and trial: https://apiclaw.biz

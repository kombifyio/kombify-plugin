---
name: gateway-api
description: Use when calling kombify tools or the kombify REST API through the kombify Gateway, choosing between a kombify MCP tool and the kombify REST API, handling a Gateway error, rate limit (429), audience mismatch or structured refusal, or writing a retry-safe change with an idempotency key.
---

# Reach kombify APIs through the Gateway

Every kombify product (Cloud, Homelab Runtime, Paperwork, AI, kombify Vault, Supply Dock, kombify Me) sits behind the kombify Gateway at `api.kombify.io`. For an agent the Gateway's door is the MCP endpoint `https://api.kombify.io/mcp`, the `kombify` connector: each tool there is the agent's face of one product API route, with the same checks the kombify apps go through (account, plan, permission, quota).

## Choose the path

| Need | Use |
| --- | --- |
| Read or change something in the person's kombify account | The matching `kombify` MCP tool. Discover it with `tools/list`, or `find_tools` when it is listed; do not construct HTTP calls to kombify on the person's behalf. |
| A product area has no listed tool | Explain that the Gateway does not release it to external agents (the action is app-only), that the owner switched it off or paused external agents under Fleet > External agents in the kombify app, or that the account's plan does not include it. |
| The person writes their own script against the same tools | The token API door for external agents: `GET https://api.kombify.io/v1/agent-tools` lists the tools `/mcp` lists, `POST /v1/agent-tools/{name}/calls` runs one with the JSON arguments as body. The token the person's `/mcp` sign-in issued works there unchanged; a token for the API audience needs the `mcp:connect` scope (`insufficient_mcp_scope` without it). The same release, restrictions and approvals apply. Product REST routes stay closed to external tokens, so do not construct other HTTP calls to kombify. Never extract, copy or ask for tokens or keys. |
| Public status | `https://api.kombify.io/gateway/health` needs no sign-in. |

## Tool families

`homelab.*` homelab servers and stacks; `paperwork.*` mail, documents, lists; `cloud.*` account, domains, households, notifications, privacy requests; `wallet.*` kombify Vault references (never values); `supplydock.*` connectors and activations; `kombifyme.*` access to the person's kombify Me services; `speechkit.*` voice devices and preferences; `knowledge.*` documentation; `agent.*` the agent's own identity and inbox; `web.*`, `browserbase.*`, `agent-browser.*` web search and browsing; `connector_*` the owner's other connected connectors (`supply-dock`). `tools/list` decides what exists for this account; this list does not.

## Deliver a file

Use the Paperwork Documents Lobby for generated files and files an owner asks
you to hand off through Kombify. Discover the live upload, completion and download tools before
starting the transfer. Return the saved document's Lobby URL to the owner and
use a separate authorized share action for other recipients.

## Calling discipline

- **Arguments.** Use only parameters the tool's schema declares, and ids returned by an earlier result. Never invent an id, revision or parameter.
- **Idempotency.** Pass an `idempotency_key` (a fresh unique string per intended change) wherever the schema offers one. Reuse the same key only to repeat the same call after an owner decision or a lost answer.
- **Revisions.** A tool that takes `expected_inventory_revision`, `expected_etag` or a settings revision refuses when the state changed since the read. Read again and decide again; never force.
- **Rate limits.** A 429 carries `Retry-After` (seconds) and a body with `source: "gateway_throttle"` and `retry_after_ms`. Wait that long once, then retry; do not loop.
- **Refusals are answers.** `mcp_tool_not_public` (the tool is app-only for outside agents), `external_agent_denied` (the owner paused external agents or switched the client off), `external_agent_use_not_eligible` (the owner switched that ability off), `external_agent_owner_confirmation_pending` (a high-stakes case waits for the owner, see `cloud-agents`), `external_agent_one_shot_required` (the call could not be admitted on its own single-use authority; do not retry with changed arguments), missing entitlement or plan: relay the reason and its guidance. Retry unchanged only for a `503` marked retryable, such as `external_agent_authority_unavailable`, and only once after a short wait.
- **Results.** A queued change is not done. Read back the job, action card or new state before reporting success.

## Custom queries

`homelab.instant_monitor_query` runs one PromQL instant query against the metrics kombify collects from the person's server. Quote the single value it returns with its timestamp; do not paste raw series.

Answer in the person's language; report what ran, its evidence and anything refused.

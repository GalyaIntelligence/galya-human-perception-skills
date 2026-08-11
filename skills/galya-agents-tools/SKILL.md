---
name: galya-agents-tools
description: >-
  Wire LLM agents to Galya taste tools — galya_search, galya_rerank, galya_score,
  galya_ask, galya_explain, openAiFunctionTools, executeGalyaAgentTool. Use when giving
  OpenAI, Anthropic, or other agents taste-aware function calling via @galya/agents.
---

# Galya Agent Tools

Map `api.galya.io` routes to `galya_*` tools for LLM function calling.

## Install

```bash
npm install @galya/agents
```

Requires server secret key (`galya_wsk_…` or `galya_sk_…`). Publishable keys are not supported.

## Setup

```ts
import {
  GalyaApiClient,
  openAiFunctionTools,
  executeGalyaAgentTool,
} from "@galya/agents";

const api = new GalyaApiClient({
  apiKey: process.env.GALYA_API_KEY!,
  workspaceId: process.env.GALYA_WORKSPACE_ID,
});

const tools = openAiFunctionTools();
```

Pass `tools` to the LLM's `tools` parameter. Tool arguments use **snake_case** on the wire.

## Execute a tool

```ts
const result = await executeGalyaAgentTool(api, "galya_search", {
  relative_to_entity_id: "user_abc123",
  in_terms_of_entity_type: "content",
  query: "minimalist coastal interior",
});
```

## Tool index

| Tool | REST endpoint |
|------|---------------|
| `galya_index_content` | `POST /v1/index` |
| `galya_index_content_batch` | `POST /v1/index/batch` |
| `galya_search` | `POST /v1/search` |
| `galya_rerank` | `POST /v1/rerank` |
| `galya_score` | `POST /v1/score` |
| `galya_ask` | `POST /v1/ask` |
| `galya_explain` | `POST /v1/explain` |
| `galya_create_entity` | `POST /v1/entity` |
| `galya_compose_entity` | `POST /v1/entity/{id}/compose` |
| `galya_get_entity` | `GET /v1/entity` |
| `galya_delete_entity` | `DELETE /v1/entity` |
| `galya_register_entity_type` | `POST /v1/entity/type` |
| `galya_get_entity_type` | `GET /v1/entity/type` |
| `galya_list_clusters` | `GET /v1/clusters` |
| `galya_get_cluster` | `GET /v1/cluster` |

## Required arguments (search-style)

For `galya_search`, `galya_rerank`, `galya_score`, `galya_ask`, `galya_explain`:

- `relative_to_entity_id` (string)
- `in_terms_of_entity_type` (`content`, `user`, `brand`, …)
- `query` (string) — not used on rerank/score; use `candidates` (rerank) or `content` (score)

## Score one candidate

```ts
const scored = await executeGalyaAgentTool(api, "galya_score", {
  relative_to_entity_id: "user_abc123",
  in_terms_of_entity_type: "content",
  content: {
    url: "https://example.com/item/1",
    type: "text",
    content: "Coastal loft with warm wood.",
  },
});
// { entity_id, score } with score in [0, 1]
```

Prefer `galya_score` for numeric thresholds; prefer `galya_rerank` to order many candidates.

## LLM integration loop

```ts
import OpenAI from "openai"; // or any function-calling LLM SDK

const openai = new OpenAI();
const tools = openAiFunctionTools();

const response = await openai.chat.completions.create({
  model: "<your-llm>",
  messages: [{ role: "user", content: "Find coastal listings for user_abc123" }],
  tools,
});

for (const toolCall of response.choices[0].message.tool_calls ?? []) {
  const result = await executeGalyaAgentTool(
    api,
    toolCall.function.name,
    JSON.parse(toolCall.function.arguments),
  );
  // Feed result back to model as tool message
}
```

## Error handling

Throws `GalyaApiError` on HTTP failures with `status`, `code`, `message`.

## Prerequisites for taste tools

Index catalog content linked to the anchor entity before calling search, ask, or explain:

```ts
await executeGalyaAgentTool(api, "galya_create_entity", {
  entity_type: "user",
  id: "user_abc123",
  name: "Agent user",
});

await executeGalyaAgentTool(api, "galya_index_content", {
  content: { url: "https://example.com/item/1", type: "text", content: "Coastal loft." },
  entity_id: "user_abc123",
});
```

## Related skills

- [galya-agent-taste-loop](../galya-agent-taste-loop/SKILL.md) — end-to-end agent tutorial
- [galya-explain-ask](../galya-explain-ask/SKILL.md) — ask and explain patterns
- [galya-authentication](../galya-authentication/SKILL.md) — server keys only

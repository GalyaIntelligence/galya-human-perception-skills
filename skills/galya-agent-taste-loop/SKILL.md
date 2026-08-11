---
name: galya-agent-taste-loop
description: >-
  Build an LLM agent with Galya taste tools — provision workspace, index catalog,
  wire OpenAI or Anthropic with galya_search, galya_rerank, galya_score, galya_ask,
  galya_explain. Use when creating taste-aware AI agents with function calling and
  perception-grounded answers.
---

# Galya Agent Taste Loop

End-to-end LLM agent connected to Galya's taste graph via `galya_*` tools.

## Architecture

```
Admin (optional) → workspace + API key
  → index catalog (galya_index_content_batch)
  → user entity (galya_create_entity)
    → LLM with galya_search / galya_rerank / galya_score / galya_ask / galya_explain
    → grounded, taste-relative answers
```

## Environment

| Variable | Required | Purpose |
|----------|----------|---------|
| `GALYA_API_KEY` | Yes | Workspace secret for tools |
| `GALYA_WORKSPACE_ID` | If `galya_sk_…` | Workspace scope |
| `GALYA_ACCOUNT_SECRET` | If provisioning | Admin client |
| `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` | Yes | LLM runtime |

## Step 1: Provision workspace (optional)

```ts
import { GalyaAdminClient } from "@galya/admin";

const admin = new GalyaAdminClient({
  apiKey: process.env.GALYA_ACCOUNT_SECRET!,
});

const ws = await admin.createWorkspace({ name: "Agent workspace" });
// Store ws.workspace_api_key (galya_wsk_…) — shown once
```

See [galya-admin-provisioning](../galya-admin-provisioning/SKILL.md).

## Step 2: Index starter catalog

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

const catalog = [
  { url: "https://example.com/coastal", type: "text" as const, content: "Minimalist coastal loft." },
  { url: "https://example.com/neon", type: "text" as const, content: "Bold neon industrial loft." },
];

const user = await api.createEntity({
  type: "user",
  id: "agent_user_001",
  name: "Agent demo user",
  description: "Prefers calm, natural spaces.",
});
const userId = user.entity_id ?? user.id!;

for (const item of catalog) {
  await api.indexContent({
    content: item,
    entity_id: userId,
  });
}
```

## Step 3: Register tools

```ts
import { openAiFunctionTools, executeGalyaAgentTool } from "@galya/agents";

const tools = openAiFunctionTools();
// Includes: galya_search, galya_ask, galya_explain, galya_rerank, ...
```

## Step 4: Agent loop

```ts
import OpenAI from "openai"; // or any function-calling LLM SDK

const openai = new OpenAI();
const messages: OpenAI.Chat.ChatCompletionMessageParam[] = [
  {
    role: "system",
    content: `You help users discover content. User taste anchor: ${userId}. Use galya tools for taste-aware search and answers.`,
  },
  { role: "user", content: "What coastal listings match my taste?" },
];

while (true) {
  const response = await openai.chat.completions.create({
    model: "<your-llm>",
    messages,
    tools,
  });

  const choice = response.choices[0].message;
  messages.push(choice);

  if (!choice.tool_calls?.length) {
    console.log(choice.content);
    break;
  }

  for (const call of choice.tool_calls) {
    const result = await executeGalyaAgentTool(
      api,
      call.function.name,
      JSON.parse(call.function.arguments),
    );
    messages.push({
      role: "tool",
      tool_call_id: call.id,
      content: JSON.stringify(result),
    });
  }
}
```

## Tool selection guide

| User intent | Tool |
|-------------|------|
| Find matching catalog items | `galya_search` |
| Reorder known candidates | `galya_rerank` |
| Natural-language recommendation | `galya_ask` |
| Explain why user likes something | `galya_explain` |
| Understand taste segments | `galya_list_clusters` |

## Security

- Server keys only — never in browser bundles
- Run tool execution on backend, not client
- Scope each tenant to their workspace secret in multi-tenant setups

## Related skills

- [galya-agents-tools](../galya-agents-tools/SKILL.md)
- [galya-explain-ask](../galya-explain-ask/SKILL.md)
- [galya-admin-provisioning](../galya-admin-provisioning/SKILL.md)

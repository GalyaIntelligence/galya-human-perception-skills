---
name: galya-explain-ask
description: >-
  Galya natural-language explain and ask APIs — taste-grounded Q&A and entity
  explanations for agents and apps. Use when building conversational interfaces
  that need human-readable taste context relative to a user entity.
---

# Galya Explain and Ask

Natural-language interfaces grounded in workspace taste profiles and global taste intelligence.

## Endpoints

| Method | SDK | Purpose |
|--------|-----|---------|
| `POST /v1/ask` | `ask` | Taste-personalized Q&A |
| `POST /v1/explain` | `explain` | Explain entity affinities for a task |

Both require the same anchor parameters as search.

## Ask

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

const response = await api.ask(
  {
    relativeToEntityId: userEntityId,
    inTermsOfEntityType: "content",
  },
  {
    query: "What kind of stay would this person enjoy?",
  },
);

console.log(response);
```

## Explain

```ts
const explanation = await api.explain(
  {
    relativeToEntityId: userEntityId,
    inTermsOfEntityType: "content",
  },
  {
    query: "Why would this user prefer coastal minimalism over bold industrial?",
  },
);

console.log(explanation);
```

## Prerequisites

- User entity with indexed catalog items linked via `entity_id`
- Server secret key

Profile `description` seeds the entity but indexed content drives accurate answers.

## Agent tools

```ts
import { executeGalyaAgentTool, openAiFunctionTools } from "@galya/agents";

await executeGalyaAgentTool(api, "galya_ask", {
  relative_to_entity_id: userEntityId,
  in_terms_of_entity_type: "content",
  query: "Suggest three gift ideas for this person.",
});

await executeGalyaAgentTool(api, "galya_explain", {
  relative_to_entity_id: userEntityId,
  in_terms_of_entity_type: "content",
  query: "Summarize this user's taste for a travel concierge.",
});
```

## Agent integration pattern

1. Index catalog linked to user
2. Register `galya_ask` and `galya_explain` in LLM tool list
3. On user question, LLM calls tool with `relative_to_entity_id`
4. Return grounded answer to user

See [galya-agents-tools](../galya-agents-tools/SKILL.md) and [galya-agent-taste-loop](../galya-agent-taste-loop/SKILL.md).

## Use cases

| Use case | API |
|----------|-----|
| Travel concierge | `ask` |
| Shopping assistant | `ask` + `search` |
| Agent system prompt enrichment | `explain` |
| Customer support taste summary | `explain` |

## Related skills

- [galya-agents-tools](../galya-agents-tools/SKILL.md)
- [galya-personalized-search](../galya-personalized-search/SKILL.md)
- [galya-taste-concepts](../galya-taste-concepts/SKILL.md)

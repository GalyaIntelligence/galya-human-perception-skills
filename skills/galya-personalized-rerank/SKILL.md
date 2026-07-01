---
name: galya-personalized-rerank
description: >-
  Rerank candidate lists by user taste with Galya POST /v1/rerank — score fixed
  shortlists relative to entity history. Use when reordering DB results, search
  engine hits, or feed candidates conditioned on user perception and taste.
---

# Galya Personalized Rerank

Score a fixed candidate list by taste affinity — does not query the full catalog.

## When to use rerank

| Scenario | API |
|----------|-----|
| Candidates from your database | `rerank` |
| Candidates from another search engine | `rerank` |
| Open-ended catalog discovery | `search` — [galya-personalized-search](../galya-personalized-search/SKILL.md) |
| Feed with pre-filtered items | `rerank` |

## Rerank call

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

const { results } = await api.rerank(
  {
    relativeToEntityId: userEntityId,
    inTermsOfEntityType: "content",
  },
  {
    candidates: [
      { url: "https://example.com/listing/neon-02", type: "text" },
      { url: "https://example.com/listing/coastal-01", type: "text" },
      { url: "https://example.com/listing/garden-03", type: "text" },
    ],
  },
);

console.log(results.map((r) => r.id));
```

Only the supplied candidates are scored and returned reordered.

## Prerequisites

Same as search:

1. User entity with indexed content linked via `entity_id`
2. Browser signals strengthen taste over time
3. Candidates reference indexed URLs or known entity ids

## Production pattern

```ts
async function rerankFeed(userId: string, dbCandidates: { url: string }[]) {
  const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });
  const { results } = await api.rerank(
    { relativeToEntityId: userId, inTermsOfEntityType: "content" },
    {
      candidates: dbCandidates.map((c) => ({ url: c.url, type: "text" as const })),
    },
  );
  return results;
}
```

## Agent tool

```ts
await executeGalyaAgentTool(api, "galya_rerank", {
  relative_to_entity_id: userEntityId,
  in_terms_of_entity_type: "content",
  candidates: [
    { url: "https://example.com/item/1", type: "text" },
    { url: "https://example.com/item/2", type: "text" },
  ],
});
```

Use `normalizeCandidates()` helper when normalizing tool args.

## Related skills

- [galya-personalized-search](../galya-personalized-search/SKILL.md)
- [galya-ai-recommendations](../galya-ai-recommendations/SKILL.md)
- [galya-full-stack-taste-loop](../galya-full-stack-taste-loop/SKILL.md)

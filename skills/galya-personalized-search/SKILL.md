---
name: galya-personalized-search
description: >-
  Taste-relative catalog search with Galya POST /v1/search — anchor entities,
  query text, in_terms_of_entity_type. Use when building personalized search,
  for-you feeds, or taste-conditioned retrieval over indexed catalog.
---

# Galya Personalized Search

Rank indexed catalog items relative to a user or entity anchor using `POST /v1/search`.

## Prerequisites

1. User (or other) entity created
2. Catalog items indexed with `entity_id` linking to anchor
3. Server secret key configured

## Search call

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

const { results } = await api.search(
  {
    relativeToEntityId: userEntityId,
    inTermsOfEntityType: "content",
  },
  {
    query: "coastal minimalist interior",
  },
);

for (const item of results.slice(0, 5)) {
  console.log(item.id, item.name);
}
```

Results are ordered highest affinity first.

## Query parameters

| Param (SDK camelCase) | Purpose |
|-----------------------|---------|
| `relativeToEntityId` | Taste anchor entity id |
| `inTermsOfEntityType` | Result type: `content`, `user`, `brand`, `place`, etc. |

## Body fields

| Field | Purpose |
|-------|---------|
| `query` | Natural-language search text |
| `additional_candidates` | Score extra URLs at query time without persisting |

## How it works (integration view)

1. **Anchor entity** — taste profile node in workspace
2. **Linked indexing** — catalog items composed under anchor via `entity_id`
3. **Search** — ranks workspace catalog relative to anchor's composed taste, filtered by query

Browser signals add more linked catalog items over time via preferred index.

## Production pattern

```ts
// API route handler
export async function personalizedSearch(userId: string, query: string) {
  const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });
  const { results } = await api.search(
    { relativeToEntityId: userId, inTermsOfEntityType: "content" },
    { query },
  );
  return results;
}
```

## Agent tool

```ts
await executeGalyaAgentTool(api, "galya_search", {
  relative_to_entity_id: userEntityId,
  in_terms_of_entity_type: "content",
  query: "minimalist coastal interior",
});
```

## When search vs rerank

| Use search when | Use rerank when |
|-----------------|-----------------|
| Open catalog retrieval needed | Candidates already narrowed (DB, another search engine) |
| Query drives discovery | Fixed shortlist to reorder |

See [galya-personalized-rerank](../galya-personalized-rerank/SKILL.md).

## Related skills

- [galya-content-indexing](../galya-content-indexing/SKILL.md)
- [galya-capture-signals](../galya-capture-signals/SKILL.md)
- [galya-ai-recommendations](../galya-ai-recommendations/SKILL.md)

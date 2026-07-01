---
name: galya-ai-recommendations
description: >-
  Build AI recommendation flows with Galya — combine search, rerank, and cluster
  discovery for taste-aware feeds and filters. Use when designing recommendation
  systems grounded in user perception and indexed catalog history.
---

# Galya AI Recommendations

Combine open catalog search, candidate reranking, and cluster discovery for production recommendation flows.

## Recommendation architecture

```
User entity (anchor)
  ← indexed catalog (entity_id links)
  ← browser signals (preferred index)
  → search (open discovery) OR rerank (fixed shortlist)
  → clusters (segment filters / analytics)
```

## Flow checklist

```
- [ ] Create user entity as taste anchor
- [ ] Index catalog items linked to user
- [ ] (Optional) Instrument browser for live signal refinement
- [ ] Choose search vs rerank based on candidate source
- [ ] (Optional) List clusters for segment filters
```

## Step 1: Anchor + catalog

```ts
const user = await api.createEntity({
  type: "user",
  id: `user_rec_${runId}`,
  name: "Recommendation demo",
  description: "Drawn to calm spaces, natural light, coastal palettes.",
});
const userId = user.entity_id ?? user.id!;

const listings = [
  { url: `https://example.com/rec/a`, content: "Scandinavian cabin, pale birch." },
  { url: `https://example.com/rec/b`, content: "Neon loft, street art." },
  { url: `https://example.com/rec/c`, content: "Coastal retreat, linen, muted blues." },
];

for (const item of listings) {
  await api.indexContent({
    content: { url: item.url, type: "text", content: item.content },
    entity_id: userId,
  });
}
```

## Step 2a: Open discovery (search)

```ts
const { results } = await api.search(
  { relativeToEntityId: userId, inTermsOfEntityType: "content" },
  { query: "calm coastal interior" },
);
```

## Step 2b: Fixed shortlist (rerank)

When another system already narrowed candidates:

```ts
const { results } = await api.rerank(
  { relativeToEntityId: userId, inTermsOfEntityType: "content" },
  {
    candidates: listings.map((l) => ({ url: l.url, type: "text" as const })),
  },
);
```

## Step 3: Cluster segments

```ts
const { clusters } = await api.listClusters({ entity_type: "content" });

for (const cluster of clusters.slice(0, 5)) {
  console.log(cluster.id, cluster.name);
}
```

Use clusters for audience filters, analytics dashboards, or agent context.

## Hybrid pattern

Common in production:

1. Database query returns 50 candidates (filters, inventory)
2. Galya `rerank` reorders top 50 by taste
3. Return top 10 to client

```ts
const dbHits = await db.query("SELECT url FROM listings LIMIT 50");
const { results } = await api.rerank(
  { relativeToEntityId: userId, inTermsOfEntityType: "content" },
  { candidates: dbHits.map((h) => ({ url: h.url, type: "text" as const })) },
);
return results.slice(0, 10);
```

## Perception grounding

Recommendations improve when:

- Catalog items reflect what users actually engaged with (signals + index)
- `data-galya-id` aligns with indexed content ids
- User entity accumulates linked catalog over time

## Related skills

- [galya-personalized-search](../galya-personalized-search/SKILL.md)
- [galya-personalized-rerank](../galya-personalized-rerank/SKILL.md)
- [galya-clusters](../galya-clusters/SKILL.md)
- [galya-full-stack-taste-loop](../galya-full-stack-taste-loop/SKILL.md)

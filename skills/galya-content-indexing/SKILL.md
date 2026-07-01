---
name: galya-content-indexing
description: >-
  Index content into Galya catalog with POST /v1/index — ContentObject fields,
  entity linking, idempotency, and compose. Use when adding listings, articles,
  or media to a workspace taste map via @galya/agents.
---

# Galya Content Indexing

Add catalog items to a workspace via `POST /v1/index` or `indexContent`.

## Install

```bash
npm install @galya/agents
```

## ContentObject fields

| Field | Required | Description |
|-------|----------|-------------|
| `url` | Yes | Canonical URL — idempotency key per workspace |
| `type` | Yes | `text`, `image`, `video`, `audio`, `mixed` |
| `content` | No | Text body — improves how Galya understands the item |
| `id` | No | Stable id — align with `data-galya-id` |
| `title` | No | Display title |
| `description` | No | Short description |

## Single index

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

const result = await api.indexContent({
  content: {
    id: "listing-coastal-42",
    url: "https://example.com/listings/coastal-loft",
    type: "text",
    content: "Minimalist coastal apartment, warm wood, ocean views.",
    title: "Coastal Loft",
  },
  entity_id: userEntityId,  // optional — link under parent entity
});

console.log(result.entity_id, result.created);
```

## Link to user entity

Pass `entity_id` to compose catalog items into a parent's structured taste:

```ts
await api.indexContent({
  content: { url: "https://example.com/item/1", type: "text", content: "..." },
  entity_id: userEntityId,
});
```

## Idempotency

Same `url` in a workspace returns the existing entity (`created: false`). Safe to retry.

## Index without linking

Omit `entity_id` for catalog-only items (not composed under a user):

```ts
await api.indexContent({
  content: { url: "https://example.com/catalog/item-99", type: "text", content: "..." },
});
```

## Compose

When linked items change, Galya recomposes the parent's structured taste automatically (`compose_parents: true` by default). Manual recompose:

```ts
// via REST: POST /v1/entity/{id}/compose
// via agent tool: galya_compose_entity
```

## Auth

Server secret key required: `galya_wsk_…` or `galya_sk_…` + `workspaceId`.

## Large catalogs

For hundreds or thousands of URLs, use [galya-batch-indexing](../galya-batch-indexing/SKILL.md).

## Alignment with browser SDK

| Browser | Server |
|---------|--------|
| `data-galya-id="listing-42"` | `content.id: "listing-42"` or matching URL |
| `userId` in GalyaSDK | `entity_id` on index + search anchor |

## Related skills

- [galya-user-entities](../galya-user-entities/SKILL.md) — create anchor entities
- [galya-batch-indexing](../galya-batch-indexing/SKILL.md) — async batch jobs
- [galya-taste-concepts](../galya-taste-concepts/SKILL.md) — structured vs point taste

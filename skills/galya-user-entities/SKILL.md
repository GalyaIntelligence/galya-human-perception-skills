---
name: galya-user-entities
description: >-
  Create and manage Galya entities — users, brands, places, custom types, CRUD,
  and compose. Use when setting up taste anchors, linking catalog to parents,
  or registering custom entity types.
---

# Galya User Entities

Entities are graph nodes in a workspace. Users serve as taste anchors for search, rerank, ask, and explain.

## Built-in entity types

| Type | Use |
|------|-----|
| `user` | Visitor or account taste anchor |
| `brand` | Brand lookbook / campaign taste |
| `place` | Venue or location |
| `content` | Created by indexing — not via createEntity |
| `website` | Site-level taste |
| `file` | File artifact |

## Create user anchor

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

const user = await api.createEntity({
  type: "user",
  id: "visitor_demo_001",       // optional — stable id
  name: "Demo visitor",
  description: "Prefers calm spaces and natural light.",
});

const anchorId = user.entity_id ?? user.id!;
```

Use the same `id` as `userId` in `@galya/sdk` for signal alignment.

## Get entity (with cluster affinities)

```ts
const entity = await api.getEntity(anchorId);
console.log(entity.cluster_affinities);
```

## Delete entity

```ts
await api.deleteEntity(anchorId);
```

## Custom entity types

```ts
await api.registerEntityType("collection");

await api.createEntity({
  type: "collection",
  name: "Summer edit",
  description: "Curated coastal picks.",
});
```

## Link catalog to entity

Indexing with `entity_id` links content under the parent:

```ts
await api.indexContent({
  content: { url: "https://example.com/item/1", type: "text", content: "..." },
  entity_id: anchorId,
});
```

Galya composes structured taste on the parent from linked children.

## Recompose

After bulk linking, trigger manual recompose if needed:

```ts
// REST: POST /v1/entity/{id}/compose
// Agent tool: galya_compose_entity with entity_id
```

## Agent tools

| Tool | Purpose |
|------|---------|
| `galya_create_entity` | Create entity |
| `galya_get_entity` | Fetch with affinities |
| `galya_delete_entity` | Remove entity |
| `galya_compose_entity` | Rebuild structured taste |
| `galya_register_entity_type` | Register custom type |
| `galya_get_entity_type` | Get type metadata |

## Related skills

- [galya-content-indexing](../galya-content-indexing/SKILL.md) — link catalog items
- [galya-taste-concepts](../galya-taste-concepts/SKILL.md) — structured vs point
- [galya-clusters](../galya-clusters/SKILL.md) — cluster affinities

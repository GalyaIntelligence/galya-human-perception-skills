---
name: galya-taste-concepts
description: >-
  Galya concepts — Index vs Taste Graph, structured vs point taste, catalog,
  entities, clusters, and data flow. Use when explaining Galya architecture,
  choosing between search and rerank, or designing taste-aware data models.
---

# Galya Taste Concepts

## Index vs Galya Taste Graph

Galya provides two complementary layers:

| | **Index** | **Galya Taste Graph** |
|---|-----------|------------------------|
| Scope | Your workspace | Global platform |
| What it is | Your catalog + structured taste map | Shared taste taxonomy and ranking intelligence |
| You do | Index URLs, create entities, link catalog items | Query only — not populated item by item |
| Used for | Inventory search over your catalog; profiles from your engagement | Find and understand taste — clusters, explain, classification |

**Index** = what you own. **Galya Taste Graph** = shared reference intelligence every workspace queries.

## Data enters through three paths

| Path | Trigger | Result |
|------|---------|--------|
| Browser SDK | `@galya/sdk` → ingest | High-signal snapshots promoted to catalog under user entity |
| Catalog index | `POST /v1/index` or batch | URLs added to catalog; links update taste map |
| Cluster classification | Automatic after compose | `cluster_affinities` on entities |

Most production apps use **SDK + index** together.

## Entities

Graph nodes in your workspace:

| Type | Typical use |
|------|-------------|
| `user` | Taste anchor for personalization |
| `content` | Indexed catalog item (listing, article, media) |
| `brand` | Brand lookbook or campaign taste |
| `place` | Venue or location taste |
| `website` | Site-level taste |
| `file` | File artifact |

Create non-content entities with `POST /v1/entity`. Content entities are created by indexing.

## Point vs structured taste

| | Point | Structured |
|---|-------|------------|
| Represents | One catalog item | Many linked items under one parent |
| Profile shape | Single-item taste | Composed taste from linked children |
| Example | Single product URL | User with multiple engaged listings |
| Search | Compare directly to item taste | Rank relative to composed parent profile |

**Structured taste** builds when catalog items are linked to a parent via `entity_id` at index time. Galya composes the parent's profile from children automatically.

## Linking at index time

```ts
await api.indexContent({
  content: { url: "https://example.com/listing/42", type: "text", content: "..." },
  entity_id: userEntityId,  // links catalog item under user
});
```

Align `content.id` with `data-galya-id` in the browser when possible.

## Query parameters (all search-style endpoints)

| Parameter | Purpose |
|-----------|---------|
| `relative_to_entity_id` | Taste anchor (usually a user entity id) |
| `in_terms_of_entity_type` | Result type filter: `content`, `user`, `brand`, etc. |

## Cluster affinities

- **Global cluster definitions** — shared taxonomy (`GET /v1/clusters`)
- **Workspace affinity weights** — private to your tenant (`cluster_affinities` on `GET /v1/entity`)

Global segments describe *what* taste categories exist. Affinity weights describe *how strongly your entity* matches each segment.

## End-to-end flow

```
1. Index catalog + link to user entity
2. Compose updates structured taste on parent
3. Cluster match writes affinities
4. Search/rerank ranks your catalog relative to anchor
5. Explain/ask describe taste in natural language
```

## Related skills

- [galya-content-indexing](../galya-content-indexing/SKILL.md) — indexing patterns
- [galya-user-entities](../galya-user-entities/SKILL.md) — entity CRUD
- [galya-clusters](../galya-clusters/SKILL.md) — cluster API
- [galya-capture-signals](../galya-capture-signals/SKILL.md) — browser signal path

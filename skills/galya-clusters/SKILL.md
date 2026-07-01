---
name: galya-clusters
description: >-
  Galya taste clusters — list global segments, read cluster affinities on
  entities, use taste taxonomy for filters and agent context. Use when
  classifying users, building audience segments, or enriching agent explanations.
---

# Galya Clusters

Taste segments from the Galya Taste Graph — global taxonomy with workspace-private affinity weights.

## Global vs workspace

| | Global | Workspace |
|---|--------|-----------|
| Cluster definitions | Shared across platform | — |
| Affinity weights | — | Private per entity (`cluster_affinities`) |
| API | `GET /v1/clusters` | `GET /v1/entity` |

Global segments describe *what* taste categories exist. Affinity weights describe *how strongly your entity* matches each segment.

## List clusters

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

const { clusters } = await api.listClusters({ entity_type: "content" });

for (const cluster of clusters) {
  console.log(cluster.id, cluster.name, cluster.description);
}
```

Filter by `entity_type`: `content`, `user`, `brand`, etc.

## Get single cluster

```ts
const cluster = await api.getCluster("cluster_id_here");
```

## Read affinities on entity

After indexing and compose, entities carry workspace-private affinities:

```ts
const entity = await api.getEntity(userEntityId);
console.log(entity.cluster_affinities);
```

Affinities update automatically when linked catalog changes and compose runs.

## Use cases

| Use case | Approach |
|----------|----------|
| Audience filters | Map top affinities to UI filter chips |
| Analytics dashboards | Aggregate affinity distributions |
| Agent context | Pass cluster names to LLM system prompt |
| Recommendation diversity | Balance results across affinity segments |

## Agent tools

```ts
await executeGalyaAgentTool(api, "galya_list_clusters", {
  entity_type: "content",
});

await executeGalyaAgentTool(api, "galya_get_cluster", {
  cluster_id: "cluster_abc",
});
```

## Relationship to signals

| Source | What it provides |
|--------|------------------|
| Browser signals | Dashboard persona labels (`deep_read`, `terminal`, …) |
| Index + compose | API `cluster_affinities` on entities |

Signals feed preferred index → catalog → compose → cluster match. Both paths strengthen taste profiles over time.

## Related skills

- [galya-taste-concepts](../galya-taste-concepts/SKILL.md)
- [galya-user-entities](../galya-user-entities/SKILL.md)
- [galya-ai-recommendations](../galya-ai-recommendations/SKILL.md)
- [galya-explain-ask](../galya-explain-ask/SKILL.md)

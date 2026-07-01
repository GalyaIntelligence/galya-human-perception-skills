---
name: galya-batch-indexing
description: >-
  Batch index large Galya catalogs with indexContentBatch and
  waitForIndexBatchJob. Use when backfilling CMS exports, syncing product
  catalogs, or linking many URLs to user entities at scale.
---

# Galya Batch Indexing

Submit async batch jobs via `POST /v1/index/batch` for large catalog imports.

## When to use

| Scenario | Method |
|----------|--------|
| One or few URLs | `indexContent` — [galya-content-indexing](../galya-content-indexing/SKILL.md) |
| Dozens to thousands | `indexContentBatch` |
| Real-time single item | `indexContent` |

## Submit batch

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

const catalog = [
  { url: "https://example.com/listing/101", type: "text" as const, content: "Loft with exposed brick." },
  { url: "https://example.com/listing/102", type: "text" as const, content: "Garden cottage." },
  { url: "https://example.com/listing/103", type: "text" as const, content: "Penthouse, glass walls." },
];

const submit = await api.indexContentBatch({
  content: catalog,
  entity_ids: catalog.map(() => null),  // or userId to link all rows
});

console.log("job_id:", submit.job_id);
```

## Link all rows to a user

```ts
const userId = "user_abc123";

const submit = await api.indexContentBatch({
  content: catalog,
  entity_ids: catalog.map(() => userId),
});
```

`entity_ids` parallels `content` — pass `null` for catalog-only rows.

## Poll for completion

```ts
const finished = await api.waitForIndexBatchJob(submit.job_id, {
  intervalMs: 2000,
  timeoutMs: 600_000,
});

console.log("status:", finished.status);
console.log("results:", finished.results?.map((r) => r.entity_id));
```

Large batches return `202` with a `job_id`. Manual poll: `GET /v1/index/batch/jobs/:job_id`.

## Agent tool

```ts
await executeGalyaAgentTool(api, "galya_index_content_batch", {
  content: catalog,
  entity_ids: catalog.map(() => userId),
});
```

## Preparation tips

- Each row needs `url` and `type`; optional `content` text improves taste matching quality
- Align `url` with `data-galya-id` or canonical URLs when also capturing signals
- Idempotent on `url` — safe to re-run batches for new items only

## Related skills

- [galya-content-indexing](../galya-content-indexing/SKILL.md) — single index
- [galya-personalized-search](../galya-personalized-search/SKILL.md) — query after index

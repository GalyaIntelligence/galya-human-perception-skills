---
name: galya-perception-taste
description: >-
  Build taste-aware apps with Galya — human perception-grounded indexing,
  behavior tracking, and personalized retrieval. Use when integrating Galya,
  building recommendation systems, personalizing search, capturing user
  engagement, or wiring taste-conditioned reranking. Covers @galya/sdk,
  @galya/agents, and api.galya.io integration only.
---

# Galya: Perception-Grounded Taste Intelligence

Galya ranks and explains content based on **how humans perceive and engage** with it — not generic text similarity alone. Applications index catalog items, capture real engagement signals (dwell, scroll, saves), and query results relative to each user's composed taste profile.

## When to use Galya

| Goal | Galya capability |
|------|------------------|
| Index a product/article/media catalog | `POST /v1/index`, batch index |
| Track what users view and how long | `@galya/sdk` browser instrumentation |
| Personalized "for you" search | `POST /v1/search` relative to a user entity |
| Rerank candidates from another system | `POST /v1/rerank` |
| Give LLMs taste context | `galya_search`, `galya_ask`, `galya_explain` tools |
| Multi-tenant SaaS | `@galya/admin` workspace provisioning |

## Core architecture (integration view)

```
Browser (@galya/sdk)  →  ingest host  →  catalog under user entity
Backend (@galya/agents)  →  api.galya.io/v1  →  index / search / rerank / ask
```

**Two hosts, two key types.** Browser uses publishable keys on the ingest host. Server uses secret keys on `https://api.galya.io/v1`. See [galya-authentication](../galya-authentication/SKILL.md).

## Packages

```bash
npm install @galya/sdk      # browser signals
npm install @galya/agents # REST client + LLM tools
npm install @galya/admin    # workspace provisioning
```

## Golden path (REST only)

1. Create a `user` entity as the taste anchor
2. Index catalog URLs linked to that user via `entity_id`
3. Search or rerank with `relativeToEntityId` set to the user

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

const user = await api.createEntity({
  type: "user",
  id: "user_abc",
  name: "Demo user",
  description: "Prefers calm, natural materials.",
});

const anchorId = user.entity_id ?? user.id!;

await api.indexContent({
  content: { url: "https://example.com/listing/1", type: "text", content: "Coastal loft, warm wood." },
  entity_id: anchorId,
});

const { results } = await api.search(
  { relativeToEntityId: anchorId, inTermsOfEntityType: "content" },
  { query: "minimalist coastal interior" },
);
```

## Golden path (full stack)

1. Tag DOM with `data-galya-id` aligned to catalog URLs
2. Initialize `GalyaSDK` with publishable key + stable `userId`
3. Server indexes same content ids and links to the user entity
4. Server calls `search` / `rerank` relative to that user

See [galya-full-stack-taste-loop](../galya-full-stack-taste-loop/SKILL.md).

## Key principles for agents

1. **Entities need indexed content** — taste comes from catalog items linked under an entity, not profile text alone
2. **Align ids** — `data-galya-id` in the browser should match catalog `content.id` or canonical URLs
3. **Never put secret keys in the browser** — `galya_wsk_…` and `galya_sk_…` are server-only
4. **Idempotent indexing** — same URL in a workspace returns the existing entity
5. **Query is workspace-scoped** — search ranks *your* catalog relative to *your* entities

## Perception grounding (conceptual)

Galya combines:

- **Engagement signals** — dwell normalized to content type, scroll depth, revisits, terminal actions (save, share, dismiss)
- **Content snapshots** — what the user actually saw on screen
- **Catalog structure** — indexed items composed into structured taste profiles
- **Global taste intelligence** — shared taxonomy for ranking and explanation (the Galya Taste Graph)

Results are grounded in observed human behavior and indexed content — not reimplemented from first principles by integrators.

## Skill map

| Task | Skill |
|------|-------|
| Concepts and terminology | [galya-taste-concepts](../galya-taste-concepts/SKILL.md) |
| API keys and auth | [galya-authentication](../galya-authentication/SKILL.md) |
| Quick REST start | [galya-getting-started](../galya-getting-started/SKILL.md) |
| Browser tracking | [galya-browser-tracking](../galya-browser-tracking/SKILL.md) |
| Index content | [galya-content-indexing](../galya-content-indexing/SKILL.md) |
| Personalized search | [galya-personalized-search](../galya-personalized-search/SKILL.md) |
| Rerank candidates | [galya-personalized-rerank](../galya-personalized-rerank/SKILL.md) |
| LLM agent tools | [galya-agents-tools](../galya-agents-tools/SKILL.md) |

## External references

- Docs: https://galya.io/docs
- OpenAPI: https://galya.io/openapi.yaml
- Dashboard: https://galya.io/dashboard

Do not infer or document internal backend architecture or ranking systems. Use only published SDKs and the public API.

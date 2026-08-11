---
name: galya-rest-api
description: >-
  Call Galya REST API directly without SDK — curl examples, headers, endpoints
  for index, search, rerank, score, ask, explain, entities. Use when integrating from
  Python, Go, Ruby, or any language without @galya/agents.
---

# Galya REST API

Direct HTTP integration with `https://api.galya.io/v1`.

OpenAPI spec: https://galya.io/openapi.yaml

## Authentication

```bash
export GALYA_API_KEY="galya_wsk_…"
# export GALYA_WORKSPACE_ID="ws_…"  # galya_sk_… only
```

Headers:

```
X-API-Key: <secret key>
X-Galya-Workspace-Id: ws_…   # only for galya_sk_…
Content-Type: application/json
```

## Health check

```bash
curl https://api.galya.io/health
```

## Create entity

```bash
curl -X POST https://api.galya.io/v1/entity \
  -H "X-API-Key: $GALYA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "user",
    "id": "user_abc",
    "name": "Demo user",
    "description": "Prefers calm spaces."
  }'
```

## Index content

```bash
curl -X POST https://api.galya.io/v1/index \
  -H "X-API-Key: $GALYA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "content": {
      "url": "https://example.com/listing/1",
      "type": "text",
      "content": "Coastal loft with warm wood."
    },
    "entity_id": "user_abc"
  }'
```

## Search

```bash
curl -X POST "https://api.galya.io/v1/search?relative_to_entity_id=user_abc&in_terms_of_entity_type=content" \
  -H "X-API-Key: $GALYA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "minimalist coastal interior"}'
```

## Rerank

```bash
curl -X POST "https://api.galya.io/v1/rerank?relative_to_entity_id=user_abc&in_terms_of_entity_type=content" \
  -H "X-API-Key: $GALYA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "candidates": [
      {"url": "https://example.com/a", "type": "text"},
      {"url": "https://example.com/b", "type": "text"}
    ]
  }'
```

## Score

Score **one** candidate against a user's taste. Returns `{ "entity_id", "score" }` with `score` in `[0, 1]`. Prefer this for numeric thresholds; use `/rerank` to order many candidates.

```bash
curl -X POST "https://api.galya.io/v1/score?relative_to_entity_id=user_abc&in_terms_of_entity_type=content" \
  -H "X-API-Key: $GALYA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "content": {
      "url": "https://example.com/a",
      "type": "text",
      "content": "Coastal loft with warm wood and linen."
    }
  }'
```

A score of `0` is a valid low-affinity signal (candidate not in the anchor's clusters), not an error.

## Ask

```bash
curl -X POST "https://api.galya.io/v1/ask?relative_to_entity_id=user_abc&in_terms_of_entity_type=content" \
  -H "X-API-Key: $GALYA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "What would this person enjoy?"}'
```

## Explain

```bash
curl -X POST "https://api.galya.io/v1/explain?relative_to_entity_id=user_abc&in_terms_of_entity_type=content" \
  -H "X-API-Key: $GALYA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Summarize this users taste."}'
```

## Batch index

```bash
curl -X POST https://api.galya.io/v1/index/batch \
  -H "X-API-Key: $GALYA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "content": [
      {"url": "https://example.com/1", "type": "text", "content": "Item one."},
      {"url": "https://example.com/2", "type": "text", "content": "Item two."}
    ],
    "entity_ids": ["user_abc", "user_abc"]
  }'
```

Poll: `GET /v1/index/batch/jobs/:job_id`

## List clusters

```bash
curl "https://api.galya.io/v1/clusters?entity_type=content" \
  -H "X-API-Key: $GALYA_API_KEY"
```

## Endpoint summary

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/v1/index` | POST | Index single content |
| `/v1/index/batch` | POST | Batch index |
| `/v1/entity` | POST/GET/DELETE | Entity CRUD |
| `/v1/search` | POST | Taste-relative search |
| `/v1/rerank` | POST | Rerank candidates |
| `/v1/score` | POST | Score one candidate (`{ entity_id, score }`) |
| `/v1/ask` | POST | Personalized Q&A |
| `/v1/explain` | POST | Taste explanation |
| `/v1/clusters` | GET | List clusters |
| `/v1/admin/workspaces` | GET/POST | Admin provisioning |

## TypeScript alternative

Prefer `@galya/agents` for typed client and agent tools — [galya-agents-tools](../galya-agents-tools/SKILL.md).

## Related skills

- [galya-authentication](../galya-authentication/SKILL.md)
- [galya-content-indexing](../galya-content-indexing/SKILL.md)
- [galya-personalized-rerank](../galya-personalized-rerank/SKILL.md)

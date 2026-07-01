---
name: galya-getting-started
description: >-
  Quickstart Galya REST API integration — create a user, index catalog content,
  search and ask by taste in 15 minutes. Use when bootstrapping a new Galya
  integration or validating API credentials with @galya/agents.
---

# Galya Getting Started

15-minute REST-only quickstart using `@galya/agents` and `https://api.galya.io/v1`.

## Prerequisites

| Item | Source |
|------|--------|
| Workspace secret key (`galya_wsk_…`) | Dashboard → workspace → API keys → Secret keys |
| Node 18+ | — |

Account secret (`galya_sk_…`) also works with `GALYA_WORKSPACE_ID`. See [galya-authentication](../galya-authentication/SKILL.md).

## Install

```bash
npm install @galya/agents
npm install -D tsx
```

## Environment

```bash
export GALYA_API_KEY="galya_wsk_…"
# export GALYA_WORKSPACE_ID="ws_…"  # only for galya_sk_…
```

## Golden-path script

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({
  apiKey: process.env.GALYA_API_KEY!,
  workspaceId: process.env.GALYA_WORKSPACE_ID,
});

const runId = String(Date.now());

async function main() {
  // 1. Create taste anchor
  const user = await api.createEntity({
    type: "user",
    id: `user_${runId}`,
    name: "Quickstart user",
    description: "Prefers calm, natural materials and ocean views.",
  });
  const anchorId = user.entity_id ?? user.id!;

  // 2. Index catalog linked to user
  await api.indexContent({
    content: {
      url: `https://example.com/galya-a-${runId}`,
      type: "text",
      content: "Minimalist coastal apartment with warm wood tones.",
    },
    entity_id: anchorId,
  });
  await api.indexContent({
    content: {
      url: `https://example.com/galya-b-${runId}`,
      type: "text",
      content: "Bold maximalist loft with neon accents.",
    },
    entity_id: anchorId,
  });

  // 3. Search by taste
  const { results } = await api.search(
    { relativeToEntityId: anchorId, inTermsOfEntityType: "content" },
    { query: "coastal minimalist interior" },
  );
  console.log("search:", results.map((r) => r.id));

  // 4. Ask a natural-language question
  const askRes = await api.ask(
    { relativeToEntityId: anchorId, inTermsOfEntityType: "content" },
    { query: "What kind of stay would this person enjoy?" },
  );
  console.log("ask:", askRes);
}

main();
```

Run: `npx tsx quickstart.mts`

## API mapping

| Step | Endpoint | SDK method |
|------|----------|------------|
| Create user | `POST /v1/entity` | `createEntity` |
| Index content | `POST /v1/index` | `indexContent` |
| Search | `POST /v1/search` | `search` |
| Ask | `POST /v1/ask` | `ask` |

## Critical rule

Entities need **indexed content linked via `entity_id`**. Profile `description` alone does not produce meaningful taste rankings.

## Next steps

| Goal | Skill |
|------|-------|
| Browser signals | [galya-browser-tracking](../galya-browser-tracking/SKILL.md) |
| Large catalogs | [galya-batch-indexing](../galya-batch-indexing/SKILL.md) |
| LLM tools | [galya-agents-tools](../galya-agents-tools/SKILL.md) |
| Full stack | [galya-full-stack-taste-loop](../galya-full-stack-taste-loop/SKILL.md) |

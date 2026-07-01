---
name: galya-full-stack-taste-loop
description: >-
  End-to-end Galya integration — browser SDK signals, server catalog indexing,
  search and rerank relative to user history. Use when building full-stack apps
  with perception-grounded personalization across front end and backend.
---

# Galya Full-Stack Taste Loop

Complete signal → structure → action loop:

```
Browser (@galya/sdk) → ingest → preferred index → catalog
Backend (@galya/agents) → api.galya.io → index / search / rerank
```

## Environment variables

| Variable | Where | Key type |
|----------|-------|----------|
| `VITE_GALYA_API_KEY` | Browser | Publishable (`galya_wpub_…` or `galya_pub_…`) |
| `VITE_GALYA_WORKSPACE_ID` | Browser | Required for `galya_pub_…` |
| `GALYA_API_KEY` | Server | Secret (`galya_wsk_…` or `galya_sk_…`) |
| `GALYA_WORKSPACE_ID` | Server | Required for `galya_sk_…` |

## Step 1: Instrument the feed (browser)

```tsx
import { useEffect } from "react";
import { GalyaSDK, galyaDefaultEventsEndpoint } from "@galya/sdk";

export function ListingFeed({ userId }: { userId: string }) {
  useEffect(() => {
    const galya = new GalyaSDK({
      endpoint: galyaDefaultEventsEndpoint(),
      apiKey: import.meta.env.VITE_GALYA_API_KEY,
      userId,
      workspaceId: import.meta.env.VITE_GALYA_WORKSPACE_ID,
      batchSize: 5,
      flushIntervalMs: 3000,
    });
    window.addEventListener("beforeunload", () => void galya.flush());
    return () => { void galya.flush(); galya.destroy(); };
  }, [userId]);

  return (
    <ul>
      {listings.map((item) => (
        <li
          key={item.id}
          data-galya-id={item.id}
          data-galya-type="mixed"
          data-galya-expected-consumption-ms="10000"
        >
          <h2>{item.title}</h2>
          <p>{item.body}</p>
          <button type="button" data-galya-action="save">Save</button>
        </li>
      ))}
    </ul>
  );
}
```

On login: `galya.identify(realUserId)`.

## Step 2: Verify signals

Dashboard → workspace → **People** → find `userId`. Confirm engagement after scrolling and saving listings.

## Step 3: Index catalog (server)

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: process.env.GALYA_API_KEY! });

for (const item of listings) {
  await api.indexContent({
    content: {
      url: `https://your-app.example/${item.id}`,
      type: "text",
      content: item.body,
    },
  });
}
```

## Step 4: Ensure user entity exists

```ts
const user = await api.createEntity({
  type: "user",
  id: userId,  // same as GalyaSDK userId
  name: "Feed visitor",
});
const anchorId = user.entity_id ?? user.id!;
```

## Step 5: Search relative to user

```ts
const { results } = await api.search(
  { relativeToEntityId: anchorId, inTermsOfEntityType: "content" },
  { query: "calm natural interior" },
);
```

Items the user dwelled on and saved should rank higher once signals and index are both present.

## Step 6: Rerank a shortlist

```ts
const { results: reranked } = await api.rerank(
  { relativeToEntityId: anchorId, inTermsOfEntityType: "content" },
  {
    candidates: listings.map((l) => ({
      url: `https://your-app.example/${l.id}`,
      type: "text" as const,
    })),
  },
);
```

## Id alignment checklist

| Browser | Server |
|---------|--------|
| `data-galya-id="listing-coastal-01"` | Index URL or `content.id` matching |
| `userId` in GalyaSDK | `createEntity({ id: userId })` |
| — | `relativeToEntityId` = same user id |

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| 401 on ingest | Publishable key, not secret |
| No People row | Match userId to entity id |
| Wrong search order | Index catalog; wait for signal processing |
| REST 401 | Server key in env only, not client bundle |

## Related skills

- [galya-browser-tracking](../galya-browser-tracking/SKILL.md)
- [galya-capture-signals](../galya-capture-signals/SKILL.md)
- [galya-personalized-search](../galya-personalized-search/SKILL.md)
- [galya-personalized-rerank](../galya-personalized-rerank/SKILL.md)

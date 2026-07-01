---
name: galya-capture-signals
description: >-
  Capture user engagement signals with Galya — instrument listing feeds, connect
  browser signals to taste profiles, verify in dashboard People view. Use when
  building perception-grounded personalization from real user behavior.
---

# Capture User Signals

Turn live browser engagement into taste profiles that power search and rerank.

## What signals provide

Engagement primitives captured per content interaction:

| Signal | Description |
|--------|-------------|
| `dwellMs` | Time component was in view |
| `dwellNormalized` | Dwell / expected consumption time |
| `scrollDepthPct` | Max scroll depth (0–1) |
| `hoverPauseMs` | Hover pause duration |
| `revisitCount` | Returns to same content id |
| `terminalAction` | `save`, `share`, `expand`, `dismiss`, `click_through` |

Each event includes a **content snapshot** of the tagged region by default (`captureContent: true`).

## Affinity rules (dashboard labels)

| Rule | Condition |
|------|-----------|
| `terminal` | Non-empty terminal action |
| `deep_read` | `dwell_normalized ≥ 0.35` and `hover_pause_ms ≥ 800` |
| `deep_scroll` | `scroll_depth_pct ≥ 0.55` |
| `revisit_engaged` | `revisit_count ≥ 1` and `dwell_normalized ≥ 0.25` |
| `other` | Fallback |

High-signal events with snapshots can be promoted into catalog items linked to the user (preferred index path).

## Implementation checklist

```
- [ ] Tag cards with data-galya-id and data-galya-type
- [ ] Initialize GalyaSDK with publishable key + stable userId
- [ ] Call identify() on auth state change
- [ ] Flush on beforeunload / route change
- [ ] Index same content ids on server with entity_id linking to user
- [ ] Verify engagement in dashboard → People
```

## Minimal feed example

```tsx
import { useEffect } from "react";
import { GalyaSDK, galyaDefaultEventsEndpoint } from "@galya/sdk";

const LISTINGS = [
  { id: "listing-coastal-01", title: "Coastal loft", body: "Warm wood, ocean views." },
  { id: "listing-neon-02", title: "Neon loft", body: "Bold color, industrial edges." },
];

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
    return () => { void galya.flush(); galya.destroy(); };
  }, [userId]);

  return (
    <ul>
      {LISTINGS.map((item) => (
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

## Critical: align ids with server index

Signals alone do not create searchable catalog rows. The server must index content with ids matching `data-galya-id`:

```ts
await api.indexContent({
  content: {
    id: "listing-coastal-01",
    url: "https://your-app.example/listing-coastal-01",
    type: "text",
    content: "Coastal loft — warm wood, ocean views.",
  },
  entity_id: userEntityId,
});
```

## Verify in dashboard

1. Open https://galya.io/dashboard → workspace → **People**
2. Find the `userId` passed to `GalyaSDK`
3. Confirm engagement and cluster affinities after indexed interactions

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| 401 on ingest | Use publishable key, not secret |
| No People row | Match `userId` to entity id used in search |
| Signals but no ranking change | Index catalog items linked to user |
| CORS error | Serve from real origin, not `file://` |

## Related skills

- [galya-browser-tracking](../galya-browser-tracking/SKILL.md) — SDK reference
- [galya-content-indexing](../galya-content-indexing/SKILL.md) — server-side index
- [galya-full-stack-taste-loop](../galya-full-stack-taste-loop/SKILL.md) — complete loop

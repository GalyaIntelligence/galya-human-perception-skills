---
name: galya-schema-types
description: >-
  Galya event and batch types from @galya/schema — GalyaEvent, SignalBundle,
  ContentSnapshot, terminal actions. Use when validating ingest payloads, building
  custom integrations, or typing browser event handlers.
---

# Galya Schema Types

Shared types in `@galya/schema` for browser events and batches.

## Install

```bash
npm install @galya/schema
```

Typically consumed via `@galya/sdk` — import directly when building custom validators or server-side parsers of public event shapes.

## Core types

| Type | Purpose |
|------|---------|
| `GalyaEvent` | Single interaction event |
| `GalyaEventBatch` | Batched events POSTed to ingest |
| `SignalBundle` | Engagement metrics per content unit |
| `ContentSnapshot` | Scraped text/media from tagged region |
| `TerminalAction` | `save` \| `share` \| `expand` \| `dismiss` \| `click_through` |

## GalyaEvent shape

```ts
import type { GalyaEvent } from "@galya/schema";

const event: GalyaEvent = {
  eventId: "evt_…",
  sessionId: "sess_…",
  userId: "visitor_42",
  contentId: "listing-coastal-42",
  contentType: "mixed",
  signals: {
    dwellMs: 8400,
    dwellNormalized: 0.7,
    scrollDirectionRatio: 0.62,
    scrollDepthPct: 0.48,
    hoverPauseMs: 1200,
    revisitCount: 0,
    terminalAction: "save",
  },
  pageUrl: "https://example.com/feed",
  timestamp: 1749158400000,
  sessionSequence: 3,
};
```

## SignalBundle fields

| Field | Type | Description |
|-------|------|-------------|
| `dwellMs` | number | Time in viewport |
| `dwellNormalized` | number | Dwell / expected consumption ms |
| `scrollDirectionRatio` | number | Scroll direction balance |
| `scrollDepthPct` | number | Max scroll depth 0–1 |
| `hoverPauseMs` | number | Hover pause duration |
| `revisitCount` | number | Returns to content id |
| `terminalAction` | enum \| null | Highest-priority terminal action |

## ContentSnapshot

Included on viewport exit when `captureContent: true` (default). Contains scraped text, media URLs, and DOM snapshot of the tagged region.

Use `data-galya-no-capture` to emit signals without snapshot payload.

## Batch structure

```ts
import type { GalyaEventBatch } from "@galya/schema";

const batch: GalyaEventBatch = {
  events: [/* GalyaEvent[] */],
};
```

Posted to ingest `POST /v1/events` with `Authorization: Bearer <publishable key>`.

## SDK hooks

```ts
new GalyaSDK({
  onEvent: (event: GalyaEvent) => { /* inspect single event */ },
  onBatch: ({ batch, result, error }) => { /* after flush */ },
});
```

## What integrators should not implement

Do not reimplement ingest processing or taste ranking. Send events via `@galya/sdk` and query via `@galya/agents` / REST API.

## Related skills

- [galya-browser-tracking](../galya-browser-tracking/SKILL.md)
- [galya-capture-signals](../galya-capture-signals/SKILL.md)

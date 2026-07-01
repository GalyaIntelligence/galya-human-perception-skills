---
name: galya-browser-tracking
description: >-
  Instrument web apps with @galya/sdk — GalyaSDK initialization, data-galya DOM
  attributes, batching, identify(), and ingest configuration. Use when adding
  browser behavior tracking, dwell/scroll signals, or content snapshots to a
  React, Vue, or static front end.
---

# Galya Browser Tracking

Capture dwell, scroll, hover, revisit, and terminal action signals from the browser using `@galya/sdk`.

## Install

```bash
npm install @galya/sdk
```

## Initialize

```ts
import { GalyaSDK, galyaDefaultEventsEndpoint } from "@galya/sdk";

const galya = new GalyaSDK({
  endpoint: import.meta.env.VITE_GALYA_INGEST_ENDPOINT ?? galyaDefaultEventsEndpoint(),
  apiKey: import.meta.env.VITE_GALYA_API_KEY,       // publishable key only
  userId: "stable-visitor-id",                       // required
  workspaceId: import.meta.env.VITE_GALYA_WORKSPACE_ID, // galya_pub_… only
  captureContent: true,    // default — include content snapshots
  batchSize: 10,           // default
  flushIntervalMs: 3000,   // default
  debug: false,
  onBatch: ({ error, result, batch }) => {
    if (error) console.warn("Galya batch failed", error);
  },
});
```

## Lifecycle

```ts
// On login — update visitor id
galya.identify(realUserId);

// Before navigation — flush pending events
await galya.flush();

// On unmount
galya.destroy();
```

In React:

```tsx
useEffect(() => {
  const galya = new GalyaSDK({ /* ... */ });
  window.addEventListener("beforeunload", () => void galya.flush());
  return () => { void galya.flush(); galya.destroy(); };
}, [userId]);
```

## DOM attributes

### Required

| Attribute | Values | Purpose |
|-----------|--------|---------|
| `data-galya-id` | Stable string | Content id — match catalog index ids |
| `data-galya-type` | `text` \| `image` \| `video` \| `audio` \| `mixed` | Modality for dwell normalization |

### Optional

| Attribute | Values | Purpose |
|-----------|--------|---------|
| `data-galya-expected-consumption-ms` | Number | Override dwell budget |
| `data-galya-action` | `save` \| `share` \| `expand` \| `dismiss` | Terminal action on buttons |
| `data-galya-no-capture` | (presence) | Signals only, no snapshot |

### Example

```html
<article
  data-galya-id="listing-coastal-42"
  data-galya-type="mixed"
  data-galya-expected-consumption-ms="12000"
>
  <h2>Coastal loft</h2>
  <p>Warm wood and linen textures…</p>
  <button type="button" data-galya-action="save">Save</button>
</article>
```

## Default consumption budgets

| Type | Default budget |
|------|----------------|
| `text` | 15s |
| `image` | 5s |
| `video` / `audio` | Media duration |
| `mixed` | 10s |

## Terminal action priority

`save` > `share` > `expand` > `click_through` > `dismiss`

Off-origin `<a href>` links set `click_through` automatically.

## GalyaSDK API

| Method | Purpose |
|--------|---------|
| `identify(userId)` | Update stable visitor id |
| `getSessionId()` | Current session UUID |
| `flush()` | Manual batch flush |
| `destroy()` | Teardown observers + final flush |

## Auth requirements

- Use **publishable** keys only: `galya_wpub_…` or `galya_pub_…`
- Ingest host is separate from `api.galya.io`
- See [galya-authentication](../galya-authentication/SKILL.md)

## SPA frameworks

The SDK uses `MutationObserver` to attach trackers to dynamically added elements. Tag new cards as they render — no manual re-init needed.

## Related skills

- [galya-capture-signals](../galya-capture-signals/SKILL.md) — end-to-end signal capture guide
- [galya-full-stack-taste-loop](../galya-full-stack-taste-loop/SKILL.md) — connect browser to search

---
name: galya-spa-integration
description: >-
  Integrate @galya/sdk in React, Vue, and SPA apps — useEffect lifecycle, dynamic
  feeds, identify on auth, flush on navigation. Use when instrumenting single-page
  applications with perception tracking and taste signal capture.
---

# Galya SPA Integration

Patterns for integrating `@galya/sdk` in single-page applications.

## Core lifecycle pattern

```tsx
import { useEffect, useRef } from "react";
import { GalyaSDK, galyaDefaultEventsEndpoint } from "@galya/sdk";

function useGalya(userId: string) {
  const galyaRef = useRef<GalyaSDK | null>(null);

  useEffect(() => {
    const galya = new GalyaSDK({
      endpoint: galyaDefaultEventsEndpoint(),
      apiKey: import.meta.env.VITE_GALYA_API_KEY,
      userId,
      workspaceId: import.meta.env.VITE_GALYA_WORKSPACE_ID,
    });
    galyaRef.current = galya;

    const onUnload = () => void galya.flush();
    window.addEventListener("beforeunload", onUnload);

    return () => {
      window.removeEventListener("beforeunload", onUnload);
      void galya.flush();
      galya.destroy();
      galyaRef.current = null;
    };
  }, [userId]);

  return galyaRef;
}
```

## Auth state changes

Call `identify()` when the signed-in user changes — do not recreate the SDK:

```tsx
useEffect(() => {
  galyaRef.current?.identify(authenticatedUserId);
}, [authenticatedUserId]);
```

## Dynamic feeds

The SDK uses `MutationObserver` — new cards with `data-galya-id` are tracked automatically. No re-init needed when lists update.

```tsx
{items.map((item) => (
  <div
    key={item.id}
    data-galya-id={item.id}
    data-galya-type="mixed"
  >
    {item.title}
  </div>
))}
```

## Router navigation

Flush before route changes to avoid losing in-flight events:

```tsx
// React Router
const galya = galyaRef.current;
useEffect(() => {
  return () => { void galya?.flush(); };
}, [location.pathname]);
```

## Vue 3 composable

```ts
import { onMounted, onUnmounted, watch } from "vue";
import { GalyaSDK, galyaDefaultEventsEndpoint } from "@galya/sdk";

export function useGalya(userId: Ref<string>) {
  let galya: GalyaSDK | null = null;

  onMounted(() => {
    galya = new GalyaSDK({
      endpoint: galyaDefaultEventsEndpoint(),
      apiKey: import.meta.env.VITE_GALYA_API_KEY,
      userId: userId.value,
    });
  });

  watch(userId, (id) => galya?.identify(id));

  onUnmounted(() => {
    void galya?.flush();
    galya?.destroy();
  });
}
```

## Infinite scroll

Tag each rendered card. The observer attaches to new DOM nodes as they enter the document. Ensure `data-galya-id` is stable across re-renders.

## SSR considerations

Initialize `GalyaSDK` only on the client (`useEffect` / `onMounted`). Do not import SDK in server components.

## Debug mode

```ts
new GalyaSDK({ /* ... */, debug: true });
```

Logs batch sends and component attachment to console.

## Related skills

- [galya-browser-tracking](../galya-browser-tracking/SKILL.md)
- [galya-capture-signals](../galya-capture-signals/SKILL.md)
- [galya-full-stack-taste-loop](../galya-full-stack-taste-loop/SKILL.md)

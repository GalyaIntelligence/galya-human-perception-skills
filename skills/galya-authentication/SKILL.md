---
name: galya-authentication
description: >-
  Galya API authentication — publishable vs secret keys, workspace vs account
  scope, headers for ingest and REST. Use when configuring env vars, debugging
  401 errors, or choosing key types for browser vs server.
---

# Galya Authentication

## Key types

| Scope | Publishable (browser) | Secret (server) |
|-------|----------------------|-----------------|
| Workspace | `galya_wpub_…` | `galya_wsk_…` |
| Account | `galya_pub_…` | `galya_sk_…` |

**Workspace keys** — bound to one workspace, no extra workspace header.

**Account keys** — shared across workspaces; pass `workspaceId` to target one.

## Where each key works

| Key | Browser ingest | REST API | Admin API |
|-----|----------------|----------|-----------|
| `galya_wpub_…` | Yes | No | No |
| `galya_wsk_…` | No | Yes | No |
| `galya_pub_…` | Yes | No | No |
| `galya_sk_…` | No | Yes | Yes |

Never use secret keys in browser bundles. Never use publishable keys for REST calls.

## Headers by surface

| Surface | Auth header | Workspace scoping |
|---------|-------------|-------------------|
| Browser ingest | `Authorization: Bearer <apiKey>` | `X-Galya-Workspace-Id` for `galya_pub_…` only |
| REST API | `X-API-Key: <apiKey>` | `X-Galya-Workspace-Id` for `galya_sk_…` only |
| Admin API | `X-API-Key: galya_sk_…` | None |

## Environment variables

| Variable | Where | Key type |
|----------|-------|----------|
| `VITE_GALYA_API_KEY` | Browser | Publishable only |
| `VITE_GALYA_WORKSPACE_ID` | Browser | Required for `galya_pub_…` |
| `GALYA_API_KEY` | Server | Secret (`galya_wsk_…` or `galya_sk_…`) |
| `GALYA_WORKSPACE_ID` | Server | Required for `galya_sk_…` |
| `GALYA_ACCOUNT_SECRET` | Server/CI | Account secret for `@galya/admin` |

## SDK initialization

**Browser** (`@galya/sdk`):

```ts
new GalyaSDK({
  endpoint: galyaDefaultEventsEndpoint(),
  apiKey: "galya_wpub_…",       // or galya_pub_…
  userId: "stable-visitor-id",  // required — your app's user id
  workspaceId: "ws_…",          // galya_pub_… only
});
```

**Server** (`@galya/agents`):

```ts
new GalyaApiClient({
  apiKey: process.env.GALYA_API_KEY!,  // galya_wsk_… or galya_sk_…
  workspaceId: process.env.GALYA_WORKSPACE_ID,  // galya_sk_… only
});
```

**Admin** (`@galya/admin`):

```ts
new GalyaAdminClient({
  apiKey: process.env.GALYA_ACCOUNT_SECRET!,  // galya_sk_… only
});
```

## Decision guide

| Building | Use |
|----------|-----|
| Browser signals, one workspace | `galya_wpub_…` |
| Browser signals, many workspaces | `galya_pub_…` + `workspaceId` |
| Server index/search, one workspace | `galya_wsk_…` |
| Server API, many workspaces | `galya_sk_…` + `workspaceId` |
| Provision workspaces from CI | `galya_sk_…` via `@galya/admin` |

## Common 401 causes

| Symptom | Fix |
|---------|-----|
| Secret key in browser | Use publishable key for ingest |
| Publishable key on REST | Use secret key for `api.galya.io` |
| `galya_pub_…` without workspace | Set `workspaceId` in SDK or header |
| Wrong key for host | Ingest and REST use different hosts and key types |

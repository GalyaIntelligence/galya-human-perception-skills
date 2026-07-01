---
name: galya-admin-provisioning
description: >-
  Provision Galya workspaces for multi-tenant SaaS with @galya/admin —
  createWorkspace, tenant API keys, per-workspace isolation. Use when building
  multi-customer platforms or automating workspace setup from CI/CD.
---

# Galya Admin Provisioning

Create isolated workspaces per tenant with `@galya/admin`.

## When to use

| Scenario | Approach |
|----------|----------|
| Single app, one workspace | Dashboard keys — [galya-authentication](../galya-authentication/SKILL.md) |
| SaaS with per-customer isolation | `createWorkspace` per tenant |
| CI/CD tenant onboarding | Admin API from pipeline |

## Install

```bash
npm install @galya/admin @galya/agents
```

Requires **account secret** (`galya_sk_…`) only. Workspace keys cannot call admin routes.

## Create admin client

```ts
import { GalyaAdminClient, GALYA_DEFAULT_API_V1_BASE_URL } from "@galya/admin";

const admin = new GalyaAdminClient({
  apiKey: process.env.GALYA_ACCOUNT_SECRET!,
  baseUrl: GALYA_DEFAULT_API_V1_BASE_URL,
});
```

No `X-Galya-Workspace-Id` header — account secret identifies the organization.

## Create workspace per tenant

```ts
const ws = await admin.createWorkspace({ name: "Acme Corp (prod)" });

console.log("workspace_id:", ws.public_id);           // ws_…
console.log("workspace_secret_key:", ws.workspace_api_key);  // galya_wsk_… — shown once
```

**Store `workspace_api_key` immediately** — encrypted in tenant database or secrets manager.

## List workspaces

```ts
const { workspaces } = await admin.listWorkspaces();
```

## Use tenant workspace

Each tenant backend uses **their** workspace secret — not the account secret:

```ts
import { GalyaApiClient } from "@galya/agents";

const api = new GalyaApiClient({ apiKey: tenant.workspace_api_key });

await api.indexContent({
  content: { url: "https://acme.example/item/1", type: "text", content: "..." },
});
```

## Browser ingest per tenant

Admin API returns **secret** keys only. For browser tracking:

1. Create workspace via admin
2. Generate **publishable** key (`galya_wpub_…`) in dashboard for that workspace
3. Store publishable key with tenant config for front-end SDK

Alternatively use account publishable (`galya_pub_…`) + `workspaceId: ws.public_id`.

## Multi-tenant key matrix

| Key | Scope | Use |
|-----|-------|-----|
| `galya_sk_…` | Account | Admin provisioning only |
| `galya_wsk_…` (per tenant) | Workspace | Tenant server API |
| `galya_wpub_…` (per tenant) | Workspace | Tenant browser ingest |
| `galya_pub_…` + `ws_…` | Account + workspace header | Shared publishable across tenants |

## Provisioning checklist

```
- [ ] createWorkspace on tenant signup
- [ ] Persist public_id and workspace_api_key securely
- [ ] Create publishable key for browser SDK
- [ ] Index tenant catalog with tenant's GalyaApiClient
- [ ] Scope all taste queries to tenant workspace
```

## Related skills

- [galya-authentication](../galya-authentication/SKILL.md)
- [galya-content-indexing](../galya-content-indexing/SKILL.md)
- [galya-full-stack-taste-loop](../galya-full-stack-taste-loop/SKILL.md)

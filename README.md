# galya-human-perception-skills

Public agent skills for integrating Galya, B2B taste infrastructure for ecommerce. Our model, GRWM-JEPA-1, predicts what each customer will buy next from their first session.

Galya indexes a retailer's catalog, captures how shoppers engage with it, and returns search results, reranked candidates, audience types, and predictions conditioned on each shopper's taste. Rankings reflect real engagement signals and product attributes, not text similarity alone, and work from the first session without cookies, logins, or purchase history.

## What these skills teach

Each skill instructs AI coding agents how to integrate Galya using published SDKs and the public REST API. Skills cover:

- **Content indexing** — add catalog items to a workspace
- **Behavior tracking** — capture dwell, scroll, and action signals from the browser
- **Personalized retrieval** — search and rerank relative to a user or entity anchor
- **Agent tools** — wire LLMs to taste-aware `galya_*` function tools
- **Multi-tenant provisioning** — create isolated workspaces per customer

Skills describe **integration and access only**. They do not document internal systems or backend implementation.

## Published packages

| Package | Purpose |
|---------|---------|
| [`@galya/sdk`](https://www.npmjs.com/package/@galya/sdk) | Browser instrumentation and signal batching |
| [`@galya/agents`](https://www.npmjs.com/package/@galya/agents) | REST API client and LLM tool definitions |
| [`@galya/admin`](https://www.npmjs.com/package/@galya/admin) | Workspace provisioning |
| [`@galya/schema`](https://www.npmjs.com/package/@galya/schema) | Shared event and batch types |

## Public API

- REST API: `https://api.galya.io/v1`
- OpenAPI: https://galya.io/openapi.yaml
- Documentation: https://galya.io/docs
- Dashboard: https://galya.io/dashboard

## Skill index

| Skill | Use when |
|-------|----------|
| [galya-perception-taste](skills/galya-perception-taste/) | Understanding Galya's perception-grounded approach and choosing an integration path |
| [galya-taste-concepts](skills/galya-taste-concepts/) | Index vs Taste Graph, structured vs point taste, data flow |
| [galya-getting-started](skills/galya-getting-started/) | First REST API integration in ~15 minutes |
| [galya-authentication](skills/galya-authentication/) | API keys, headers, browser vs server credentials |
| [galya-content-indexing](skills/galya-content-indexing/) | Index single items, link to entities, idempotency |
| [galya-batch-indexing](skills/galya-batch-indexing/) | Large catalog backfills with async batch jobs |
| [galya-browser-tracking](skills/galya-browser-tracking/) | Initialize `@galya/sdk`, DOM attributes, batching |
| [galya-capture-signals](skills/galya-capture-signals/) | Instrument feeds and connect signals to taste profiles |
| [galya-user-entities](skills/galya-user-entities/) | Create users, brands, and custom entity types |
| [galya-personalized-search](skills/galya-personalized-search/) | Taste-relative catalog search |
| [galya-personalized-rerank](skills/galya-personalized-rerank/) | Rerank a fixed candidate list by taste, or score one candidate (`POST /v1/score`) |
| [galya-ai-recommendations](skills/galya-ai-recommendations/) | Recommendation flows with search, rerank, and clusters |
| [galya-explain-ask](skills/galya-explain-ask/) | Natural-language explain and ask for agents |
| [galya-agents-tools](skills/galya-agents-tools/) | `galya_*` LLM tools via `@galya/agents` (includes `galya_score`) |
| [galya-agent-taste-loop](skills/galya-agent-taste-loop/) | End-to-end LLM agent with taste tools |
| [galya-full-stack-taste-loop](skills/galya-full-stack-taste-loop/) | Browser SDK + backend search/rerank |
| [galya-admin-provisioning](skills/galya-admin-provisioning/) | Multi-tenant workspace creation |
| [galya-clusters](skills/galya-clusters/) | Taste segments and cluster affinities |
| [galya-spa-integration](skills/galya-spa-integration/) | React, Vue, and SPA lifecycle patterns |
| [galya-rest-api](skills/galya-rest-api/) | Direct HTTP/curl without TypeScript SDK (search, rerank, score, ask, explain) |
| [galya-schema-types](skills/galya-schema-types/) | Event and signal type reference |

## Installing skills

### Cursor

Copy skill folders into a project's `.cursor/skills/` directory, or into `~/.cursor/skills/` for global availability:

```bash
git clone https://github.com/GalyaTravel/galya-human-perception-skills.git
cp -r galya-human-perception-skills/skills/* ~/.cursor/skills/
```

### Other agent platforms

Each skill is a self-contained `SKILL.md` with YAML frontmatter. Adapt the `name` and `description` fields to the target platform's skill format.

## Canonical integration pattern

```
Browser (@galya/sdk)  →  ingest  →  preferred index  →  catalog
Backend (@galya/agents)  →  api.galya.io  →  index / search / rerank
```

Two hosts, two key types:

- **Publishable keys** (`galya_wpub_…`, `galya_pub_…`) — browser ingest only
- **Secret keys** (`galya_wsk_…`, `galya_sk_…`) — server REST API only

Never expose secret keys in client bundles.

## License

Skills in this repository are provided for public use alongside Galya's published SDKs (MIT).

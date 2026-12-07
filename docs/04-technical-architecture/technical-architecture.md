---
document_id: TA-01
title: Technical Architecture
status: Approved
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - PF-001
  - PS-003
  - PI-01 through PI-07 (v0.9 integration drafts; PR #1)
---

# Objective and scope

Define a secure, low-operations architecture for the MVP. This document records the approved high-level baseline and identifies implementation choices that still require validation. It is not a production implementation specification.

The product analyzes completed activities and presents evidence-based trends. It does not prescribe training or diagnose medical conditions.

# Approved MVP baseline

Use a modular monolith built with Next.js, React, and TypeScript. Use Supabase Auth, PostgreSQL, private Storage, and Postgres-native Queues. Deploy the web application and a bounded Node.js processing endpoint on Vercel. Keep business rules in domain modules and provider integrations behind adapters.

FIT upload is the first usable ingestion path and remains a fallback if Garmin access is delayed or unavailable. Garmin's official API is a separate adapter subject to program approval and provider terms.

```text
Browser
  ├─ authenticated Next.js app (Vercel)
  │    ├─ server routes / server components
  │    └─ bounded Node.js job processor
  └─ direct, authorized upload/download
       └─ private Supabase Storage
              └─ Supabase Postgres
                   ├─ Auth + tenant-scoped domain data
                   ├─ ingestion/job state + durable queue
                   └─ versioned metric and insight outputs
```

# Data flow

1. Authenticate the athlete and authorize an upload to a user-scoped private object path.
2. Upload FIT directly to Storage; do not proxy file bytes through a Vercel Function.
3. Create an ingestion record and enqueue a small job reference in the same database transaction.
4. A Node.js worker retrieves the source object, decodes it, validates fields and writes normalized activity data idempotently.
5. Versioned calculations create metric results and eligible insights without changing source or normalized records.
6. The UI displays import state, provenance, quality, evidence and limitations.

Use Postgres constraints and application idempotency together. A queue's delivery behavior does not remove the need for idempotent processing.

# Component boundaries

| Component | Responsibility | Must not own |
|---|---|---|
| Next.js UI and server routes | Authenticated product flows, query composition, upload authorization, job status | Scientific metric definitions |
| Source adapters | Map FIT/Garmin source fields to canonical inputs while preserving provenance | Cross-source clinical or performance conclusions |
| PostgreSQL | Transactional domain state, tenant isolation, job state, metric/insight records | Unbounded raw time-series archive |
| Private Storage | Original source objects where retained | Public sharing of activity data |
| Node.js worker | Bounded parse/normalize/calculate jobs and retries | Interactive presentation logic |
| Performance Intelligence | Definitions, methods, confidence, abstention and interpretation rules | Parser/runtime or hosting choices |

# Processing and runtime recommendation

Use a durable Supabase Queue for work that must survive request termination. Trigger a bounded Node.js worker in the Next.js deployment, with Supabase Cron as the periodic drain/backstop; optionally invoke the worker immediately after enqueue to reduce latency. Each invocation processes a small bounded batch, records outcome, and leaves failed work retryable. Do not process a whole athlete history in one HTTP request.

The official Garmin FIT JavaScript SDK is published as an ESM package for Node.js 14+; however, its custom Garmin FIT SDK License Agreement is not an OSI open-source license and contains usage/redistribution restrictions. The parser is therefore **In validation** pending legal review of its fit for this customer-facing service. If it is not authorized, select a separately licensed parser and validate it against the representative FIT corpus. After license clearance, run a single compatibility gate for required Node APIs, memory, duration, malformed-file behavior, and field support. If the chosen decoder cannot run within Vercel's limits, move only the worker to a Node-compatible container/runtime; keep the domain contract and Postgres queue.

# Decisions and alternatives

| Decision | Status | Rationale / trade-off |
|---|---|---|
| Modular monolith | Approved | Low operational burden and clear module boundaries; split only after measured bottlenecks |
| Next.js + React + TypeScript | Approved | Fits the web product and server/client requirements |
| Supabase Auth + PostgreSQL + private Storage | Approved | Managed auth, transactional domain store, private object storage and RLS |
| Vercel for web and bounded Node route | Approved for MVP baseline | Simple Git deployment; runtime limits require small jobs and direct object upload |
| Supabase Queues for durable job state | Proposed | Keeps queue with Postgres; uses a beta queue module and adds scheduling/worker operations |
| FIT first, Garmin adapter later | Approved | FIT works without provider approval and can bootstrap historical imports |
| Astryx | In validation | Project direction; beta maturity and compatibility require a small UI prototype |
| Apache ECharts | In validation | Select only if required chart types and accessibility needs justify it |
| Separate services / warehouse | Deferred | No workload evidence justifies their operational and data duplication cost |

# Scaling triggers

Revisit the worker runtime if representative files exceed function CPU/memory/duration limits, imports repeatedly backlog, or parser compatibility fails. Revisit database or analytics storage only after query, storage, and cost measurements show a real constraint. Extract the worker before splitting other product modules.

# Dependencies and open decisions

- PI v0.9 in [PR #1](https://github.com/to-affonso/thecoachapp/pull/1) is an integration draft; use it as the working contract, preserving its statuses.
- Product Strategy's [MVP definition](../01-product-strategy/mvp-definition.md) remains Proposed and leaves first production source and modality coverage open.
- Parser package and representative-file behavior are a finite validation item. **Human/legal blocker:** confirm the official Garmin FIT SDK license permits the intended SaaS use before adopting it; if unresolved or not permitted, choose another parser.
- Retention, consent and deletion policy are proposed in TA-05 and require review before production ingestion.
- Queue/Cron operational choice should be verified against the chosen Supabase and Vercel plans before deployment.

# Completion criteria

This architecture is complete for MVP planning when component boundaries, FIT-first data flow, job lifecycle, security boundary, fallback path, scaling triggers, and unresolved deployment gates are explicit. Production readiness is a later implementation and privacy review gate.

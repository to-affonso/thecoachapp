---
document_id: TA-03
title: Data Model & Database Schema
status: Proposed
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - PI-02
  - PI-05
  - PI-07
  - TA-02
---

# Objective

Define the MVP relational model for ingesting activity data and serving versioned analytics while preserving tenant isolation, provenance and quality. This is a logical schema, not a migration script.

# Modeling rules

- Every athlete-owned row carries `athlete_id` and is protected by RLS.
- Use UTC `timestamptz` for instants; preserve original timezone/offset when supplied.
- Use standard units in normalized records, retaining source units and raw references.
- Absence is `NULL/unknown`, never an invented zero.
- Keep source identifiers and normalized domain identifiers separate.
- Store high-volume samples only when a named MVP analysis/display requires them.
- Use JSONB only for bounded provider-specific metadata or versioned insight payloads; keep common filters and joins in typed columns.
- Foreign keys, unique keys and row-level policies must all include tenant ownership where cross-tenant references could otherwise be formed.

# Logical entities

| Entity | Key fields | Purpose |
|---|---|---|
| `athlete_profiles` | `athlete_id = auth.users.id` | User-owned product settings and locale |
| `data_connections` | `id, athlete_id, provider, state, scopes, consent_version` | Provider authorization and sync state |
| `source_objects` | `id, athlete_id, source_kind, object_key, sha256, received_at, status` | Uploaded FIT or permitted provider payload/file reference |
| `ingestion_jobs` | `id, athlete_id, source_object_id, state, attempts, error_code` | Durable processing lifecycle, safe retry and user-visible status |
| `activities` | `id, athlete_id, modality, sport_type, started_at, elapsed_s` | Canonical completed activity |
| `activity_sources` | `id, athlete_id, activity_id, provider, external_id, source_object_id` | One or more source records linked to a canonical activity |
| `activity_segments` | `id, athlete_id, activity_id, sequence, type, duration_s` | Laps/segments only where useful |
| `observations` | `id, athlete_id, activity_id, metric_key, value, unit, observed_at, source` | Selected measured/estimated source observations |
| `calculation_runs` | `id, athlete_id, algorithm_id, algorithm_version, input_fingerprint, status` | Reproducible run and lineage |
| `metric_results` | `id, athlete_id, run_id, metric_key, value, unit, modality, period` | Source or calculated metric outputs and quality |
| `insights` | `id, athlete_id, run_id, insight_type, conclusion, period, confidence` | Contextual result with limitations and evidence links |
| `insight_evidence` | `athlete_id, insight_id, evidence_kind, evidence_id, role` | Traceability from insight to underlying data/results |

The PI v0.9 output contract is a working draft, not an approved wire format. Map its fields to typed columns; preserve an `output_schema_version` for serialized payloads until the contract is reconciled.

# Relationships

```mermaid
erDiagram
  ATHLETE_PROFILES ||--o{ DATA_CONNECTIONS : owns
  ATHLETE_PROFILES ||--o{ SOURCE_OBJECTS : owns
  SOURCE_OBJECTS ||--o{ INGESTION_JOBS : processed_by
  ATHLETE_PROFILES ||--o{ ACTIVITIES : owns
  ACTIVITIES ||--o{ ACTIVITY_SOURCES : sourced_from
  ACTIVITIES ||--o{ ACTIVITY_SEGMENTS : contains
  ACTIVITIES ||--o{ OBSERVATIONS : contains
  CALCULATION_RUNS ||--o{ METRIC_RESULTS : produces
  CALCULATION_RUNS ||--o{ INSIGHTS : produces
  INSIGHTS ||--o{ INSIGHT_EVIDENCE : supported_by
```

# Constraints and indexes

- Unique `(athlete_id, provider, external_id)` for stable provider activity IDs when present.
- Unique `(athlete_id, sha256)` for byte-identical source files; the same activity from different exports remains linkable, not silently collapsed.
- Unique `(athlete_id, algorithm_id, algorithm_version, input_fingerprint)` for idempotent calculation runs.
- Composite tenant foreign keys such as `(athlete_id, activity_id)` prevent cross-athlete references.
- Index owner plus query dimensions: `(athlete_id, started_at)`, `(athlete_id, modality, started_at)`, `(athlete_id, metric_key, observed_at)`.
- Use partial indexes for non-null external IDs and active job states where query plans justify them.

# RLS and access shape

Enable RLS on every user-data table reachable through the Data API. User-facing queries and writes are scoped to `auth.uid() = athlete_id`; separate policies/grants by operation. Keep queue internals and private system schemas unexposed. Background workers use privileged access only server-side and must validate job ownership and source-object ownership before writes.

# Time-series policy

Do not create a general-purpose table containing every FIT record by default. For MVP, retain activity summary, laps/segments and only samples necessary for an explicitly selected graph or calculation. If those features require dense samples, define retention, sampling interval and expected row volume in a schema amendment before implementation.

# Open design gates

- Confirm exact P0 fields and units against the PI source-of-truth after PR #1 is reviewed/merged.
- Select whether repeated files with different hashes but same likely activity are linked automatically or presented as possible duplicates; default is do not merge automatically.
- Confirm raw-file retention duration and deletion behavior in TA-05 before production.

# Completion criteria

This schema is ready for implementation when all MVP query paths map to entities/keys, tenant ownership is enforced end-to-end, outputs have explicit versioning and null semantics, and no dense time-series storage is included without a named use case.

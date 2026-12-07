---
document_id: TA-04
title: Analytics Engine
status: Proposed
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - PI-03
  - PI-04
  - PI-05
  - PI-06
  - PI-07
  - TA-03
---

# Objective

Specify the technical execution and persistence boundary for Performance Intelligence. Scientific formulas, thresholds, confidence rules and interpretations remain owned by Performance Intelligence.

# Execution pipeline

```text
normalized inputs
  → eligibility / data-quality checks
  → versioned calculation run
  → metric results
  → insight rules (or abstention)
  → evidence links and output
```

Each stage writes a state and bounded error code. Processing is repeatable and idempotent; a retry must not duplicate an activity, metric result or insight. A recalculation creates a new run/version and preserves prior results for audit rather than mutating historical outputs in place.

# Calculation registry

Every calculation/insight implementation registers:

- stable `algorithm_id` and semantic version;
- owner and status (Proposed, In validation, Approved);
- input metric keys, required coverage and units;
- modality and time window;
- method/formula reference owned by PI;
- quality/abstention preconditions;
- output key, unit, precision and payload schema version;
- validation reference and limitations.

Only PI items marked Approved may be exposed as production conclusions. Proposed or In validation outputs can be used in internal evaluation or clearly labeled exploration, subject to product policy.

# Results and lineage

A metric result records value (nullable), unit, modality, period, source/nature, calculation version, input fingerprint, data quality, confidence where defined, and limitations/reference. Preserve measured/source-provided values distinctly from calculated results.

An insight records conclusion, type, context, evidence references, period, confidence, limitations, mode visibility and provenance. Store enough evidence links to re-render or audit the conclusion without copying entire source files into the analytics database.

The confidence of an insight must not exceed the governing PI rule for its inputs. Do not manufacture an aggregate confidence number when PI has not specified one.

# Data sufficiency and abstention

Before running a model, check required field presence, valid ranges, temporal coverage, modality and baseline requirements. If insufficient, create an explicit non-result/abstention reason and the missing-data explanation. Never coerce absent observations to zero or silently drop limitations.

# Recalculation and invalidation

- A changed source/normalization version invalidates dependent runs by input fingerprint.
- Recalculate only affected athlete, metric and time window.
- Keep old runs queryable with superseded status and source snapshot references.
- Use a bounded job, retry with backoff, and quarantine repeated deterministic failures for review.
- Do not use synthetic detector results as production alerts.
- Do not infer causation from temporal association.

# API/output boundary

The UI consumes stable, versioned metric and insight DTOs, not internal SQL rows. The PI-07 schema is a draft; publish only fields already defined there, with schema version and nullable fields. UI modes are presentation-depth selectors, not separate analytics models.

# Monitoring

Track counts and durations by processing stage, retries, abstentions by reason, parser errors, stale jobs, and calculation version. Avoid logging physiological values, precise location, raw payloads, tokens or signed URLs. Metrics should be operational aggregates, not another athlete profile.

# Completion criteria

This engine specification is complete when job lifecycle, versioning, lineage, abstention, recalculation, output contract and production-status gates are explicit. Formula validation and scientific approval remain in Performance Intelligence.

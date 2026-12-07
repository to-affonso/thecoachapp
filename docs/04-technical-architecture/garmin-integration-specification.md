---
document_id: TA-02
title: Garmin Integration Specification
status: In validation
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - TA-01
  - PI-02
  - PI-07
  - Garmin Connect Developer Program access and contract
---

# Objective

Specify how Garmin may enter the product without coupling the canonical activity model to Garmin payloads or making access assumptions.

# Integration position

Garmin is a candidate official provider, not an MVP prerequisite. Build and validate the ingestion pipeline with FIT files first. Do not use unofficial Garmin Connect endpoints or user credential scraping as a product integration.

Garmin's official developer program currently describes Starter business access as limited-capacity, push-only and without historical data. Enterprise describes push or ping/pull, one month or more historical data, and tailored commercial terms. Therefore, an approved account may still not provide the historical backfill needed for early validation. Confirm the exact contract, payloads, quota and display obligations before enabling a production connector.

# Provider adapter

Implement a Garmin adapter that maps approved payloads into the same canonical intake contract used by FIT. Keep provider-specific fields in source metadata or the retained source payload; do not make Garmin field names the canonical schema.

The adapter must preserve:

- provider name and API/data product;
- source user/connection identifier, encrypted tokens and granted scopes;
- provider activity/record ID and event time;
- received time, provider update time and sync cursor;
- original payload reference or source object, where contractually allowed;
- field presence, unit, source method and quality;
- API schema/version and transformation version.

Do not persist Garmin credentials in client storage, URLs, logs or application analytics. Disconnecting revokes future pulls/webhooks as permitted by provider mechanisms.

# Synchronization lifecycle

1. Athlete authorizes Garmin through the approved OAuth or Garmin-specified flow.
2. Store tokens encrypted server-side and record scopes, consent and connection state.
3. Receive provider push notifications or perform approved pull/ping according to contract.
4. Verify webhook authenticity and replay protection before accepting data.
5. Acknowledge the event promptly, then enqueue a small idempotent processing job.
6. Fetch additional data only if the approved product access permits it.
7. Apply provider rate limits, bounded retries and backoff; dead-letter persistent failures for inspection.
8. Store connection health, last successful sync and recoverable error state for the user.
9. On disconnect, stop new ingestion and execute the selected source-data retention/deletion policy.

# FIT-first fallback contract

FIT import uses the same source adapter boundary. Each upload creates a source object and ingestion record; decoding results are normalized into provider-independent activity, segment and selected observation records. Preserve the FIT file hash, parser version and field-quality report. The original FIT may be reprocessed only while it is retained. Garmin publishes an official JavaScript decoder, `@garmin/fitsdk`, supporting Node.js 14+ and ESM. Its package points to a custom FIT SDK License Agreement rather than a standard permissive open-source license; the agreement includes restrictions on use and distribution. Do not adopt it for the customer-facing service until qualified legal review confirms the intended use is within the grant. If not, assess an alternative parser and validate field parity against the corpus.

Deduplication:
- Preferred key: athlete + provider + stable provider activity ID.
- FIT identity: athlete + content hash; optionally propose a probable duplicate using start-time, sport and duration fingerprint.
- Do not silently merge uncertain cross-source matches. Keep source links and expose collision/duplicate status for resolution.

# Data fields and absence

Minimum activity inputs are start time with source timezone/offset, modality/sport, elapsed duration, and source identity. Distance, moving duration, heart rate, power, pace/speed, laps, samples, device and load are nullable and carry units/source-method metadata. Missing values stay unknown. Do not assume a Garmin field exists merely because it is documented in a FIT profile or API.

# Contract, attribution and compliance gates

Before production approval, record:
- exact API products and scopes approved for the business;
- delivery mode, historical window, user capacity, rate limits and recovery behavior;
- permitted storage, derived use, deletion, data-subject request and retention terms;
- Garmin attribution and trademark requirements for each affected UI surface;
- webhook signing, OAuth requirements and security contact/process;
- commercial fees and support commitments.

# Status and completion criteria

**In validation** until official access and terms are confirmed. This document is complete as an integration design when the adapter contract, sync lifecycle, fallback, idempotency and gating checklist are stable. Garmin access itself is an external launch dependency, not a blocker to completing FIT-first architecture or development.

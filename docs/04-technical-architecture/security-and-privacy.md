---
document_id: TA-05
title: Security & Privacy
status: In validation
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - TA-01
  - TA-02
  - TA-03
  - LGPD review before production
---

# Objective

Define technical controls for sensitive sports, physiological and location data. This is an engineering baseline, not a substitute for legal review of controller/processor roles, notices, consent and lawful basis.

# Data classification

| Class | Examples | Default handling |
|---|---|---|
| Account identifiers | Supabase user ID, email | Keep authentication data separate from activity analytics |
| Sensitive activity/health context | HR, HRV, sleep, training history | Athlete-scoped access, minimal collection, no sensitive logs |
| Precise location | GPS points and routes in FIT | Avoid collection unless a named product feature needs it; restrict access and display |
| Source credentials | OAuth refresh/access tokens | Encrypt server-side, least privilege, rotate/revoke |
| Derived analytics | Metrics, confidence, insights | Same tenant protections as underlying athlete data |
| Operational metadata | ingestion state, hashes, errors | No payload values, tokens or location in error text |

# Access controls

- Supabase Auth is the identity source; derive `athlete_id` from the verified identity, never from a client-supplied owner field.
- Enable RLS on every exposed table and write separate least-privilege policies/grants for select, insert, update and delete.
- Keep the Storage bucket private; object paths include the authenticated owner identifier and Storage policies verify it.
- Use short-lived signed upload/download URLs. A signed URL is a bearer capability; never log or share it broadly.
- Keep Supabase secret/service-role keys and Garmin secrets only in server-side secret storage; never ship them to the browser.
- Do not expose queue tables/functions to client roles.
- Background jobs using privileged keys must re-check owner, source object and target activity relationships before writes.
- Use composite tenant foreign keys and RLS together; neither replaces the other.

# Upload and source-file protection

Accept FIT only for the FIT path; validate extension, content structure, size and parse outcome. Write to a randomized, non-public object key. Do not use user-provided filenames as object paths. Use signed direct-to-Storage upload to avoid proxying file bodies through the app server. Apply per-user limits/rate limits and quarantine malformed objects.

# Consent, disconnect and lifecycle

Record provider, requested scopes, consent text/version, granted/revoked time, and source of authorization. On Garmin disconnect, stop future ingestion and revoke/delete tokens; existing records follow the published user choice and retention policy.

**Proposed retention default:** keep the original FIT in a private bucket while the athlete account is active because it supports provenance, correction and reprocessing; allow early deletion of source files without deleting normalized activity if the user chooses; delete all athlete rows, objects, tokens, queue items and derived outputs on account deletion. This proposal requires product/privacy approval and must be reflected in the user-facing notice before real-user launch.

Deletion must be an auditable workflow covering Postgres, Storage, queue/archive tables, backups according to provider capabilities, and any derived records. Do not promise deletion from immutable backups beyond vendor controls; document actual timelines.

# Application security baseline

- Verify authentication at every server route; protect mutations against CSRF where cookie-authenticated.
- Validate all external/provider payloads against schemas and enforce request/job size bounds.
- Apply rate limits to login, upload URL creation, sync, and job retry routes.
- Use secure, HttpOnly, SameSite cookies and a restrictive Content Security Policy.
- Redact secrets and sensitive payloads from logs, tracing, error reporting and support exports.
- Maintain dependency updates, secret rotation, backup/restore procedures and incident response.
- Separate local, staging and production projects; use synthetic or consented data outside production.

# Privacy gates before production

- Confirm the product's LGPD roles, purposes, lawful bases, consent model, notice and data-subject procedures with qualified counsel.
- Set final retention periods and source deletion behavior.
- Verify vendor DPAs, data residency, subprocessors, security posture and incident terms for Vercel, Supabase and Garmin.
- Complete a privacy/security review for precise GPS retention and any third-party analytics.
- Establish user export, correction, deletion and consent withdrawal workflows.

# Completion criteria

This document is complete as an engineering design when ownership, RLS, private storage, privileged-worker controls, secrets, consent metadata, retention proposal and deletion path are explicit. The launch gate is completion of the legal/privacy items above; this does not reopen the architecture work.

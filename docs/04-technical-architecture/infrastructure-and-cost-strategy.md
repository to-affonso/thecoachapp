---
document_id: TA-06
title: Infrastructure & Cost Strategy
status: Proposed
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - TA-01
  - TA-03
  - TA-05
  - expected usage assumptions before launch
---

# Objective

Keep MVP infrastructure small and measurable. Prices and quotas below were checked against vendor documentation on 2026-12-07, are in USD, and exclude tax, currency conversion and usage outside included allowances.

# Environment layout

| Environment | Purpose | Data |
|---|---|---|
| Local | Developer iteration and migration validation | Synthetic or explicitly consented test fixtures |
| Preview/staging | Review integration and end-to-end workflow | Synthetic/de-identified fixtures; no production credentials |
| Production | User accounts and athlete data | Real data after privacy/security launch gates |

Use separate Supabase projects for production and non-production. Keep schema changes in reviewed migrations, apply them forward, and maintain a tested backup/restore procedure before real-user launch. Vercel preview deployments must not point at production athlete data by default.

# Runtime and operations

- Vercel hosts the Next.js web app and a bounded Node.js worker endpoint.
- Supabase provides Auth, PostgreSQL, private Storage, and (proposed) Postgres-native Queues.
- Supabase Cron can invoke the protected worker drain endpoint periodically; the upload path may also trigger immediate processing. Keep batch size and maximum runtime bounded.
- Use the durable queue only for job references and processing state, not FIT bytes or sensitive measurements.
- Monitor database compute, database/storage size, egress, queue age, function duration, failed jobs, and backup health.
- Add a separate worker host only if decoder compatibility, sustained backlog or runtime requirements exceed the managed-function design.

Supabase Edge Functions are not the default FIT parser runtime: their current hosted limits include 256 MB memory and 2 seconds CPU per isolate. The target decoder must be benchmarked in the selected Node.js runtime; if it exceeds the chosen plan limits, extract that worker as the first independent service.

# Upload path

The client uploads directly to private Supabase Storage using user-scoped authorization or a short-lived signed upload URL. This avoids Vercel's 4.5 MB function request/response payload limit. Supabase recommends resumable TUS uploads for files over 6 MB or unreliable networks. Set a per-bucket file limit based on the validated FIT corpus, not the platform maximum.

# Cost envelope

| Service | Current entry reference | Main cost drivers / caveats |
|---|---:|---|
| Vercel Hobby | $0 | Personal/non-commercial use; daily-only cron precision and lower function limits make it unsuitable for time-sensitive processing |
| Vercel Pro | $20/month starting | Required for business/commercial usage; usage-based function, transfer and team charges may apply |
| Supabase Free | $0 | 1 GB Storage, 5 GB egress and 500 MB database size; project may pause after inactivity |
| Supabase Pro | $25/month starting | Compute per project, Storage/egress over quotas, backups and add-ons may add cost |
| GitHub | Existing plan | Repository, Actions minutes/artifacts and private-repo features if applicable |

A rough production service floor is about **$45/month** for one Vercel Pro seat and one Supabase Pro organization/project before taxes and overages. This is not a quote: extra Supabase environments, compute, team seats, backups, domain, observability and traffic can change it. Two separately billed Supabase projects can increase the baseline. Use current pricing pages at procurement time.

For an internal personal prototype, Free/Hobby tiers may suffice within their terms and limits. Do not use Vercel Hobby for a commercial service. A public athlete pilot should have the applicable paid terms and spend caps reviewed before inviting users.

# Cost controls

- Set bucket limits and per-user upload quotas.
- Retain only time-series samples required by MVP features; track original FIT storage separately.
- Avoid repeated full-history recalculation; recalculate by changed input/window and store input fingerprints.
- Set Supabase spend controls and alerts; keep Vercel usage monitoring enabled.
- Review one month of actual usage before raising compute or adding a service.
- Forecast with active users, FIT file count and average size, retained months, reads, egress, calculation frequency, job duration and environment count.

# Deferred infrastructure

Do not introduce a warehouse, Kafka, a dedicated streaming platform, Kubernetes or separate microservices for MVP. Reconsider only when measured workload, compliance, reliability or query needs meet an explicit scaling trigger in TA-01.

# References

- [Vercel pricing](https://vercel.com/pricing)
- [Vercel Function limits](https://vercel.com/docs/functions/limitations)
- [Vercel Hobby plan](https://vercel.com/docs/plans/hobby)
- [Supabase pricing](https://supabase.com/pricing)
- [Supabase billing](https://supabase.com/docs/guides/platform/billing-on-supabase)
- [Supabase Queues](https://supabase.com/docs/guides/queues)
- [Supabase Cron](https://supabase.com/docs/guides/cron)
- [Supabase Edge Function limits](https://supabase.com/docs/guides/functions/limits)
- [Supabase resumable uploads](https://supabase.com/docs/guides/storage/uploads/resumable-uploads)

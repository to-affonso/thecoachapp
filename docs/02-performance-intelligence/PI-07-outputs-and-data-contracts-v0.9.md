---
document_id: PI-07
title: Performance Intelligence — Outputs & Data Contracts
status: Proposed
version: 0.9
last_updated: 2026-12-07
owner: Performance Intelligence
source_status: Integration draft; original source document inaccessible
---

# Objetivo

Definir saídas estáveis para a aplicação, UX e domínios consumidores.

Metric output inclui metric_id, value, unit, modality, period, source, lineage, calculation_version, quality, confidence e limitations. Insight output inclui insight_id, type, conclusion, evidence, period, context, confidence, limitations, mode_visibility e provenance. Event output inclui event_id, tenant-isolated athlete reference, occurred_at, modality, source, schema_version, raw_reference, normalized_payload e quality.

Unknown não é zero. Mudanças incompatíveis exigem nova versão. Campos calculados não apagam origem. Consentimento, isolamento e minimização são obrigatórios.

## Limitação de governança

Este documento é um draft de integração. Não substitui o documento-fonte original; fórmulas, prioridades, nomes de campos e decisões devem ser reconciliados antes de status Approved.

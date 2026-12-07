---
document_id: PS-006
title: Product Strategy Traceability Matrix
status: Proposed
version: 0.2
last_updated: 2026-12-07
owner: Product Strategy
dependencies:
  - PF-001
  - PI-001
  - Technical Architecture
---

# Product Strategy Traceability Matrix

## Objetivo

Conectar a intenção estratégica à execução, permitindo identificar capacidades sem requisito, requisitos sem evidência, métricas sem evento e entregas sem justificativa.

A matriz é uma estrutura de auditoria. Os FRs e User Stories estão consolidados, mas permanecem Proposed até a revisão cruzada.

## Documentos de origem

- [Functional Requirements](functional-requirements.md) — FR-01 a FR-14.
- [User Stories & Acceptance Criteria](user-stories-and-acceptance-criteria.md) — US-01 a US-17.
- [Product Analytics Specification](product-analytics-specification.md).
- [MVP Definition](mvp-definition.md).
- [Product Roadmap](product-roadmap.md).

## Cadeia de rastreabilidade

Objetivo → Capacidade → Requisito → User Story → Métrica/Dado → Evento Analytics → Épico → Entrega

| Objetivo / problema | Capacidade | Requisito / história | Métrica ou dado | Analytics | Épico / entrega | Estado |
|---|---|---|---|---|---|---|
| Reduzir fragmentação | Data & Settings | FR-01 a FR-03; US-01 a US-03 | Cobertura, origem, qualidade | Conexão, sincronização, cobertura | Ingestão confiável | Parcial |
| Compreender evolução | Overview / Performance | FR-05 e FR-06; US-04 a US-06 | Indicadores de evolução e período | Overview, tendência, detalhe de métrica | Visão de performance | Parcial |
| Entender o treino | Training | FR-03, FR-04 e FR-12; US-07 a US-10 | Atividades, contexto e comparabilidade | Histórico, detalhe, comparação | Histórico e investigação | Parcial |
| Relacionar carga e recuperação | Recovery | FR-07 e FR-08; US-11 e US-12 | Baseline, qualidade e cobertura | Carga, recuperação, baseline | Contexto de recuperação | Dependente de PI |
| Encontrar padrões | Insights | FR-09 a FR-11; US-13 a US-15 | Evidências, confiança e limitações | Insight, evidência, limitações, feedback | Camada de insights | Dependente de PI |
| Suportar múltiplas modalidades | Performance / Training | FR-04, FR-05 e FR-13; US-06 e US-16 | Modalidade, unidade e metodologia | Segmentação por modalidade | Inteligência multisport | Dependente de PI |
| Aprofundar progressivamente | Modos de experiência | FR-14; US-17 | Uso e compreensão por modo | mode_changed, metric_detail_viewed | Profundidade progressiva | Parcial |

## Lacunas atuais

- Revisar FRs e User Stories contra os documentos completos de Performance Intelligence.
- Confirmar nomes finais de métricas, outputs, disponibilidade e critérios de confiança.
- Confirmar contratos e eventos com Technical Architecture.
- Definir quais capacidades entram no MVP e quais ficam posteriores.
- Consolidar épicos e entregas do roadmap.
- Validar a definição operacional de Athlete Understanding Events.

## Regra de atualização

Toda nova capacidade ou requisito deve indicar:

- problema ou objetivo de origem;
- evidência e dados necessários;
- dependências metodológicas e técnicas;
- critério de aceite;
- evento ou sinal de sucesso;
- épico ou entrega correspondente.

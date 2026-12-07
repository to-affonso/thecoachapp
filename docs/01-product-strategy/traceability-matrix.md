---
document_id: PS-006
title: Product Strategy Traceability Matrix
status: Proposed
version: 0.1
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

A matriz abaixo é uma primeira estrutura de auditoria. IDs e referências que ainda não estão versionados no repositório permanecem explicitamente pendentes.

## Cadeia de rastreabilidade

Objetivo → Capacidade → Requisito → User Story → Métrica/Dado → Evento Analytics → Épico → Entrega

| Objetivo / problema | Capacidade | Requisito / história | Métrica ou dado | Analytics | Épico / entrega | Estado |
|---|---|---|---|---|---|---|
| Reduzir fragmentação | Data & Settings | Conectar fonte, importar e acompanhar sincronização | Cobertura, origem, qualidade | A definir | Ingestão confiável | Parcial |
| Compreender evolução | Overview / Performance | Síntese atual e evolução por modalidade | Indicadores de evolução e período | A definir | Visão de performance | Parcial |
| Entender o treino | Training | Histórico, detalhe e comparação de atividades | Atividades, contexto e comparabilidade | A definir | Histórico e investigação | Parcial |
| Relacionar carga e recuperação | Recovery | Acompanhar recuperação e relações com carga | Baseline, qualidade e cobertura | A definir | Contexto de recuperação | Dependente de PI |
| Encontrar padrões | Insights | Insights descritivos, comparativos, temporais e correlacionais | Evidências, confiança e limitações | A definir | Camada de insights | Dependente de PI |
| Suportar múltiplas modalidades | Performance / Training | Análise por modalidade sem misturar escalas | Modalidade, unidade e metodologia | A definir | Inteligência multisport | Dependente de PI |
| Aprofundar progressivamente | Modos de experiência | Entender, Investigar e Correlacionar | Uso e compreensão por modo | A definir | Profundidade progressiva | Parcial |

## Lacunas atuais

- Os documentos detalhados de FR-01 a FR-14 e US-01 a US-17 não estão presentes nesta árvore observada.
- A taxonomia definitiva de eventos ainda não está documentada.
- Os contratos e outputs completos de Performance Intelligence precisam estar disponíveis para fechar as linhas dependentes.
- É necessário cruzar a matriz com Technical Architecture antes de aprovar o PRD.
- É necessário definir DoR e DoD.

## Regra de atualização

Toda nova capacidade ou requisito deve indicar:

- problema ou objetivo de origem;
- evidência e dados necessários;
- dependências metodológicas e técnicas;
- critério de aceite;
- evento ou sinal de sucesso;
- épico ou entrega correspondente.

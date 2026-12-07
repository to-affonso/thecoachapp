---
document_id: PI-02
title: Performance Intelligence — Data Availability, Provenance & Quality Matrix
status: Proposed
version: 0.9
last_updated: 2026-12-07
owner: Performance Intelligence
source_status: Integration draft; original source document inaccessible
---

# Objetivo

Definir disponibilidade, linhagem e qualidade do dado.

## Camadas

Raw preserva arquivo/payload original; Normalized aplica campos canônicos, unidade, timezone e modalidade; Calculated registra derivação e versão; Interpreted registra insight, evidências, período, confiança e limitações.

## Matriz mínima

| Domínio | Dados utilizáveis | Condição |
|---|---|---|
| Activity | duração, distância, modalidade | timestamp e origem |
| Physiology | FC, HRV e outros sensores | validade e baseline |
| Load | carga da fonte ou cálculo | método identificado |
| Recovery | sono, HRV e contexto | cobertura e qualidade |
| Strength | Active/Rest e duração | não assumir peso/repetições |
| Planned | treino programado | fonte e sincronização |

Ausência é unknown, não zero. Agregação multisport exige camada explícita de exposição.

## Limitação de governança

Este documento é um draft de integração. Não substitui o documento-fonte original; fórmulas, prioridades, nomes de campos e decisões devem ser reconciliados antes de status Approved.

---
document_id: PS-010
title: Functional Requirements
status: Proposed
version: 0.1
last_updated: 2026-12-07
owner: Product Strategy
dependencies:
  - PS-007
  - PI-001
  - Technical Architecture
---

# Functional Requirements

## Escopo

Consolidação inicial dos 14 requisitos funcionais desenvolvidos na conversa de Product Strategy. Os requisitos definem comportamento de produto; fórmulas, modelos e contratos técnicos pertencem às áreas responsáveis.

## Regras transversais

- Dados medidos, estimados, calculados e interpretados devem ser distinguíveis.
- Ausência de dados não equivale a ausência de treinamento ou recuperação inadequada.
- Métricas devem exibir período, unidade, origem e qualidade quando aplicável.
- Correlação não deve ser apresentada como causalidade.
- Cargas de modalidades diferentes não devem ser somadas indiscriminadamente.
- O produto não prescreve treinos nem realiza diagnósticos médicos.
- Todo requisito deve ser rastreável às métricas, dados e eventos necessários.

## FR-01 — Conexão de fontes de dados

**Objetivo:** permitir que o atleta conecte fontes esportivas suportadas.

**Comportamento:** listar fontes, iniciar autorização, comunicar estado da conexão, explicar tipos de dados importáveis e preservar dados já importados em caso de falha.

**Dependências:** Technical Architecture; disponibilidade e autorização da fonte.

## FR-02 — Sincronização e cobertura do histórico

**Objetivo:** informar se os dados estão atualizados e quais períodos e modalidades estão disponíveis.

**Comportamento:** exibir última sincronização, falhas, cobertura, lacunas e possíveis duplicidades. Não apresentar dados antigos como atuais.

**Dependências:** Technical Architecture; regras de qualidade e disponibilidade de dados.

## FR-03 — Histórico consolidado de atividades

**Objetivo:** permitir consulta do histórico de atividades realizadas.

**Comportamento:** filtrar por período e modalidade, identificar fonte, preservar campos ausentes e distinguir atividades realizadas, importadas e programadas.

**Dependências:** normalização, deduplicação e modelo de dados.

## FR-04 — Comparação de atividades

**Objetivo:** ajudar o atleta a compreender diferenças entre sessões.

**Comportamento:** selecionar atividades, apresentar somente indicadores comparáveis, contextualizar duração, percurso, condições e modalidade e explicar incompatibilidades.

**Restrições:** uma comparação isolada não prova evolução; ausências não são zeros.

**Dependências:** regras de comparabilidade de Performance Intelligence.

## FR-05 — Evolução por modalidade

**Objetivo:** mostrar como performance e capacidades evoluem no histórico individual.

**Comportamento:** selecionar período, exibir tendências, diferenciar variações pontuais, contextualizar com treinamento e distinguir evolução observada de estimada.

**Dependências:** métricas e modelos de Performance Intelligence.

## FR-06 — Overview da condição atual

**Objetivo:** oferecer síntese compreensível do momento esportivo.

**Comportamento:** destacar mudanças relevantes, apresentar informações disponíveis de treino, performance e recuperação, permitir aprofundamento e comunicar insuficiência de dados.

**Restrições:** Overview consome outputs; não cria classificação própria sem metodologia.

## FR-07 — Acompanhamento da carga de treinamento

**Objetivo:** permitir compreensão da distribuição e evolução da carga.

**Comportamento:** exibir carga ao longo do tempo, distribuição por modalidade, origem e metodologia, contribuição das atividades e limitações.

**Restrições:** métricas de fabricantes não são equivalentes automaticamente a modelos próprios; nenhuma métrica isolada prediz lesão.

**Dependências:** modelos de carga de Performance Intelligence.

## FR-08 — Acompanhamento da recuperação

**Objetivo:** permitir investigação de indicadores de recuperação e suas tendências individuais.

**Comportamento:** exibir indicadores, baseline quando aplicável, qualidade, cobertura e relação temporal com treinamento.

**Restrições:** HRV considera baseline e qualidade; sono de wearable é estimativa; não há diagnóstico nem causalidade presumida.

## FR-09 — Insights contextualizados

**Objetivo:** transformar dados em conclusões compreensíveis e rastreáveis.

**Comportamento:** apresentar insights descritivos, comparativos, temporais e correlacionais com conclusão, evidências, período, confiança, limitações e navegação para a origem.

**Restrições:** não gerar insight sem requisitos mínimos de dados; não duplicar conclusões; não converter correlação em causalidade.

## FR-10 — Comparação entre períodos

**Objetivo:** avaliar mudanças entre períodos do histórico.

**Comportamento:** selecionar períodos, apresentar diferenças absolutas e relativas quando aplicáveis, cobertura, mudanças metodológicas e contexto de treinamento.

**Restrições:** períodos e definições precisam ser comparáveis.

## FR-11 — Investigação de relações entre indicadores

**Objetivo:** permitir explorar relações entre treino, carga, recuperação e performance.

**Comportamento:** exibir séries temporais, janela, cobertura, evidências e limitações; identificar associação positiva, negativa ou não observável.

**Restrições:** respeitar matching, amostra e qualidade; não inferir causalidade.

**Dependências:** Exposure-Response Matching e validação de Performance Intelligence.

## FR-12 — Treinamentos programados

**Objetivo:** consultar treinos planejados em fontes externas e relacioná-los às atividades realizadas.

**Comportamento:** distinguir planejado, realizado e importado; mostrar origem; identificar correspondências, ambiguidades e ausências.

**Restrições:** o produto não cria nem altera prescrições; ambiguidade não vira correspondência certa.

## FR-13 — Análise de musculação

**Objetivo:** analisar sessões de musculação com metodologia própria.

**Comportamento:** apresentar exercícios, séries, repetições, carga, frequência e indicadores compatíveis quando disponíveis.

**Restrições:** não converter automaticamente musculação em TSS ou carga aeróbica; não estimar intensidade sem método documentado.

## FR-14 — Profundidade progressiva da experiência

**Objetivo:** permitir diferentes níveis de compreensão sem perda de contexto.

**Comportamento:** oferecer Entender, Investigar e Correlacionar; ajustar linguagem e densidade; permitir aprofundamento individual; preservar filtros, período, modalidade e histórico.

**Restrições:** modos são camadas de apresentação, não produtos ou cálculos diferentes.

## Critério transversal de aceite

Cada requisito somente pode ser considerado implementável quando dados, método, origem, qualidade, estados de ausência e dependências estiverem identificados.

---
document_id: PS-002
title: Product Metrics & KPIs
status: Proposed
version: 0.1
last_updated: 2026-12-07
owner: Product Strategy
dependencies:
  - PF-001
  - PI-001
  - Technical Architecture
---

# Product Metrics & KPIs

## Objetivo

Definir como avaliaremos se o produto está entregando compreensão, confiança e utilidade para o atleta. Este documento propõe categorias e indicadores; não define metas numéricas nem substitui as metodologias de Performance Intelligence.

## Princípios

- Medir valor compreendido, não apenas volume de telas ou eventos.
- Separar métricas de negócio, produto, dados e performance esportiva.
- Interpretar resultados por modalidade, maturidade do atleta e cobertura dos dados.
- Não usar um KPI isolado como prova de evolução esportiva.
- Registrar origem, fórmula, periodicidade, qualidade e limitações de cada métrica.
- Evitar metas antes de observar comportamento real e estabelecer baseline.

## Áreas de medição

### 1. Ativação e cobertura

Pergunta: o atleta conseguiu chegar a um estado em que o produto pode analisar seu histórico?

Indicadores candidatos:

- Conexão de uma fonte de dados suportada.
- Primeira sincronização concluída.
- Período e modalidades identificados.
- Percentual de atividades importadas com sucesso.
- Presença de lacunas, duplicidades ou dados insuficientes.

Esses indicadores medem disponibilidade e confiabilidade do contexto, não performance esportiva.

### 2. Utilidade da análise

Pergunta: o atleta consegue compreender e investigar o próprio histórico?

Indicadores candidatos:

- Uso recorrente do Overview.
- Acesso a detalhes de atividades.
- Consulta de evolução por modalidade.
- Uso de comparação entre atividades ou períodos.
- Exploração de indicadores de carga, recuperação e insights.
- Retorno ao produto após nova sincronização.

Eventos de uso devem ser interpretados junto com qualidade e cobertura dos dados.

### 3. Compreensão e confiança

Pergunta: o atleta entende o que foi apresentado e confia na explicação?

Indicadores candidatos:

- Avaliação explícita de utilidade ou compreensão.
- Identificação da origem de uma métrica.
- Abertura de evidências e limitações de um insight.
- Taxa de insights ignorados, descartados ou marcados como inadequados.
- Solicitações de correção de dados ou explicação.

Uma interação não prova compreensão. Pesquisas qualitativas e testes de usabilidade continuam necessários.

### 4. Qualidade dos insights

Pergunta: os insights são relevantes, explicáveis e sustentados pelos dados?

Indicadores candidatos:

- Percentual de insights com evidência rastreável.
- Percentual de insights com período, confiança e limitações.
- Cobertura mínima atendida antes da geração.
- Consistência entre insight e métricas de origem.
- Feedback do atleta sobre relevância.
- Incidentes de interpretação incorreta ou excesso de confiança.

Regras finais dependem dos contratos e critérios de Performance Intelligence.

### 5. Saúde do produto

Pergunta: o produto funciona de modo confiável e sustentável?

Indicadores candidatos:

- Sucesso de sincronizações.
- Latência entre atividade disponível e análise.
- Erros de ingestão e processamento.
- Duplicidades detectadas.
- Disponibilidade dos fluxos essenciais.
- Retenção e frequência de uso, sempre contextualizadas pelo estágio do produto.

## O que não será tratado como KPI isolado

- Aumento de volume de treino.
- Uma métrica de carga sem metodologia e modalidade.
- Uma leitura isolada de HRV ou sono.
- ACWR como predição de lesão.
- Número bruto de insights exibidos.
- Tempo de tela como sinônimo de valor.

## Dependências e questões em aberto

- Definir eventos e data contracts na Technical Architecture.
- Incorporar fórmulas e critérios de qualidade de Performance Intelligence.
- Estabelecer baselines após dados reais de uso.
- Definir metas somente depois de observar a linha de base.
- Validar se os indicadores realmente representam compreensão e utilidade.

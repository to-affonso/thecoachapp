---
document_id: PS-003
title: MVP Definition
status: Proposed
version: 0.1
last_updated: 2026-12-07
owner: Product Strategy
dependencies:
  - PF-001
  - PS-002
  - PI-001
  - Technical Architecture
---

# MVP Definition

## Objetivo

Validar se o Endurance Intelligence ajuda um atleta a transformar seu histórico de atividades em compreensão contextualizada sobre evolução, carga, recuperação e performance.

O MVP é uma hipótese de escopo para validação, não um compromisso de entrega.

## Hipótese central

Atletas obtêm valor quando conseguem conectar dados, visualizar um histórico confiável e receber conclusões explicáveis sobre o próprio contexto — sem precisar interpretar métricas isoladas.

## Capacidades essenciais

### 1. Conexão e ingestão inicial

- Conectar uma fonte de dados suportada ou importar arquivos de desenvolvimento.
- Identificar a origem de cada registro.
- Preservar dados brutos e metadados necessários.
- Informar estado da sincronização, cobertura e falhas.
- Evitar duplicidades silenciosas.

A fonte inicial, escopo de campos e estratégia de sincronização dependem de Technical Architecture e validação da integração.

### 2. Histórico consolidado

- Consultar atividades por período e modalidade.
- Exibir dados disponíveis sem preencher ausências artificialmente.
- Diferenciar dados de origem, normalizados e calculados.
- Identificar lacunas e qualidade da cobertura.

### 3. Visão de performance

- Apresentar uma síntese inicial do momento do atleta.
- Mostrar evolução por modalidade quando houver histórico suficiente.
- Permitir aprofundamento até as atividades e indicadores de origem.
- Explicitar quando a evidência não for suficiente.

### 4. Investigação de treino

- Consultar detalhes de uma atividade.
- Comparar atividades somente quando forem metodologicamente comparáveis.
- Investigar carga quando houver modelo documentado.
- Não somar escalas incompatíveis entre modalidades.

### 5. Recuperação e insights

- Exibir indicadores de recuperação disponíveis com origem e qualidade.
- Considerar baseline individual quando aplicável.
- Apresentar insights descritivos, comparativos e temporais quando sustentados.
- Mostrar período, evidências, confiança e limitações.
- Tratar relações entre indicadores como associações, não causalidade.

## Fora do MVP

- Prescrição ou criação de treinos.
- Diagnóstico médico.
- Promessa de previsão de lesão.
- Índices compostos sem fórmula e validação documentadas.
- Conversão automática de musculação em carga aeróbica.
- Correlações avançadas que dependam de amostra insuficiente.
- Suporte amplo a todas as fontes antes de validar o fluxo principal.
- Roadmap de funcionalidades não sustentadas por dados reais de uso.

## Critérios de evidência para avançar

O MVP só deve ser considerado demonstrado quando houver evidência de que:

1. O atleta consegue conectar ou importar dados sem perder rastreabilidade.
2. O histórico apresentado é compreensível e comunica lacunas.
3. As conclusões podem ser rastreadas até dados e métodos.
4. O atleta consegue investigar uma conclusão sem perder contexto.
5. O produto evita interpretações quando a qualidade é insuficiente.
6. A experiência não induz o usuário a tratar associação como causalidade.
7. O uso recorrente é acompanhado por percepção de utilidade, não somente por eventos de interface.

## Dependências críticas

- Metodologias e critérios de confiança de Performance Intelligence.
- Contratos de dados e modelo de ingestão da Technical Architecture.
- Disponibilidade e autorização das fontes de dados.
- Pesquisa com atletas e validação de usabilidade.
- Definição posterior de metas a partir dos baselines de Product Metrics & KPIs.

## Questões em aberto

- Qual fonte será o primeiro caminho de produção?
- Quais modalidades terão cobertura inicial?
- Qual conjunto mínimo de indicadores pode sustentar uma conclusão confiável?
- Qual nível de funcionalidade de musculação cabe no primeiro ciclo?
- Quais evidências definem passagem de hipótese para decisão aprovada?

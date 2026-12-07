---
document_id: PS-011
title: User Stories and Acceptance Criteria
status: Proposed
version: 0.1
last_updated: 2026-12-07
owner: Product Strategy
dependencies:
  - PS-010
  - PS-006
  - PI-001
  - Technical Architecture
---

# User Stories & Acceptance Criteria

## Nota de consolidação

Este documento consolida as 17 histórias de usuário estruturadas na conversa de Product Strategy. Elas permanecem Proposed até a revisão cruzada com Performance Intelligence e Technical Architecture.

## Jornada A — Onboarding & Data Connection

### US-01 — Conectar fonte de dados

Como atleta, quero conectar minhas fontes esportivas para consolidar meu histórico.

Critérios:

- visualizar fontes suportadas;
- iniciar autorização válida;
- identificar conexão ativa, pendente ou com erro;
- saber quais dados podem ser importados;
- não perder histórico em caso de falha.

### US-02 — Compreender cobertura do histórico

Como atleta, quero saber quais períodos e modalidades estão disponíveis.

Critérios:

- identificar período coberto;
- visualizar modalidades encontradas;
- identificar lacunas relevantes;
- não interpretar ausência de dados como ausência de treino;
- considerar cobertura nas análises.

### US-03 — Acompanhar sincronização

Como atleta, quero saber se meus dados estão atualizados.

Critérios:

- visualizar última sincronização bem-sucedida;
- identificar falhas e limitações;
- não tratar dados antigos como atuais;
- não criar duplicidades silenciosas.

## Jornada B — Understand My Performance

### US-04 — Compreender minha condição atual

Como atleta, quero entender meu momento sem interpretar dezenas de métricas isoladas.

Critérios:

- receber síntese baseada nos dados disponíveis;
- visualizar evidências;
- identificar período analisado;
- aprofundar cada informação;
- ser informado quando os dados forem insuficientes.

### US-05 — Acompanhar minha evolução

Como atleta, quero visualizar como minha performance evoluiu.

Critérios:

- acompanhar indicadores por modalidade;
- selecionar períodos;
- diferenciar variação pontual de tendência;
- relacionar mudanças ao histórico;
- não receber afirmações sem evidência suficiente.

### US-06 — Investigar evolução multisport

Como atleta de múltiplas modalidades, quero compreender a contribuição de cada modalidade.

Critérios:

- visualizar modalidades separadamente;
- preservar definições e escalas;
- mostrar relações somente quando sustentadas;
- não somar cargas incompatíveis.

## Jornada C — Explore My Training

### US-07 — Consultar histórico de atividades

Como atleta, quero consultar minhas atividades em um histórico consolidado.

Critérios:

- filtrar por período e modalidade;
- identificar fonte;
- preservar dados ausentes;
- tratar duplicidades conforme regras documentadas.

### US-08 — Investigar uma atividade

Como atleta, quero compreender uma sessão específica.

Critérios:

- visualizar indicadores aplicáveis;
- distinguir dados originais e calculados;
- acessar limitações de qualidade;
- navegar para análises relacionadas.

### US-09 — Comparar sessões

Como atleta, quero comparar sessões semelhantes.

Critérios:

- selecionar sessões;
- verificar comparabilidade;
- ocultar indicadores incompatíveis;
- explicitar contexto relevante;
- não presumir evolução por uma única sessão.

### US-10 — Relacionar planejamento e execução

Como atleta, quero consultar treinos programados e identificar o que foi realizado.

Critérios:

- distinguir planejado e realizado;
- identificar origem do planejamento;
- não apresentar correspondência ambígua como certa;
- não criar ou alterar prescrições.

## Jornada D — Understand My Recovery

### US-11 — Acompanhar recuperação

Como atleta, quero acompanhar indicadores de recuperação e suas variações.

Critérios:

- visualizar indicadores individualmente;
- usar baseline quando aplicável;
- comunicar qualidade e cobertura;
- relacionar temporalmente com treino sem afirmar causalidade;
- não apresentar diagnóstico.

### US-12 — Investigar carga e fadiga

Como atleta, quero compreender minha carga e possíveis sinais de fadiga no contexto do meu histórico.

Critérios:

- identificar metodologia e período;
- visualizar distribuição por modalidade;
- acessar atividades que contribuíram;
- não somar escalas incompatíveis;
- não tratar indicador isolado como predição de lesão.

## Jornada E — Discover Insights

### US-13 — Receber insights contextualizados

Como atleta, quero receber conclusões relevantes sustentadas pelos meus dados.

Critérios:

- visualizar conclusão compreensível;
- identificar período e evidências;
- acessar confiança e limitações;
- navegar até a origem;
- não receber insight quando os dados não sustentarem a interpretação.

### US-14 — Comparar períodos

Como atleta, quero comparar períodos do meu histórico.

Critérios:

- selecionar períodos;
- visualizar diferenças absolutas e relativas quando aplicáveis;
- identificar diferenças de cobertura;
- reconhecer mudanças metodológicas;
- não concluir melhora ou piora sem sustentação.

## Jornada F — Explore Advanced Analysis

### US-15 — Investigar relações entre indicadores

Como atleta, quero investigar relações entre treinamento, recuperação e performance.

Critérios:

- selecionar indicadores suportados;
- visualizar janela e período;
- acessar evidências e cobertura;
- distinguir associação de causalidade;
- não receber conclusão com amostra ou qualidade insuficientes.

### US-16 — Analisar musculação

Como atleta que pratica musculação, quero acompanhar minha evolução nessa modalidade.

Critérios:

- visualizar sessões e exercícios disponíveis;
- acompanhar séries, repetições e carga quando disponíveis;
- comparar exercícios em contexto compatível;
- respeitar diferenças de equipamento e execução;
- não converter automaticamente em carga aeróbica.

### US-17 — Alternar profundidade da experiência

Como atleta, quero escolher quanto detalhe desejo ver.

Critérios:

- alternar entre Entender, Investigar e Correlacionar;
- ajustar linguagem e densidade;
- aprofundar métricas individualmente em qualquer modo;
- preservar filtros, período, modalidade e contexto;
- manter os mesmos dados e cálculos;
- retornar à visão simples sem perder a investigação.

## Regras comuns de aceite

- Cada história deve indicar dados, origem, período e qualidade necessários.
- Estados vazios, falhas, ausência e insuficiência devem ser tratados.
- Critérios científicos dependem dos documentos de Performance Intelligence.
- Critérios técnicos e contratos dependem de Technical Architecture.
- Toda história deve ser rastreável ao requisito funcional correspondente e a uma entrega.

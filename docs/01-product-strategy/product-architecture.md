---
document_id: PS-007
title: Product Architecture
status: Proposed
version: 0.1
last_updated: 2026-12-07
owner: Product Strategy
dependencies:
  - PF-001
  - PI-001
---

# Product Architecture

## Objetivo

Definir os domínios funcionais e as responsabilidades de produto do Endurance Intelligence. Este documento não define navegação, layout, arquitetura de software ou contratos técnicos.

## Domínios

### Overview

Visão consolidada da condição atual, tendências e mudanças relevantes.

Responsabilidades:

- sintetizar o momento atual;
- priorizar conclusões relevantes;
- contextualizar período, cobertura e confiança;
- encaminhar para investigação detalhada.

O Overview consome outputs de outros domínios e não cria métricas próprias.

### Training

Atividades realizadas, atividades programadas, histórico e análise das sessões.

Responsabilidades:

- consultar o histórico;
- exibir detalhes de atividades;
- diferenciar planejado, realizado e importado;
- permitir comparações quando houver compatibilidade;
- preservar a origem dos dados.

### Performance

Evolução, condicionamento, eficiência e tendências por modalidade.

Responsabilidades:

- apresentar evolução individual;
- respeitar modalidade, escala e metodologia;
- distinguir observação de estimativa;
- contextualizar mudanças com histórico suficiente.

### Recovery

Fadiga, recuperação, HRV, sono e relações com carga.

Responsabilidades:

- apresentar indicadores disponíveis;
- considerar baseline individual quando aplicável;
- comunicar qualidade e cobertura;
- evitar diagnósticos e causalidade indevida.

### Insights

Camada transversal de interpretação descritiva, comparativa, temporal e correlacional.

Responsabilidades:

- transformar outputs em conclusões compreensíveis;
- apresentar evidências, período, confiança e limitações;
- permitir rastreamento até dados e métricas;
- não gerar conclusões quando os requisitos mínimos não forem atendidos.

### Data & Settings

Fontes de dados, integrações, sincronização e configurações.

Responsabilidades:

- conectar fontes suportadas;
- comunicar estado e falhas de sincronização;
- exibir cobertura e qualidade;
- gerenciar preferências, consentimento e configurações;
- preservar isolamento entre usuários.

## Capacidades transversais

### Modos de experiência

- **Entender** — síntese, linguagem simples e indicadores principais.
- **Investigar** — relações entre carga, fadiga, recuperação e eficiência.
- **Correlacionar** — modelos, fórmulas e análises avançadas.

Os modos alteram apresentação e profundidade, não dados, cálculos ou histórico.

### Métricas centralizadas

As métricas são definidas por metodologia e podem aparecer em mais de um domínio. A interface não deve redefinir uma métrica de forma local ou contraditória.

### Multisport

Modalidades mantêm suas definições, escalas e limitações próprias. Relações entre modalidades só aparecem quando sustentadas por metodologia adequada.

### Musculação

Musculação possui análises próprias. Sessões não são convertidas automaticamente em carga aeróbica.

## Relações entre domínios

- Data & Settings fornece dados e metadados para Training, Performance, Recovery e Insights.
- Training fornece contexto de execução para Performance e Recovery.
- Performance e Recovery fornecem outputs para Insights.
- Overview agrega conclusões e indicadores dos demais domínios.
- Todos os domínios devem expor origem, período, qualidade e limitações quando aplicável.

## Limites

- A arquitetura funcional não prescreve treinos.
- O produto não realiza diagnósticos médicos.
- A arquitetura não aprova fórmulas ou modelos fisiológicos.
- Detalhes de integração, armazenamento e processamento pertencem à Technical Architecture.

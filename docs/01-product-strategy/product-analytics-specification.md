---
document_id: PS-009
title: Product Analytics Specification
status: Proposed
version: 0.1
last_updated: 2026-12-07
owner: Product Strategy
dependencies:
  - PS-002
  - PS-006
  - Technical Architecture
  - PI-001
---

# Product Analytics Specification

## Objetivo

Definir como o produto medirá adoção, compreensão e valor entregue sem confundir interação de interface com evolução esportiva.

A especificação é de produto. O transporte, armazenamento, consentimento técnico e implementação dos eventos pertencem à Technical Architecture.

## North Star Metric

### Athlete Understanding Events

Unidade proposta: evento em que o atleta acessa uma conclusão ou análise, consulta sua evidência ou contexto e realiza uma ação de aprofundamento ou confirmação de compreensão.

A métrica não deve contar simplesmente visualizações de dashboard. A definição operacional, elegibilidade, janela, deduplicação e denominador precisam ser validados antes de virar KPI aprovado.

## Princípios de instrumentação

- Coletar somente dados necessários para a finalidade declarada.
- Não registrar conteúdo fisiológico sensível em propriedades desnecessárias.
- Separar identificação da sessão, usuário e atividade conforme política de privacidade.
- Registrar versão da metodologia e do insight quando aplicável.
- Não enviar dados que permitam inferir diagnóstico.
- Distinguir evento de interface, resultado analítico e feedback explícito.
- Preservar modalidade, período, cobertura e qualidade quando necessários à interpretação.

## Taxonomia inicial

### Conexão e dados

- data_source_connection_started
- data_source_connection_completed
- data_source_connection_failed
- data_sync_completed
- data_sync_failed
- data_coverage_viewed
- data_quality_issue_reported

Propriedades candidatas:

- source_type
- activity_types_available
- sync_status
- coverage_period
- error_category
- data_quality_state

### Investigação

- overview_viewed
- activity_detail_viewed
- activity_comparison_started
- period_comparison_completed
- metric_detail_viewed
- mode_changed

Propriedades candidatas:

- domain
- modality
- analysis_period
- comparison_type
- metric_id
- experience_mode
- data_coverage_state

### Insights

- insight_presented
- insight_opened
- insight_evidence_viewed
- insight_limitations_viewed
- insight_feedback_submitted
- insight_dismissed

Propriedades candidatas:

- insight_type
- insight_id
- methodology_version
- confidence_level
- evidence_count
- analysis_period
- feedback_type

### Recuperação e performance

- performance_trend_viewed
- recovery_indicator_viewed
- training_load_viewed
- baseline_context_viewed

Propriedades candidatas:

- modality
- indicator_id
- period
- quality_state
- baseline_available
- methodology_version

## Funis candidatos

### Ativação

Conexão iniciada → conexão concluída → primeira sincronização → cobertura visualizada → primeira análise.

### Compreensão

Overview visualizado → conclusão aberta → evidência consultada → detalhe investigado → feedback ou ação de aprofundamento.

### Confiabilidade

Insight apresentado → limitações consultadas → feedback de utilidade → retorno após nova sincronização.

Os funis devem ser analisados por cobertura, modalidade, origem e qualidade; números agregados sem contexto podem induzir conclusões incorretas.

## KPIs e fórmulas

As fórmulas finais devem definir:

- numerador;
- denominador;
- unidade de análise;
- janela temporal;
- critérios de elegibilidade;
- tratamento de duplicidade;
- tratamento de dados ausentes;
- segmentações;
- versão da metodologia.

Nenhuma meta numérica é proposta neste documento antes de existir baseline real.

## Privacidade e LGPD

- Documentar finalidade e base legal aplicável.
- Obter consentimento quando necessário.
- Permitir exclusão ou anonimização conforme política do produto.
- Limitar acesso aos dados por função.
- Evitar propriedades que exponham dados de saúde além da finalidade analítica.
- Registrar retenção, versionamento e auditoria conforme Technical Architecture.

## Questões em aberto

- Confirmar nomes finais dos eventos e esquema de propriedades.
- Definir o contrato técnico e o pipeline de analytics.
- Validar a definição operacional de Athlete Understanding Events.
- Cruzar eventos com outputs e versões de Performance Intelligence.
- Definir baselines e metas após observar uso real.

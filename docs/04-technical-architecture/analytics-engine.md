---
document_id: TA-04
title: Analytics Engine
status: Proposed
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - PI-03
  - PI-04
  - PI-05
  - PI-06
  - PI-07
  - TA-03
---

# Objetivo

Definir execução e persistência de Performance Intelligence. Fórmulas, thresholds, regras de confiança e interpretação pertencem a PI, não a este documento.

# Pipeline

```text
entradas normalizadas
  → elegibilidade e qualidade
  → cálculo versionado
  → resultados de métricas
  → regras de insight ou abstenção
  → evidências e saída
```

Cada estágio registra estado e erro limitado. Reprocessamento é idempotente. Recalcular cria nova execução/versão e preserva resultados anteriores para auditoria.

# Registro de cálculos

Cada implementação registra: `algorithm_id` e versão semântica; owner e status; métricas de entrada, cobertura/unidades; modalidade e janela; referência ao método PI; condições de qualidade/abstenção; chave/unidade/precisão de saída; versão do schema; validações e limitações.

Só conclusões baseadas em itens PI **Approved** podem ser apresentadas como conclusões de produção. Valores registrados pela fonte podem ser exibidos como dados da fonte com origem/qualidade; cálculos Proposed/In validation ficam em avaliação interna ou exploração claramente identificada.

# Resultados e linhagem

Resultado de métrica registra valor nullable, unidade, modalidade/período, natureza e fonte, versão, fingerprint das entradas, qualidade, confiança quando definida e limitações. Medidas da fonte permanecem distintas de cálculos.

Insight registra conclusão, tipo, contexto, referências de evidência, período, confiança, limitações, modo de apresentação e proveniência. Confiança do insight segue as regras PI e não pode exceder a confiança dos insumos. Não inventar score agregado se PI não definiu método.

# Suficiência, abstenção e recálculo

Antes do cálculo, conferir campos, faixas válidas, cobertura temporal, modalidade e baseline. Se insuficiente, registrar razão da abstenção e explicar o que falta. Nunca converter ausência em zero.

Mudança de fonte/normalização invalida execuções dependentes via fingerprint. Recalcular só atleta/métrica/janela afetados; manter runs antigos com status superseded. Retries têm backoff e falhas determinísticas vão para inspeção. Detectores sintéticos não viram alertas de produção; associação temporal não vira causalidade.

# Contrato para interface e monitoramento

UI consome DTOs versionados, não linhas SQL. PI-07 ainda é draft; publicar somente campos definidos, mantendo nullable e versão do schema. Entender/Investigar/Correlacionar altera profundidade de apresentação, não o modelo analítico.

Monitorar volume/duração por estágio, retries, abstenções por motivo, erros de parser, jobs atrasados e versão de cálculo. Nunca logar medidas fisiológicas, localização precisa, payloads, tokens ou signed URLs.

# Critérios de encerramento

Documento completo quando lifecycle, versionamento, linhagem, abstenção, recálculo, saída e gates de status estiverem definidos. Validação científica continua com PI.

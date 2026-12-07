---
document_id: TA-03
title: Data Model & Database Schema
status: Proposed
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - PI-02
  - PI-05
  - PI-07
  - TA-02
---

# Objetivo

Definir o modelo relacional do MVP para ingestão de atividades e entrega de analytics com isolamento por atleta, proveniência e qualidade. Este é um schema lógico, não uma migration SQL.

# Regras de modelagem

- Cada linha pertencente ao atleta contém `athlete_id` e tem RLS.
- Instantes usam UTC `timestamptz`; preservar timezone/offset de origem quando existir.
- Normalizar unidades sem descartar unidade e referência originais.
- Ausência é `NULL/unknown`, nunca zero inventado.
- IDs de fonte e IDs canônicos são distintos.
- Só persistir séries detalhadas quando uma visualização ou cálculo do MVP precisar delas.
- Usar JSONB para metadados específicos e limitados; campos usados em filtros e joins ficam tipados.
- Chaves e foreign keys devem incluir o tenant quando necessário para impedir relações entre atletas.

# Entidades lógicas

| Entidade | Campos centrais | Finalidade |
|---|---|---|
| `athlete_profiles` | `athlete_id = auth.users.id` | Configurações do atleta |
| `data_connections` | atleta, provedor, estado, escopos, versão do consentimento | Autorização e sync |
| `source_objects` | atleta, tipo, object key, SHA-256, recebido em, estado | FIT e payloads permitidos |
| `ingestion_jobs` | atleta, objeto, estado, tentativas, erro | Ciclo de processamento/retry |
| `activities` | atleta, modalidade, esporte, início, elapsed seconds | Atividade canônica |
| `activity_sources` | atleta, atividade, provedor, ID externo, objeto | Vínculo entre fontes |
| `activity_segments` | atleta, atividade, sequência, tipo, duração | Laps/segmentos necessários |
| `observations` | atleta, atividade, métrica, valor, unidade, horário, fonte | Medidas/estimativas selecionadas |
| `calculation_runs` | atleta, algoritmo, versão, fingerprint, estado | Execução reprodutível |
| `metric_results` | atleta, run, métrica, valor, unidade, modalidade, período | Resultados calculados; medidas de origem ficam em `observations` |
| `insights` | atleta, run, tipo, conclusão, período, confiança | Resultado interpretado |
| `insight_evidence` | atleta, insight, tipo/ID da evidência | Rastreabilidade da conclusão |

PI v0.9 é contrato de trabalho, ainda não schema de API aprovado. Mapear seus campos a colunas tipadas; versionar payloads serializados.

# Relações

```mermaid
erDiagram
  ATHLETE_PROFILES ||--o{ DATA_CONNECTIONS : owns
  ATHLETE_PROFILES ||--o{ SOURCE_OBJECTS : owns
  SOURCE_OBJECTS ||--o{ INGESTION_JOBS : processed_by
  ATHLETE_PROFILES ||--o{ ACTIVITIES : owns
  ACTIVITIES ||--o{ ACTIVITY_SOURCES : sourced_from
  ACTIVITIES ||--o{ ACTIVITY_SEGMENTS : contains
  ACTIVITIES ||--o{ OBSERVATIONS : contains
  CALCULATION_RUNS ||--o{ METRIC_RESULTS : produces
  CALCULATION_RUNS ||--o{ INSIGHTS : produces
  INSIGHTS ||--o{ INSIGHT_EVIDENCE : supported_by
```

# Constraints, índices e acesso

- Unique `(athlete_id, provider, external_id)` quando ID externo estável existir.
- Unique `(athlete_id, sha256)` para arquivo byte-a-byte idêntico.
- Unique `(athlete_id, algorithm_id, algorithm_version, input_fingerprint)` para cálculo idempotente.
- Foreign keys compostas com `athlete_id` impedem relações cross-tenant.
- Índices: `(athlete_id, started_at)`, `(athlete_id, modality, started_at)`, `(athlete_id, metric_key, observed_at)`.
- Habilitar RLS em toda tabela exposta, com grants/policies por operação e `auth.uid() = athlete_id`.
- Queue e schemas internos não são expostos aos clientes. Worker privilegiado revalida ownership de job, objeto e atividade.

# Política de séries temporais

Não criar tabela genérica para cada registro FIT. Persistir resumo, laps/segmentos e amostras necessárias a gráficos ou métricas explicitamente selecionados. Antes de armazenar séries densas, especificar intervalo, retenção e volume esperado.

# Questões técnicas delimitadas

- Confirmar campos/unidades P0 contra PI após revisão/merge da PR #1.
- Por padrão, não fundir atividades com hash diferente baseado apenas em fingerprint; sinalizar duplicidade provável.
- Fechar prazo de retenção e exclusão de FIT em TA-05 antes de dados reais.

# Critérios de encerramento

Schema pronto para implementação quando consultas MVP, chaves, isolamento, versionamento e semântica de null estiverem mapeados e armazenamento de séries tiver caso de uso declarado.

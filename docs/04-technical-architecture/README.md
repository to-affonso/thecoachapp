# Technical Architecture

**Status da área:** In validation  
**Escopo fechado:** seis documentos técnicos previstos no canal.  
**Fonte oficial:** este repositório; os documentos dependem das definições de Product Strategy e Performance Intelligence.

## Documentos

1. [Technical Architecture](technical-architecture.md) — arquitetura MVP e decisões de sistema.
2. [Garmin Integration Specification](garmin-integration-specification.md) — integração oficial e caminho FIT.
3. [Data Model & Database Schema](data-model-and-database-schema.md) — entidades, proveniência, qualidade e isolamento.
4. [Analytics Engine](analytics-engine.md) — execução, versionamento, linhagem e abstenção.
5. [Security & Privacy](security-and-privacy.md) — RLS, Storage, consentimento, retenção e exclusão.
6. [Infrastructure & Cost Strategy](infrastructure-and-cost-strategy.md) — ambientes, processamento, operação e custos.

## Dependências de produto

- O [MVP Definition](../01-product-strategy/mvp-definition.md) permanece **Proposed**; a fonte/modalidade de produção ainda precisa de validação de produto.
- O pacote [Performance Intelligence v0.9, PR #1](https://github.com/to-affonso/thecoachapp/pull/1) é usado como contrato de trabalho. Os artefatos PI permanecem Proposed/In validation até revisão e reconciliação; esta arquitetura não os promove a Approved.

## Fora do escopo

Este domínio escolhe ingestão, parser, modelo de dados, processamento, segurança e infraestrutura. Ele não redefine fórmulas, interpretação esportiva, prioridades do MVP ou design de experiência.

## Regra de encerramento

A entrega desta área está completa quando os seis documentos existem, são consistentes entre si, registram decisões e limitações com status claros, e as dependências externas têm uma condição objetiva de retomada. Aprovação da API Garmin e validação jurídica de privacidade são gates de produção, não motivo para manter a arquitetura em ciclo de revisão indefinido.

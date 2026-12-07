# Documentação

## Propósito

Esta árvore contém a documentação versionada do Endurance Intelligence. O GitHub é a fonte oficial de verdade; conversas, rascunhos e arquivos sincronizados em outros ambientes são material de trabalho ou referência, salvo quando incorporados e versionados aqui.

## Status

- **Approved** — decisão ou conteúdo aprovado e vigente.
- **In validation** — conteúdo em validação, ainda não deve ser tratado como definitivo.
- **Proposed** — recomendação ou especificação de trabalho ainda não aprovada.

O status descreve o estado documental, não a prioridade de implementação.

## Regras

1. Não transformar hipótese em decisão aprovada.
2. Preservar origem, dependências, limitações e questões em aberto.
3. Diferenciar dados medidos, estimados, calculados e interpretados.
4. Atualizar documentos dependentes quando uma decisão mudar.
5. Não reconstruir conteúdo ausente a partir de memória; registrar a lacuna.
6. Usar Pull Requests para alterações relevantes quando o fluxo estiver estabelecido.
7. Não criar implementação dentro desta inicialização documental.

## Metadados mínimos

Cada documento substantivo deve começar com:

```yaml
document_id: <identificador-estavel>
title: <titulo>
status: Proposed | In validation | Approved
version: <versao>
last_updated: <YYYY-MM-DD>
owner: <area-responsavel>
dependencies:
  - <documento-ou-dependencia>
```

Quando aplicável, incluir objetivo, escopo, contexto, decisões, restrições, dependências, questões em aberto e histórico de versões.

## Índice

- [00 — Product Foundation](00-product-foundation/README.md)
- [01 — Product Strategy](01-product-strategy/README.md)
- [02 — Performance Intelligence](02-performance-intelligence/README.md)
- [03 — UX/UI & Design System](03-ux-ui-design-system/README.md)
- [04 — Technical Architecture](04-technical-architecture/README.md)
- [05 — Delivery & Development](05-delivery-development/README.md)

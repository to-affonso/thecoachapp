---
document_id: TA-02
title: Garmin Integration Specification
status: In validation
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - TA-01
  - PI-02
  - PI-07
  - acesso e contrato do Garmin Connect Developer Program
---

# Objetivo

Definir como Garmin pode ser integrada sem acoplar o modelo canônico aos payloads do provedor nem presumir aprovação ou capacidades indisponíveis.

# Posição de integração

Garmin é uma fonte oficial candidata, não um pré-requisito do MVP. Desenvolver o pipeline com arquivos FIT primeiro. Não usar endpoints pessoais não oficiais nem coletar credenciais Garmin por scraping como integração de produto.

O programa oficial descreve o acesso Starter Business como limitado, somente push e sem histórico. O Enterprise descreve push ou ping/pull, histórico de um mês ou mais e condições comerciais específicas. Mesmo com aprovação, o nível de acesso pode não resolver o backfill histórico. Confirmar contrato, payloads, cotas, atribuição e direitos de uso antes de habilitar produção.

# Adapter e proveniência

O adapter Garmin mapeia dados autorizados ao mesmo contrato canônico usado pelo FIT. Campos específicos ficam em metadados ou payload de origem permitido; não se tornam o schema canônico.

Preservar: produto/API e versão; ID externo; usuário/conexão; evento, recebimento e atualização; cursor de sincronização; escopos e estado de consentimento; presença, unidade, método e qualidade dos campos; referência ao payload quando permitida; versão da transformação. Tokens ficam criptografados no servidor, nunca em browser, URL ou logs.

# Ciclo de sincronização

1. Autorizar o atleta pelo fluxo oficial aprovado.
2. Guardar tokens e escopos no servidor; registrar consentimento e estado.
3. Receber push ou executar pull/ping conforme contrato.
4. Validar assinatura/autenticidade e proteção contra replay de webhooks.
5. Responder prontamente ao provedor e enfileirar job idempotente.
6. Buscar detalhes adicionais somente se o acesso permitir.
7. Aplicar rate limits, retries limitados e backoff; encaminhar falhas persistentes para inspeção.
8. Exibir estado da conexão, última sincronização e erros recuperáveis.
9. Ao desconectar, interromper nova ingestão, revogar tokens e aplicar a política publicada para dados existentes.

# FIT como caminho inicial e contingência

Cada FIT gera objeto de origem e registro de ingestão. O parser produz atividades, segmentos e observações selecionadas, mantendo hash do arquivo, versão do parser e relatório de qualidade. O arquivo original só pode ser reprocessado enquanto retido.

O SDK oficial `@garmin/fitsdk` declara suporte a Node.js 14+ e ESM, mas sua licença Garmin tem restrições de uso/distribuição. Não adotá-lo em serviço ao cliente antes de revisão jurídica confirmar que o uso pretendido cabe na licença. Se não couber, avaliar alternativa com licença adequada e validar campos no corpus.

Deduplicação: preferir atleta + provedor + ID estável. Para FIT, atleta + hash identifica arquivo idêntico. Fingerprints de horário, modalidade e duração servem como suspeita de duplicidade, não para fusão silenciosa. Manter fontes ligadas e sinalizar colisões.

# Campos e ausência

Entradas mínimas de atividade: início e offset/timezone de origem quando disponível, modalidade/esporte, duração elapsed e identidade da fonte. Distância, moving time, FC, potência, pace/velocidade, laps, amostras, dispositivo e carga são opcionais, com unidade e método. Ausência permanece unknown; não inferir campo apenas porque existe no perfil FIT ou na API.

# Gates de contrato e conformidade

Antes da produção, registrar produtos e escopos autorizados; entrega, histórico, capacidade e cotas; limites de retenção, derivação e exclusão; atribuição de marca; assinatura OAuth/webhook; termos comerciais e suporte.

# Critérios de encerramento

A especificação está completa quando adapter, sincronização, idempotência, contingência FIT e gates estiverem definidos. Acesso Garmin é dependência externa de lançamento, não impede concluir a arquitetura FIT-first.\n\n# Referências oficiais\n\n- [Garmin Connect Developer Program](https://developer.garmin.com/gc-developer-program/)\n- [Garmin FIT SDK](https://developer.garmin.com/fit/get-the-sdk/)\n- [Garmin FIT JavaScript SDK](https://github.com/garmin/fit-javascript-sdk)\n- [Licença do FIT SDK JavaScript](https://github.com/garmin/fit-javascript-sdk/blob/main/LICENSE.txt)

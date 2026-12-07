---
document_id: PS-008
title: Product Definition of Ready and Definition of Done
status: Proposed
version: 0.1
last_updated: 2026-12-07
owner: Product Strategy
dependencies:
  - PS-006
  - Technical Architecture
  - PI-001
---

# Definition of Ready & Definition of Done

## Objetivo

Estabelecer critérios mínimos para que uma capacidade ou requisito possa entrar em desenvolvimento e para que seja considerado concluído do ponto de vista de produto.

## Definition of Ready

Um item está pronto para desenvolvimento quando:

1. O problema, objetivo ou pergunta do atleta está explícito.
2. A capacidade e o domínio responsável estão identificados.
3. O requisito tem escopo e comportamento esperado.
4. Critérios de aceite são verificáveis.
5. Dados necessários e origem estão identificados.
6. Dependências de Performance Intelligence estão resolvidas ou registradas.
7. Dependências de Technical Architecture estão resolvidas ou registradas.
8. Limitações, ausência de dados e estados de erro estão descritos.
9. A rastreabilidade até objetivo, métrica e entrega está registrada.
10. O impacto de privacidade, consentimento e isolamento entre usuários foi considerado quando aplicável.

Um item pode ter dependências abertas e ainda estar Ready somente quando elas não impedirem o início seguro do trabalho e tiverem responsável definido.

## Definition of Done

Um item está concluído quando:

1. O comportamento atende aos critérios de aceite.
2. Os estados de sucesso, ausência, erro e dados insuficientes foram tratados.
3. A origem, qualidade e limitações dos dados estão visíveis quando necessário.
4. A implementação não contradiz a metodologia de Performance Intelligence.
5. A experiência respeita os modos de profundidade e não perde contexto.
6. Eventos de analytics previstos foram instrumentados ou a exceção foi registrada.
7. Segurança, privacidade e isolamento foram verificados quando aplicável.
8. A documentação relacionada e a matriz de rastreabilidade foram atualizadas.
9. O comportamento foi validado com dados representativos.
10. Não há bloqueador conhecido oculto para as próximas áreas.

## Não é Definition of Done

Não é suficiente:

- a tela existir visualmente;
- um cálculo funcionar apenas com dados ideais;
- uma métrica ser exibida sem origem ou metodologia;
- um insight aparecer sem evidência e limitações;
- um teste manual único passar;
- uma integração funcionar sem tratar falhas e duplicidades.

## Exceções

Qualquer exceção deve registrar:

- item afetado;
- motivo;
- risco;
- responsável;
- prazo ou condição de revisão;
- impacto sobre o PRD e o roadmap.

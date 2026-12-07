---
document_id: TA-01
title: Technical Architecture
status: In validation
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - PF-001
  - PS-003
  - PI-01–PI-07 (drafts de integração v0.9, PR #1)
---

# Objetivo e escopo

Definir uma arquitetura segura e de baixa carga operacional para o MVP. Este documento registra a direção de alto nível aprovada e separa decisões ainda propostas ou em validação. Não descreve uma implementação de produção.

O produto analisa atividades realizadas e apresenta tendências sustentadas pelos dados. Não prescreve treinos nem faz diagnósticos médicos.

# Direção de alto nível aprovada

Adotar um **monólito modular** com Next.js, React e TypeScript. Usar Supabase Auth, PostgreSQL e Storage privado. Hospedar a aplicação web na Vercel. Isolar lógica de domínio e integrações por módulos/adapters para permitir extrair o processamento no futuro sem alterar o domínio do produto.

**FIT será o primeiro fluxo técnico de ingestão para desenvolvimento e validação**, além de contingência se o acesso Garmin atrasar ou não estiver disponível. A fonte de produção e modalidades iniciais continuam abertas em Product Strategy. A integração Garmin oficial fica atrás de um adapter e depende de aprovação e termos do programa.

```text
Navegador
  ├─ Next.js (Vercel): UI, rotas server-side e endpoint Node limitado
  └─ upload autorizado direto para Supabase Storage privado
       └─ PostgreSQL: Auth, dados por atleta, jobs e resultados versionados
```

# Fluxo de dados

1. Autenticar o atleta e autorizar upload a um caminho privado sob seu usuário.
2. Enviar FIT diretamente ao Storage; não trafegar bytes do arquivo por uma Vercel Function.
3. Criar registro de ingestão e referência de job/queue em uma transação no Postgres.
4. Um worker Node busca o objeto, decodifica, valida campos e grava atividade normalizada de forma idempotente.
5. Cálculos versionados geram métricas e insights elegíveis sem alterar dados de origem ou normalizados.
6. A interface apresenta estado da importação, origem, qualidade, evidências e limitações.

A entrega de mensagens pela fila não substitui idempotência no processamento. Repetir uma tentativa não pode duplicar atividade, cálculo ou insight.

# Limites entre componentes

| Componente | Responsabilidade | Não deve assumir |
|---|---|---|
| Next.js | Fluxos autenticados, rotas, consulta e autorização de upload | Definições científicas de métricas |
| Adapters de fonte | Mapear campos de FIT/Garmin ao contrato canônico e preservar origem | Conclusões de performance |
| PostgreSQL | Estado transacional, isolamento por atleta, jobs e resultados | Arquivo indiscriminado de séries temporais |
| Storage privado | Objetos de origem retidos | Compartilhamento público de dados |
| Worker Node | Jobs limitados de parse, normalização e cálculo | Lógica de apresentação |
| Performance Intelligence | Métricas, métodos, qualidade, abstenção e interpretação | Parser, runtime ou hospedagem |

# Processamento assíncrono

**Proposed:** usar Supabase Queues para jobs que precisam sobreviver ao término de uma requisição. Um endpoint Node limitado na aplicação Vercel drena pequenos lotes; Supabase Cron pode acioná-lo periodicamente, com disparo imediato opcional após ingestão. Jobs guardam referências e estado, nunca bytes FIT ou medidas fisiológicas.

Essa opção reduz serviços externos e mantém a fila junto ao Postgres. Supabase Queues e Cron têm limites e maturidade que devem ser confirmados no plano escolhido. Se o decoder não couber no runtime ou gerar backlog recorrente, extrair somente o worker.

# Decisões e status

| Decisão | Status | Motivo / trade-off |
|---|---|---|
| Monólito modular | Approved | Menos operação; módulos podem ser extraídos por necessidade medida |
| Next.js + React + TypeScript | Approved | Base do produto web e rotas server-side |
| Supabase Auth, Postgres e Storage privado | Approved | Auth gerenciado, transações, armazenamento de objetos e RLS |
| Vercel para web e rotas Node limitadas | Approved para baseline do MVP | Deploy integrado; exige jobs limitados e upload direto |
| Supabase Queues + Cron | Proposed | Postgres-native, mas adiciona operação e depende de recursos em evolução |
| FIT para desenvolvimento/validação; Garmin como adapter | Approved | Exercita a ingestão sem depender de aprovação de API; a fonte de produção continua aberta |
| Astryx e Apache ECharts | In validation | Validar compatibilidade, acessibilidade e necessidades reais de UI/gráficos |
| Microsserviços e warehouse | Deferred | Sem evidência de volume que justifique custo e operação |

# Parser FIT: gate identificado

O SDK JavaScript oficial da Garmin publica-se para Node.js 14+ e ESM, mas usa um acordo de licença próprio com restrições de uso e distribuição; não é uma licença open source permissiva padrão. **Revisão jurídica é necessária antes de adotá-lo num serviço voltado a clientes.** Se a licença não cobrir o uso pretendido, selecionar outro parser e verificar sua paridade com o corpus FIT.

Após a liberação de licença, validar uma vez: APIs Node necessárias, memória, duração, arquivos malformados e cobertura dos campos usados. Se o parser exceder limites da Vercel, mover apenas o worker.

# Gatilhos de escala e encerramento

Reavaliar worker se os arquivos representativos excederem limites de CPU/memória/duração ou se houver backlog recorrente. Reavaliar banco/armazenamento analítico após medições reais de latência, volume e custo.

A arquitetura para MVP está documentada quando limites de componentes, fluxo FIT, estado dos jobs, segurança, contingência e gates externos estiverem claros. Implementação, validação jurídica e produção são etapas posteriores.

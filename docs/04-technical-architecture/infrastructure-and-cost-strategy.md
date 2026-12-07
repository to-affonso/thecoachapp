---
document_id: TA-06
title: Infrastructure & Cost Strategy
status: Proposed
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - TA-01
  - TA-03
  - TA-05
  - premissas de uso antes do lançamento
---

# Objetivo

Manter a infraestrutura do MVP pequena e mensurável. Preços abaixo conferidos em 2026-12-07, em USD, antes de impostos, câmbio e excedentes.

# Ambientes

| Ambiente | Uso | Dados |
|---|---|---|
| Local | Desenvolvimento e validação de migrations | Dados sintéticos ou fixtures com consentimento |
| Preview/staging | Revisão integrada | Dados sintéticos/desidentificados; sem credenciais de produção |
| Produção | Contas e dados de atletas | Somente após gates de segurança e privacidade |

Usar projetos Supabase separados para produção e não-produção. Manter migrations revisáveis, aplicar mudanças para frente e validar backup/restore antes de usuários reais. Previews Vercel não devem acessar dados de produção por padrão.

# Runtime e operação

- Vercel hospeda Next.js e endpoint Node limitado para worker.
- Supabase fornece Auth, Postgres, Storage privado e, como proposta, Queues Postgres-native.
- Supabase Cron pode chamar endpoint de drain protegido; upload também pode disparar processamento imediato. Limitar lote e duração.
- Queue guarda referências e estado, nunca bytes FIT ou medidas.
- Monitorar compute, tamanho DB/Storage, egress, idade da fila, duração de funções, falhas e backups.
- Extrair worker só se compatibilidade do decoder, backlog ou limites justificarem.

Edge Functions do Supabase não são o runtime padrão para parse FIT: limites atuais hospedados incluem 256 MB e 2s de CPU por isolate. Validar decoder em Node; extrair worker Node se ultrapassar limites.

# Upload

Browser envia direto ao Storage privado via autorização do usuário ou signed upload URL curta. Isso evita o limite de 4,5 MB no corpo de Vercel Functions. Supabase recomenda TUS resumível para arquivos acima de 6 MB ou redes instáveis. Definir limite de bucket a partir do corpus FIT, não do teto máximo da plataforma.

# Envelope de custo

| Serviço | Referência atual | Principais fatores |
|---|---:|---|
| Vercel Hobby | US$ 0 | Uso pessoal/não comercial; menor duração de função e cron diário |
| Vercel Pro | a partir de US$ 20/mês | Uso comercial; funções, transferência e seats podem gerar custo |
| Supabase Free | US$ 0 | 1 GB Storage, 5 GB egress, 500 MB DB; projeto pode pausar por inatividade |
| Supabase Pro | a partir de US$ 25/mês | Compute por projeto, Storage/egress acima da franquia, backups e add-ons |
| GitHub | plano existente | Actions, artifacts e recursos de repositório privado se aplicável |

Piso indicativo de produção: cerca de **US$ 45/mês** para um seat Vercel Pro e uma organização/projeto Supabase Pro, antes de impostos e excedentes. Não é orçamento fechado. Projetos Supabase adicionais, compute, seats, backup, domínio, observabilidade e tráfego podem elevar o valor. Revalidar preços ao contratar.

Para protótipo pessoal, Free/Hobby pode bastar dentro dos termos. Não usar Vercel Hobby para serviço comercial. Antes de piloto público, confirmar plano, gastos e limites aplicáveis.

# Controles de custo

Limitar tamanho e quantidade de uploads por atleta; contar Storage de FIT separado; reprocessar janelas afetadas em vez do histórico inteiro; configurar alertas e spend caps; revisar mês real antes de escalar; estimar com atletas ativos, número/tamanho dos FIT, retenção, leituras, egress, frequência de cálculo, duração de jobs e ambientes.

# Infraestrutura adiada

Não introduzir warehouse, Kafka, streaming dedicado, Kubernetes ou microsserviços no MVP. Reconsiderar com gatilho mensurável de carga, conformidade, confiabilidade ou consulta.

# Referências

- [Vercel pricing](https://vercel.com/pricing)
- [Vercel Function limits](https://vercel.com/docs/functions/limitations)
- [Vercel Hobby plan](https://vercel.com/docs/plans/hobby)
- [Supabase pricing](https://supabase.com/pricing)
- [Supabase billing](https://supabase.com/docs/guides/platform/billing-on-supabase)
- [Supabase Queues](https://supabase.com/docs/guides/queues)
- [Supabase Cron](https://supabase.com/docs/guides/cron)
- [Supabase Edge Function limits](https://supabase.com/docs/guides/functions/limits)
- [Supabase resumable uploads](https://supabase.com/docs/guides/storage/uploads/resumable-uploads)

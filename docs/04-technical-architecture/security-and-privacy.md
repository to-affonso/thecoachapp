---
document_id: TA-05
title: Security & Privacy
status: In validation
version: 1.0
last_updated: 2026-12-07
owner: Technical Architecture
dependencies:
  - TA-01
  - TA-02
  - TA-03
  - revisão LGPD antes de produção
---

# Objetivo

Definir controles técnicos para dados esportivos, fisiológicos e de localização. Este documento não substitui revisão jurídica de papéis, finalidade, base legal, consentimento e avisos.

# Classificação e tratamento

| Classe | Exemplos | Tratamento padrão |
|---|---|---|
| Conta | ID Supabase, email | Separar autenticação de analytics |
| Esporte/saúde | FC, HRV, sono, histórico | Acesso por atleta, coleta mínima, sem logs sensíveis |
| Localização precisa | GPS/rotas em FIT | Não coletar sem caso de uso; restringir acesso/exibição |
| Credenciais | Tokens Garmin | Criptografia server-side, menor privilégio, rotação/revogação |
| Analytics derivados | Métricas, confiança, insights | Mesma proteção do dado subjacente |
| Metadados operacionais | Estado, hash, erros | Sem medidas, tokens, payload ou localização em mensagens de erro |

# Controles de acesso

- Supabase Auth é a identidade. Derivar `athlete_id` da identidade verificada, nunca de um owner enviado pelo cliente.
- Habilitar RLS em toda tabela exposta e definir policies/grants separados por operação.
- Buckets privados; Storage policies verificam o owner do caminho.
- Signed URLs curtas são bearer capabilities: não registrar em logs nem compartilhar.
- Chaves secret/service-role e credenciais Garmin ficam apenas no servidor; nunca no browser.
- Não expor tabelas/funções de queue a roles cliente.
- Worker privilegiado revalida owner, source object e atividade antes de escrever.
- Usar FKs compostas tenant-scoped e RLS juntos.

# Upload e arquivos de origem

Aceitar FIT no fluxo FIT; validar extensão, conteúdo, tamanho e parse. Usar object key aleatório, não nome fornecido pelo usuário. Upload direto ao Storage com autorização de curta duração evita o limite de payload das funções da aplicação. Aplicar limites por usuário, rate limits e quarentena para arquivos inválidos.

# Consentimento, retenção e exclusão

Guardar fonte, escopos, versão do texto de consentimento, tempos de concessão/revogação e método de autorização. Ao desconectar Garmin, parar ingestão futura e revogar/excluir tokens. Dados existentes seguem a política informada ao usuário.

**Retenção proposta:** guardar FIT original em bucket privado enquanto a conta estiver ativa para proveniência, correção e reprocessamento; permitir exclusão antecipada do FIT sem apagar atividade normalizada quando o usuário solicitar; ao excluir a conta, apagar linhas, objetos, tokens, jobs e resultados derivados. Isso requer aprovação de produto/privacidade e deve constar no aviso antes de usuários reais.

Fluxo de exclusão cobre Postgres, Storage, queue/archives e derivados, dentro dos recursos de cada provedor. Não prometer remoção imediata de backups imutáveis; documentar prazos reais.

# Segurança da aplicação

Verificar auth em toda rota; proteger mutações contra CSRF quando aplicável; validar payloads externos; limitar tamanho e frequência de upload/sync/retry; usar cookies Secure, HttpOnly e SameSite e CSP restritiva; redigir segredos/dados sensíveis de logs e tracing; atualizar dependências, rotacionar secrets, manter backups e resposta a incidentes; separar projetos local, staging e produção e usar dados sintéticos fora de produção.

# Gates antes de produção

Revisão jurídica qualificada para papéis LGPD, finalidade, base legal, consentimento, aviso e direitos do titular; aprovar prazo de retenção/exclusão; revisar DPA, região, subprocessadores e incidentes dos vendors; avaliar retenção de GPS e analytics terceirizado; implementar exportação, correção, exclusão e revogação de consentimento.

# Critérios de encerramento

O desenho técnico está completo quando ownership, RLS, Storage privado, worker privilegiado, secrets, metadados de consentimento, retenção proposta e exclusão estiverem explícitos. Gates jurídicos bloqueiam lançamento com dados reais, não a conclusão da especificação.\n\n# Referências oficiais\n\n- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)\n- [Supabase Storage access control](https://supabase.com/docs/guides/storage/security/access-control)

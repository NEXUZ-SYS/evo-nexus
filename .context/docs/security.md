---
type: doc
name: security
description: Security policies, authentication, secrets management, and compliance requirements
category: security
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

# Notas de Segurança e Conformidade

## Autenticação e Autorização

### Autenticação

- **Método**: Autenticação baseada em sessão via Flask-Login
- **Hash de senha**: bcrypt com 12 rounds (`bcrypt.gensalt(12)`)
- **Persistência de sessão**: Baseada em cookie com `REMEMBER_COOKIE_DURATION = 30 dias`
- **Chave secreta**: Gerada uma vez e persistida em `dashboard/data/.secret_key` (permissão 0600), ou lida da variável de ambiente `EVONEXUS_SECRET_KEY`
- **Fluxo de setup**: Primeiro usuário registrado via `/api/auth/setup` se torna admin; usuários subsequentes são criados apenas por admins
- **CORS**: Restrito a `http://localhost:5173` (frontend de desenvolvimento)

### Autorização (RBAC)

Três roles embutidas com permissões granulares por recurso-ação:

| Role | Nível de Acesso |
|------|----------------|
| `admin` | Acesso total a todos os 19 recursos (view + execute + manage) |
| `operator` | View + execute na maioria dos recursos; sem gestão de usuários ou auditoria |
| `viewer` | Acesso somente leitura a dashboards e relatórios |

Roles customizadas podem ser criadas via dashboard com qualquer combinação de permissões recurso-ação.

**Verificação de permissão**: `has_permission(role, resource, action)` em `models.py` — chamada por decorators de rota antes de cada operação protegida.

**Recursos**: chat, services, systems, integrations, reports, agents, memory, skills, costs, config, users, audit, files, templates, routines, scheduler, tasks, triggers, mempalace.

**Ações por recurso**: `view`, `execute`, `manage` (nem todos os recursos suportam todas as ações).

### Trilha de Auditoria

Todas as ações significativas do usuário são registradas na tabela `audit_log` via `models.py:audit()`:
- ID e username do usuário
- Ação realizada
- Recurso afetado
- Texto de detalhe
- Endereço IP do cliente
- Timestamp

O log de auditoria é somente-append e visível por usuários com permissão `audit:view`.

## Segredos e Dados Sensíveis

### Variáveis de Ambiente (`.env`)

O arquivo `.env` contém todas as chaves de API e segredos. Ele é **gitignored** e nunca deve ser commitado.

| Segredo | Variável | Propósito |
|---------|----------|-----------|
| Chave API Anthropic | `ANTHROPIC_API_KEY` | Execução do Claude Code |
| Credenciais Omie ERP | `OMIE_APP_KEY`, `OMIE_APP_SECRET` | Integração ERP |
| Chave secreta Stripe | `STRIPE_SECRET_KEY` | Dados de pagamento |
| Token API Todoist | `TODOIST_API_TOKEN` | Gestão de tarefas |
| Chave API Fathom | `FATHOM_API_KEY` | Transcrições de reuniões |
| Token bot Discord | `DISCORD_BOT_TOKEN` | Bot da comunidade |
| ID do guild Discord | `DISCORD_GUILD_ID` | Direcionamento do servidor |
| Credenciais Telegram | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Notificações |
| OAuth YouTube | `YOUTUBE_OAUTH_CLIENT_ID`, `YOUTUBE_OAUTH_CLIENT_SECRET` | Análises |
| OAuth Meta/Instagram | `META_APP_ID`, `META_APP_SECRET` | Análises |
| OAuth LinkedIn | `LINKEDIN_CLIENT_ID`, `LINKEDIN_CLIENT_SECRET` | Análises |
| Evolution API | `EVOLUTION_API_URL`, `EVOLUTION_API_KEY` | WhatsApp |
| Evolution Go | `EVOLUTION_GO_URL`, `EVOLUTION_GO_KEY` | WhatsApp (Go) |
| Segredo do dashboard | `EVONEXUS_SECRET_KEY` | Assinatura de sessão Flask |
| Credenciais S3 | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET` | Armazenamento de backup |

### Arquivos Sensíveis

| Arquivo/Diretório | Conteúdo | Proteção |
|-------------------|----------|----------|
| `.env` | Todas as chaves de API | Gitignored |
| `dashboard/data/` | SQLite DB + chave secreta | Gitignored |
| `dashboard/data/.secret_key` | Segredo de sessão Flask | Permissão 0600 |
| `.claude/agent-memory/` | Memória persistente dos agentes | Gitignored (agentes customizados) |
| `.claude/agents/custom-*.md` | Definições de agentes customizados | Gitignored |
| `social-auth/auth/` | Tokens OAuth | Gitignored |
| `backups/` | Backups do workspace (podem conter segredos) | Gitignored |

### Segurança de Webhooks

Triggers criados via dashboard recebem um secret gerado (`secrets.token_hex(32)`). Os endpoints de webhook ficam em `/api/triggers/webhook/:id`. O secret do trigger é armazenado no banco de dados e pode ser usado para verificação do payload.

### Licenciamento

O sistema de licenciamento (`dashboard/backend/licensing.py`) prioriza a privacidade:
- **Somente registro**: POST para `license.evolutionfoundation.com.br` na primeira instalação
- **Sem heartbeat**: Sem monitoramento contínuo ou phone-home
- **Dados enviados**: email, nome, versão, ID da máquina (hash)
- **Sem bloqueio**: Falha no registro de licença não impede o sistema de funcionar

### Notas Gerais de Segurança

- O modo WAL do SQLite está habilitado para leituras concorrentes, mas o banco de dados tem escritor único
- Sem aplicação de HTTPS no nível da aplicação (espera-se estar atrás de um reverse proxy em produção)
- A aplicação Flask roda com `debug=False` em produção (controlado pelo ambiente)
- O navegador de arquivos (`routes/files.py`) fornece acesso somente leitura aos arquivos do workspace via dashboard
- O acesso ao terminal (`routes/terminal.py`) fornece terminal via WebSocket no dashboard (restrito por permissões)
- Volumes Docker montam configuração como somente leitura (`:ro`) quando possível

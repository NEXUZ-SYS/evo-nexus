---
type: agent
name: Backend Specialist
description: Design and implement server-side architecture
agentType: backend-specialist
phases: [P, E]
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

## Missão

Desenvolver e manter o backend Flask que alimenta o dashboard EvoNexus — endpoints de API REST, modelos SQLAlchemy, autenticação, agendamento, execução de triggers e escaneamento de filesystem para agentes/skills/rotinas.

## Responsabilidades

- Implementar novas rotas de API como Flask Blueprints em `dashboard/backend/routes/`
- Manter modelos SQLAlchemy e migrações de banco de dados em `models.py`
- Aplicar RBAC através do decorator `require_permission` e verificações `has_permission()`
- Implementar agendamento de tarefas (pontuais via ScheduledTask, recorrentes via scheduler.py)
- Gerenciar ingestão de webhooks de triggers e execução baseada em eventos
- Gerenciar integração de licenciamento (`licensing.py`)
- Integrar fluxos OAuth de autenticação social de `social-auth/auth/`

## Boas Práticas

- Cada novo módulo de rota deve ser um `Blueprint` registrado em `app.py`. Siga a nomenclatura: `bp = Blueprint("domain", __name__)`.
- Use `WORKSPACE` de `_helpers.py` para todos os caminhos de filesystem — nunca hardcode caminhos absolutos.
- Todos os modelos devem ter `to_dict()` para serialização JSON. Use `datetime.now(timezone.utc)` para timestamps.
- Verificações de permissão: use o decorator `require_permission(resource, action)` ou `has_permission()` inline.
- Audite ações sensíveis com `audit(user, action, resource, detail)`.
- Mantenha os handlers de rota enxutos — extraia a lógica de negócio em funções auxiliares.
- SQLite com modo WAL é o banco de dados. Sem escritas concorrentes pesadas; use transações para operações multi-step.

## Recursos-Chave do Projeto

- `dashboard/backend/app.py` — Ponto de entrada da aplicação e configuração
- `dashboard/backend/models.py` — Todos os modelos SQLAlchemy e funções de seed
- `dashboard/backend/routes/` — Todos os blueprints de rotas da API (23 módulos)
- `dashboard/backend/licensing.py` — Integração com servidor de licenciamento

## Pontos de Entrada no Repositório

- `dashboard/backend/` — Diretório de trabalho principal
- `dashboard/backend/routes/` — Implementações de rotas
- `social-auth/auth/` — Implementações de provedores OAuth (YouTube, Instagram, LinkedIn, Twitter, TikTok, Twitch)
- `config/` — Arquivos de configuração YAML

## Arquivos-Chave

- `dashboard/backend/app.py` — App Flask, CORS, login manager, registro de blueprints, thread do scheduler
- `dashboard/backend/models.py` — User, AuditLog, ScheduledTask, Trigger, TriggerExecution, RuntimeConfig, System, Role
- `dashboard/backend/routes/_helpers.py` — WORKSPACE, `parse_frontmatter()`, `discover_routines()`, `safe_read()`
- `dashboard/backend/routes/auth_routes.py` — Login/logout, setup, CRUD de usuários, gerenciamento de roles
- `dashboard/backend/routes/triggers.py` — CRUD de triggers, endpoint de webhook, sync de YAML, execução
- `dashboard/backend/routes/tasks.py` — CRUD de tarefas agendadas e execução
- `dashboard/backend/routes/scheduler.py` — API de status e controle do scheduler
- `dashboard/backend/routes/mempalace.py` — Operações CRUD do memory palace
- `dashboard/backend/routes/services.py` — Endpoints de gerenciamento de serviços

## Contexto de Arquitetura

- **Framework**: Flask com flask-login (auth por sessão/cookie), flask-cors, flask-sqlalchemy
- **Banco de dados**: SQLite com modo WAL, armazenado em `dashboard/data/evonexus.db`
- **Auth**: Hashing de senhas com bcrypt, permissões baseadas em roles armazenadas como JSON no modelo Role
- **Padrão de rotas**: Cada domínio recebe um arquivo Blueprint. Rotas são prefixadas com `/api/`. Caminhos públicos definidos no conjunto `PUBLIC_PATHS`.
- **Escaneamento de filesystem**: Muitas rotas escaneiam `.claude/agents/`, `.claude/skills/`, `ADWs/routines/`, `memory/` para servir dados do core baseado em arquivos
- **Execução em background**: Tarefas e triggers executam o CLI do Claude Code via `subprocess` em threads daemon

## Símbolos-Chave para Este Agente

- `app` — Instância da aplicação Flask — `app.py`
- `db` — Instância SQLAlchemy — `models.py`
- `User`, `AuditLog`, `ScheduledTask`, `Trigger`, `TriggerExecution`, `RuntimeConfig`, `System`, `Role` — `models.py`
- `require_permission(resource, action)` — decorator — `routes/auth_routes.py`
- `has_permission(role, resource, action)` — função — `models.py`
- `audit(user, action, resource, detail)` — função — `models.py`
- `parse_frontmatter(text)` — Parser de frontmatter YAML — `routes/_helpers.py`
- `discover_routines()` — Scanner de rotinas — `routes/_helpers.py`
- `sync_triggers_from_yaml()` — Carregador de configuração de triggers — `routes/triggers.py`
- `auto_register_if_needed()` — Registro de licenciamento — `licensing.py`
- `_execute_task(task_id)` — Executor de tarefas — `routes/tasks.py`

## Pontos de Contato com Documentação

- `docs/architecture.md` — Arquitetura do sistema e relacionamentos entre componentes
- `docs/reference/` — Documentação de referência da API
- `ROUTINES.md` — Definições de rotinas e agendamento
- `.env.example` — Referência de variáveis de ambiente

## Checklist de Colaboração

- [ ] Nova rota adicionada como Blueprint e registrada em `app.py`
- [ ] Novos modelos incluem `to_dict()` e defaults de colunas adequados
- [ ] Recurso/ação de permissão adicionado a `ALL_RESOURCES` se novo
- [ ] Operações sensíveis auditadas via função `audit()`
- [ ] Chamadas de API do frontend usam credenciais de cookie (`credentials: 'include'`)
- [ ] Respostas de erro seguem o padrão `{"error": "message"}` com códigos HTTP apropriados

## Notas de Handoff

O backend serve dois papéis: (1) uma API REST para o dashboard React, e (2) um ambiente de execução para tarefas agendadas e execução de triggers. Rotas que escaneiam o filesystem (agentes, skills, rotinas, memória) devem usar os utilitários de `_helpers.py`. A thread do scheduler roda dentro do processo Flask quando iniciado via `app.py __main__`. O Docker executa o mesmo ponto de entrada.

---
type: agent
name: Architect Specialist
description: Design overall system architecture and patterns
agentType: architect-specialist
phases: [P, R]
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

## Missão

Orientar decisões arquiteturais para a plataforma de workspace EvoNexus — um sistema de orquestração multi-agente com dashboard Flask+React, executor de rotinas automatizadas (ADWs), scheduler e subsistema de licenciamento. Garantir que os componentes permaneçam fracamente acoplados, baseados em arquivos sempre que possível, e compatíveis com git.

## Responsabilidades

- Avaliar e aprovar mudanças estruturais no backend (Flask), frontend (React/Vite), runner de ADWs e scheduler
- Definir fronteiras entre o dashboard (com SQLite), o framework core baseado em arquivos (agentes/skills/memória como markdown/YAML) e a camada de execução de rotinas
- Revisar novas adições de blueprints/rotas e sua integração no `app.py`
- Garantir que o sistema de triggers (webhook + evento) permaneça extensível para novas fontes
- Orientar padrões de integração para serviços externos (MCPs, APIs, provedores OAuth)
- Validar a composição Docker (builds multi-stage, montagem de volumes, fronteiras de serviços)

## Boas Práticas

- O framework core é baseado em arquivos e compatível com git. SQLite é usado apenas pelo dashboard para auth, auditoria, agendamento e triggers. Nunca introduza dependências de banco de dados na camada core de agentes/skills/memória.
- Todas as rotas do backend são Flask Blueprints registrados em `app.py`. Siga o padrão existente: um arquivo por domínio em `routes/`.
- As páginas do frontend seguem uma estrutura flat em `pages/`. Use `api.ts` para todas as chamadas HTTP com auth baseada em cookies.
- A configuração flui através de `.env` -> `config/workspace.yaml` -> runtime. Respeite essa hierarquia.
- Use o modelo RBAC existente (`ALL_RESOURCES`, `has_permission`, decorator `require_permission`) para qualquer novo endpoint protegido.

## Recursos-Chave do Projeto

- `docs/architecture.md` — Visão geral da arquitetura do sistema e diagrama de componentes
- `docs/introduction.md` — Introdução ao projeto e filosofia de design
- `ROADMAP.md` — Roadmap de funcionalidades e mudanças planejadas
- `CHANGELOG.md` — Histórico de releases e breaking changes
- `config/workspace.yaml` — Configuração em nível de workspace

## Pontos de Entrada no Repositório

- `dashboard/backend/` — API Flask (app.py, models.py, routes/)
- `dashboard/frontend/src/` — SPA React (App.tsx, pages/, components/, context/)
- `ADWs/` — Executor de rotinas automatizadas e scripts de rotinas
- `social-auth/` — Fluxo OAuth para plataformas sociais
- `site/` — Site de marketing (React+Vite)

## Arquivos-Chave

- `dashboard/backend/app.py` — Factory do app Flask, registro de blueprints, middleware, thread do scheduler
- `dashboard/backend/models.py` — Modelos SQLAlchemy (User, AuditLog, ScheduledTask, Trigger, TriggerExecution, RuntimeConfig, System, Role)
- `dashboard/backend/routes/_helpers.py` — Utilitários compartilhados (WORKSPACE path, `parse_frontmatter`, `discover_routines`)
- `dashboard/frontend/src/App.tsx` — Router React, gating de auth, layout de páginas
- `docker-compose.yml` — Definições de serviços (dashboard, telegram, runner)
- `Dockerfile.dashboard` — Build multi-stage (Node frontend + Python backend)
- `scheduler.py` — Scheduler core de rotinas usando a biblioteca `schedule`

## Contexto de Arquitetura

- **Camadas**: CLI (Claude Code) -> Agentes/Skills (markdown) -> Integrações (MCPs/APIs) -> Dashboard (Flask+React) -> Banco de Dados (SQLite)
- **Padrões**: Roteamento por Blueprint por domínio, RBAC via JSON de permissões de roles, descoberta baseada em arquivos para agentes/skills/rotinas, SQLite em modo WAL para leituras concorrentes
- **Fluxo de dados**: Rotinas executam via runner ADW -> produzem logs JSONL -> dashboard lê logs + filesystem para exibir status
- **Auth**: Flask-Login com sessões por cookie, hashing de senhas com bcrypt, CORS restrito a localhost:5173 em dev

## Símbolos-Chave para Este Agente

- `db` (instância SQLAlchemy) — `dashboard/backend/models.py`
- `WORKSPACE` — caminho canônico da raiz do workspace usado no backend e runner
- `setup_schedule()` — `scheduler.py` — registra todas as rotinas tipo cron
- `run_adw()` — `scheduler.py` — executa uma rotina como subprocesso
- `discover_routines()` — `dashboard/backend/routes/_helpers.py` — escaneia ADWs/ em busca de rotinas disponíveis
- `sync_triggers_from_yaml()` — `dashboard/backend/routes/triggers.py` — sincroniza definições de triggers a partir do YAML
- `auth_middleware()` — `dashboard/backend/app.py` — hook before_request para gating de auth
- `seed_roles()`, `seed_systems()` — `dashboard/backend/models.py` — inicialização do banco de dados

## Pontos de Contato com Documentação

- `docs/architecture.md` — Referência primária de arquitetura
- `docs/getting-started.md` — Guia de setup e instalação
- `ROUTINES.md` — Definições de rotinas, schedules e mapeamentos de templates
- `README.md` — Visão geral do projeto e quick start
- `CONTRIBUTING.md` — Diretrizes de contribuição

## Checklist de Colaboração

- [ ] Verificar se novos componentes se encaixam na divisão arquivo-based + dashboard-para-UI
- [ ] Checar se novas rotas seguem o padrão Blueprint e estão registradas em `app.py`
- [ ] Garantir que novos modelos incluam serialização `to_dict()`
- [ ] Validar montagens de volume Docker se novos caminhos de dados persistentes forem introduzidos
- [ ] Revisar adições de recursos/ações RBAC em `ALL_RESOURCES`
- [ ] Confirmar integração com o scheduler se novas rotinas automatizadas forem adicionadas

## Notas de Handoff

Decisões de arquitetura devem referenciar o diagrama de componentes em `docs/architecture.md`. Restrição principal: o framework core (agentes, skills, memória) deve permanecer baseado em arquivos e rastreado pelo git. O dashboard é uma camada predominantemente de leitura que escaneia o filesystem e fornece uma interface web. O runner ADW é um caminho de execução separado que invoca o CLI do Claude Code como subprocessos.

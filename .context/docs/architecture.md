---
type: doc
name: architecture
description: System architecture, layers, patterns, and design decisions
category: architecture
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

# Notas de Arquitetura

EvoNexus segue uma arquitetura modular e multi-processo. O dashboard (Flask + React) é o plano de controle; a execução dos agentes acontece via Claude Code CLI como subprocesso. Não há processo de IA de longa duração -- rotinas são criadas, executadas e encerradas.

## Visão Geral da Arquitetura do Sistema

```
                    +-------------------+
                    |   Marketing Site  |  (React SPA, estático)
                    +-------------------+
                              |
          +-------------------+-------------------+
          |                                       |
  +-------v--------+                    +---------v-------+
  | Dashboard       |                    | Social Auth     |
  | Frontend (React)|                    | (Flask OAuth)   |
  +-------+--------+                    +-----------------+
          |                                 port 8765
          | HTTP/WS
  +-------v--------+       +-----------+
  | Dashboard       |<----->|  SQLite   |
  | Backend (Flask) |       |  (WAL)    |
  +-------+--------+       +-----------+
          |  port 8080
          |
  +-------v--------+       +-----------+       +------------------+
  | Scheduler       |------>| ADW Runner|------>| Claude Code CLI  |
  | (cron loop)     |       | (Python)  |       | (subprocess)     |
  +----------------+       +-----------+       +------------------+
                                                       |
                                                +------v------+
                                                | 20+ External|
                                                | Integrations|
                                                +-------------+
```

## Camadas Arquiteturais

| Camada | Componentes | Caminho |
|--------|------------|---------|
| **Config** | Configs Vite, configs YAML | `dashboard/frontend/vite.config.ts`, `site/vite.config.ts`, `config/` |
| **Apresentação** | Páginas e componentes React | `dashboard/frontend/src/pages/`, `site/src/pages/` |
| **Estado** | Contexto React, cliente API | `dashboard/frontend/src/context/AuthContext.tsx`, `dashboard/frontend/src/lib/api.ts` |
| **API** | Módulos de rotas Flask | `dashboard/backend/routes/` (23 módulos) |
| **Modelos** | ORM SQLAlchemy | `dashboard/backend/models.py` |
| **Serviços** | Lógica de negócio nas rotas | `dashboard/backend/routes/services.py`, `routes/_helpers.py` |
| **Execução** | ADW runner, scheduler | `ADWs/runner.py`, `scheduler.py` |
| **Definições de Agentes** | Personas + skills dos agentes | `.claude/agents/`, `.claude/skills/` |
| **Infraestrutura** | Docker, Makefile | `docker-compose.yml`, `Dockerfile`, `Dockerfile.dashboard`, `Makefile` |

## Padrões de Design Detectados

| Padrão | Onde | Observações |
|--------|------|-------------|
| **MVC (servidor)** | `dashboard/backend/` | Modelos em `models.py`, rotas como controllers, templates como views |
| **SPA + API** | `dashboard/frontend/` + `backend/` | Frontend React consome API REST Flask |
| **RBAC** | `models.py` | Controle de acesso baseado em roles com admin/operator/viewer + roles customizadas |
| **Repositório por recurso** | `dashboard/backend/routes/` | Cada arquivo de rota é dono de um recurso (agents, triggers, tasks, etc.) |
| **Orquestração por subprocesso** | `ADWs/runner.py` | Execução de IA via Claude Code CLI como processo filho |
| **Triggers orientados a eventos** | `config/triggers.yaml`, `routes/triggers.py` | Triggers via webhook + eventos executam skills reativamente |
| **Memória de duas camadas** | `CLAUDE.md`, `memory/` | Hot cache no CLAUDE.md, deep storage no diretório `memory/` |
| **Trilha de auditoria** | `models.py:AuditLog` | Todas as ações do usuário registradas com IP, timestamp, detalhe |
| **Padrão seed** | `models.py:seed_roles()`, `seed_systems()` | DB populado na inicialização com roles e sistemas padrão |
| **YAML como configuração** | `config/triggers.yaml`, `config/routines.yaml` | Configuração declarativa sincronizada ao DB na inicialização |

## Pontos de Entrada

| Processo | Comando | Arquivo | Porta |
|----------|---------|---------|-------|
| Dashboard (completo) | `make dashboard-app` | `dashboard/backend/app.py` | 8080 |
| Dashboard (dev frontend) | `cd dashboard/frontend && npm run dev` | — | 5173 |
| Scheduler | `make scheduler` | `scheduler.py` | — |
| Bot Telegram | `make telegram` | (screen + Claude CLI) | — |
| Canal Discord | `make discord-channel` | (screen + Claude CLI) | — |
| Social auth | `make social-auth` | `social-auth/app.py` | 8765 |
| Qualquer rotina | `make run R=<id>` | `ADWs/routines/<script>.py` | — |
| Stack Docker | `docker compose up -d` | `docker-compose.yml` | 8080 |

## API Pública

Todos os endpoints são prefixados com `/api/`. A autenticação é baseada em sessão (cookie).

| Grupo de Endpoints | Arquivo de Rota | Autenticação Requerida | Operações Principais |
|-------------------|----------------|----------------------|---------------------|
| `/api/auth/*` | `routes/auth_routes.py` | Parcial | login, logout, registro, me, setup |
| `/api/overview` | `routes/overview.py` | Sim | Estatísticas do workspace (agentes, skills, rotinas, custos) |
| `/api/agents` | `routes/agents.py` | Sim | Listagem/detalhes de definições de agentes |
| `/api/skills` | `routes/skills.py` | Sim | Listagem/detalhes de definições de skills |
| `/api/routines` | `routes/routines.py` | Sim | Listagem de rotinas, acionamento de execução |
| `/api/triggers/*` | `routes/triggers.py` | Sim/Webhook | CRUD + receptor de webhook + execuções |
| `/api/tasks/*` | `routes/tasks.py` | Sim | CRUD de tarefas agendadas + execução |
| `/api/scheduler/*` | `routes/scheduler.py` | Sim | Status do scheduler, iniciar/parar |
| `/api/memory/*` | `routes/memory.py` | Sim | CRUD de arquivos de memória |
| `/api/mempalace/*` | `routes/mempalace.py` | Sim | Grafo do palácio da memória + busca |
| `/api/costs/*` | `routes/costs.py` | Sim | Rastreamento de uso de tokens + custos |
| `/api/integrations` | `routes/integrations.py` | Sim | Verificações de saúde das integrações |
| `/api/backups/*` | `routes/backups.py` | Sim | Operações de backup/restore |
| `/api/config/*` | `routes/config.py` | Sim | Armazenamento chave-valor de configuração em runtime |
| `/api/systems/*` | `routes/systems.py` | Sim | Registro de sistemas externos |
| `/api/files/*` | `routes/files.py` | Sim | Navegador de arquivos do workspace |
| `/api/services/*` | `routes/services.py` | Sim | Saúde dos serviços + WebSocket de terminal |
| `/api/users/*` | `routes/auth_routes.py` | Sim (admin) | Gestão de usuários |
| `/api/roles/*` | `routes/auth_routes.py` | Sim (admin) | Gestão de roles |
| `/api/audit` | `routes/auth_routes.py` | Sim | Visualizador de log de auditoria |

## Fronteiras Internas do Sistema

- **Backend do dashboard** é dono do banco de dados e de todos os endpoints REST. É o único processo que escreve no SQLite.
- **ADW runner** é um executor stateless. Ele recebe o caminho de um script de rotina, executa o Claude Code CLI, captura a saída, escreve logs em `ADWs/logs/` e opcionalmente envia notificações via Telegram.
- **Scheduler** lê `config/routines.yaml` e o cronograma hardcoded, então invoca rotinas via ADW runner nos horários configurados.
- **Agentes e skills** são arquivos `.md` lidos pelo Claude Code em tempo de execução. Não possuem acoplamento direto de código com o backend.
- **Memória** é um armazenamento de conhecimento baseado em arquivos (`memory/`) que os agentes leem/escrevem durante a execução. O dashboard o expõe via API de memória.

## Dependências de Serviços Externos

| Serviço | Protocolo | Usado Por | Configuração |
|---------|-----------|-----------|-------------|
| Anthropic (Claude) | Subprocesso CLI | ADW runner | `ANTHROPIC_API_KEY` |
| Google Calendar/Gmail | Servidor MCP | Agente Clawdia | Config MCP em `.mcp.json` |
| Linear | Servidor MCP | Agente Atlas | Config MCP |
| GitHub | MCP + CLI `gh` | Agente Atlas | `gh auth` |
| Notion | Servidor MCP | Agente Oracle | Config MCP |
| Telegram | Plugin MCP + Bot API | Agente Clawdia, notificações | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` |
| Discord | Bot API + Plugin MCP | Agente Pulse | `DISCORD_BOT_TOKEN`, `DISCORD_GUILD_ID` |
| Stripe | API REST | Agente Flux | `STRIPE_SECRET_KEY` |
| Omie ERP | API REST | Agente Flux | `OMIE_APP_KEY`, `OMIE_APP_SECRET` |
| Fathom | API REST | Sincronização de reuniões | `FATHOM_API_KEY` |
| Todoist | CLI | Revisão de tarefas | `TODOIST_API_TOKEN` |
| YouTube/Instagram/LinkedIn | OAuth | Análises sociais | Via `social-auth/` |
| Evolution API | API REST | Integração WhatsApp | `EVOLUTION_API_URL`, `EVOLUTION_API_KEY` |
| Servidor de licenciamento | API REST | Telemetria de registro | `license.evolutionfoundation.com.br` |
| Canva | Servidor MCP | Tarefas de design | Config MCP |
| Figma | Servidor MCP | Arquivos de design | Config MCP |

## Decisões e Trade-offs Principais

1. **SQLite ao invés de Postgres**: Escolhido por zero configuração, deploy para usuário único/equipe pequena. Modo WAL permite leituras concorrentes. Trade-off: sem escalabilidade horizontal.
2. **Execução por subprocesso ao invés de SDK**: O Claude Code CLI é invocado como subprocesso ao invés de usar a SDK da Anthropic diretamente. Isso aproveita todo o ecossistema de ferramentas do Claude Code (servidores MCP, skills, agentes) sem precisar reimplementá-lo.
3. **Definições de agentes baseadas em arquivo**: Agentes e skills são arquivos Markdown, não registros no banco de dados. Isso os mantém versionados e editáveis tanto por humanos quanto pelo Claude.
4. **Autenticação por sessão ao invés de JWT**: Sessões Flask-Login com cookies. Mais simples para um dashboard que é sempre same-origin. CORS restrito a `localhost:5173` (dev).
5. **Estrutura monorepo**: Backend, frontend, site, ADWs e configuração vivem todos em um único repositório. Simplifica o deploy e mudanças transversais.
6. **Config de triggers YAML sincronizada ao DB**: Triggers definidos em `config/triggers.yaml` são sincronizados ao banco de dados na inicialização, permitindo gestão tanto via arquivo quanto via interface.

## Visão dos Diretórios Principais

| Diretório | Quantidade de Arquivos | Propósito |
|-----------|----------------------|-----------|
| `dashboard/backend/routes/` | 23 `.py` | Módulos de rotas da API |
| `dashboard/frontend/src/pages/` | 26 `.tsx` | Páginas do dashboard |
| `.claude/agents/` | 16+ `.md` | Definições de persona dos agentes |
| `.claude/skills/` | ~130 `.md` | Definições de skills |
| `ADWs/routines/` | 6+ `.py` | Scripts de rotinas principais |
| `config/` | 3 `.yaml` | Configuração do sistema |
| `memory/` | varia | Arquivos da base de conhecimento |

## Recursos Relacionados

- `project-overview.md` — resumo de alto nível do projeto
- `data-flow.md` — como os dados se movem pelo sistema
- `ROUTINES.md` — cronograma completo de rotinas com mapeamento de templates
- `ROADMAP.md` — funcionalidades e marcos planejados

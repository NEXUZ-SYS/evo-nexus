---
type: doc
name: project-overview
description: High-level overview of the project, its purpose, and key components
category: overview
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

# Visão Geral do Projeto

EvoNexus (anteriormente OpenClaude) é um sistema operacional de negócios alimentado por IA, construído pela **Nxz Sistemas Inteligentes**. Ele orquestra 16 agentes de IA especializados em domínios de negócios (finanças, projetos, comunidade, mídias sociais, RH, jurídico, vendas, produto, dados/BI, sucesso do cliente, marketing, estratégia e produtividade pessoal) usando o Claude Code como motor de execução.

A plataforma automatiza operações diárias de negócios por meio de Agent-Driven Workflows (ADWs), fornece um painel web para monitoramento e gestão, e integra-se com mais de 20 serviços externos (Google, Stripe, Discord, Telegram, Linear, GitHub, etc.).

## Referência do Codebase

Consulte `.context/codebase-map.json` para o mapa completo do codebase em formato legível por máquina, incluindo todos os módulos, camadas e relações de dependência.

## Dados Rápidos

| Dado | Valor |
|------|-------|
| Versão | 0.11.1 |
| Versão do Python | >= 3.10 |
| Gerenciador de pacotes (Python) | uv (fallback: pip) |
| Gerenciador de pacotes (JS) | npm |
| Banco de dados | SQLite (modo WAL) via SQLAlchemy |
| Framework frontend | React 19 + TypeScript + Vite + Tailwind CSS 4 |
| Framework backend | Flask 3 |
| Autenticação | Baseada em sessão (Flask-Login) + hash de senha com bcrypt |
| Agentes | 16 core + agentes customizados |
| Skills | ~130 |
| Rotinas automatizadas | 30 (diárias, semanais, mensais) |
| Licença | Consulte `LICENSE` |

## Pontos de Entrada

| Ponto de Entrada | Caminho | Propósito |
|------------------|---------|-----------|
| Backend do dashboard | `dashboard/backend/app.py` | Servidor Flask API (porta 8080) |
| Frontend do dashboard | `dashboard/frontend/src/main.tsx` | React SPA |
| Site de marketing | `site/src/main.tsx` | Landing page do produto |
| Runner de ADW | `ADWs/runner.py` | Motor de execução de rotinas |
| Scheduler | `scheduler.py` | Automação de rotinas baseada em cron |
| Wizard de setup | `setup.py` | Setup interativo do projeto |
| Sistema de backup | `backup.py` | Backup local + S3 com manifests |
| Social auth | `social-auth/app.py` | Fluxos OAuth para plataformas sociais |

## Exportações Principais

O backend expõe uma API REST sob `/api/` com os seguintes grupos de rotas:

- `/api/auth/*` — autenticação (login, registro, sessões)
- `/api/overview` — estatísticas gerais do workspace
- `/api/agents` — listagem e detalhes dos agentes
- `/api/skills` — catálogo de skills
- `/api/routines` — listagem e execução de rotinas
- `/api/triggers` — gestão de triggers orientados a eventos + webhooks
- `/api/tasks` — CRUD de tarefas agendadas
- `/api/scheduler` — status e controle do scheduler
- `/api/memory` — gestão de arquivos de memória
- `/api/mempalace` — visualização do palácio da memória
- `/api/costs` — rastreamento de tokens/custos
- `/api/integrations` — status das integrações
- `/api/backups` — gestão de backups
- `/api/config` — configuração em tempo de execução
- `/api/systems` — registro de sistemas externos
- `/api/files` — navegador de arquivos do workspace
- `/api/templates` — listagem de templates HTML

## Estrutura de Arquivos

```
evo-nexus/
  ADWs/                    # Agent-Driven Workflows
    runner.py              # Motor de execução principal (Rich CLI, logging, notificação Telegram)
    routines/              # Scripts de rotinas (good_morning, eod, memory_sync, etc.)
    logs/                  # Logs de execução JSONL + métricas
  dashboard/
    backend/               # Flask API
      app.py               # Factory da aplicação + inicialização
      models.py            # Modelos SQLAlchemy (User, AuditLog, ScheduledTask, Trigger, etc.)
      licensing.py         # Registro de licença com privacidade
      routes/              # 23 módulos de rotas (auth, triggers, tasks, mempalace, etc.)
    frontend/              # React + TypeScript + Vite
      src/pages/           # 26 componentes de página (Overview, Agents, Skills, Triggers, etc.)
      src/components/      # Componentes compartilhados (Sidebar, MetricCard, etc.)
      src/lib/api.ts       # Cliente HTTP
      src/context/         # AuthContext
    data/                  # SQLite DB + secret key (gitignored)
  site/                    # Site de marketing (React + Vite + Radix UI + shadcn)
    src/pages/             # Home, Docs, NotFound
    src/components/ui/     # Biblioteca de componentes shadcn
  social-auth/             # Servidor OAuth para YouTube, Instagram, LinkedIn, Twitter, TikTok, Twitch
  config/                  # Configurações YAML (triggers.yaml, routines.yaml, workspace.yaml)
  .claude/                 # Configuração do Claude Code
    agents/                # 16 definições de agentes
    skills/                # ~130 definições de skills
    commands/              # Definições de slash commands
    templates/html/        # 17 templates HTML de relatórios (tema escuro)
    agent-memory/          # Memória persistente por agente
    rules/                 # Regras do projeto (agents, integrations, routines, skills)
  memory/                  # Base de conhecimento de duas camadas (hot cache + deep storage)
  workspace/               # Pastas de domínio (daily-logs, projects, finance, etc.)
  backups/                 # ZIPs de backup locais
  docs/                    # Documentação voltada ao usuário
  Makefile                 # 40+ targets make para todas as operações
  docker-compose.yml       # 3 serviços: dashboard, telegram, runner
  scheduler.py             # Scheduler cron
  setup.py                 # Wizard de setup interativo
  backup.py                # Sistema de backup/restore
```

## Resumo da Stack Tecnológica

**Backend**: Python 3.10+, Flask 3, SQLAlchemy, Flask-Login, bcrypt, Rich, PyYAML, python-dotenv, flask-sock (WebSocket)

**Frontend do Dashboard**: React 19, TypeScript 6, Vite 8, Tailwind CSS 4, Recharts, Lucide React, xterm.js, react-router-dom 7, react-markdown

**Site de Marketing**: React, TypeScript, Vite, Radix UI (suíte completa), shadcn/ui, Tailwind CSS

**Infraestrutura**: Docker Compose, SQLite (modo WAL), screen (para bots em background), uv (gerenciador de pacotes Python)

**Execução**: Claude Code CLI como motor de IA, invocado pelo ADW runner com `--print --output-format json`

## Checklist de Primeiros Passos

1. Clone o repositório
2. Execute `make setup` para iniciar o wizard de setup interativo
3. Copie `.env.example` para `.env` e preencha as chaves de API
4. Instale dependências Python: `uv sync` (ou `pip install -e .`)
5. Instale dependências do frontend: `cd dashboard/frontend && npm install`
6. Faça o build do frontend: `cd dashboard/frontend && npm run build`
7. Inicie o dashboard: `make dashboard-app` (serve na porta 8080)
8. Opcionalmente inicie o scheduler: `make scheduler`
9. Opcionalmente inicie o bot do Telegram: `make telegram`

## Próximos Passos

- Consulte `architecture.md` para design e padrões do sistema
- Consulte `data-flow.md` para detalhes de integração e movimentação de dados
- Consulte `development-workflow.md` para branching e setup de desenvolvimento local
- Consulte `ROUTINES.md` para o cronograma completo de rotinas e mapeamento de templates
- Consulte `ROADMAP.md` para funcionalidades planejadas

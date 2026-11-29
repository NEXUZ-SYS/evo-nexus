---
type: doc
name: data-flow
description: How data moves through the system and external integrations
category: data-flow
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

# Fluxo de Dados e Integrações

## Dependências entre Módulos

```
dashboard/frontend  -->  dashboard/backend (API REST via HTTP)
dashboard/backend   -->  SQLite (models.py via SQLAlchemy)
dashboard/backend   -->  .claude/ (lê arquivos de agentes/skills/templates)
dashboard/backend   -->  ADWs/logs/ (lê logs de execução + métricas)
dashboard/backend   -->  memory/ (lê/escreve arquivos de memória)
dashboard/backend   -->  config/ (lê configs YAML)
scheduler.py        -->  ADWs/runner.py (executa rotinas)
ADWs/runner.py      -->  Claude Code CLI (subprocesso)
Claude Code CLI     -->  MCP servers (Google, Linear, Notion, etc.)
Claude Code CLI     -->  APIs externas (Stripe, Omie, Discord, etc.)
Claude Code CLI     -->  .claude/agents/ + skills/ (lê definições)
Claude Code CLI     -->  memory/ (lê/escreve durante execução)
Claude Code CLI     -->  workspace/ (lê/escreve arquivos de domínio)
social-auth/        -->  Provedores OAuth (YouTube, Instagram, LinkedIn, etc.)
backup.py           -->  Arquivos do workspace + S3 (opcional)
```

## Camada de Serviços

O backend (`dashboard/backend/routes/`) fornece estes grupos de serviços:

| Serviço | Módulo de Rota | Fonte de Dados | Escreve Em |
|---------|---------------|----------------|-----------|
| Auth | `auth_routes.py` | Tabelas `users`, `roles`, `audit_log` | SQLite |
| Overview | `overview.py` | Arquivos de agentes/skills/rotinas + logs | — (somente leitura) |
| Agents | `agents.py` | Arquivos `.claude/agents/*.md` | — (somente leitura) |
| Skills | `skills.py` | Arquivos `.claude/skills/**/*.md` | — (somente leitura) |
| Routines | `routines.py` | `ADWs/routines/`, `config/routines.yaml` | ADW runner (execução) |
| Triggers | `triggers.py` | Tabelas `triggers`, `trigger_executions` + `config/triggers.yaml` | SQLite, Claude CLI |
| Tasks | `tasks.py` | Tabela `scheduled_tasks` | SQLite, Claude CLI |
| Scheduler | `scheduler.py` | Status do processo do scheduler | Controle do scheduler |
| Memory | `memory.py` | Diretório `memory/` | Arquivos em `memory/` |
| MemPalace | `mempalace.py` | `memory/` + análise do CLAUDE.md | — (somente leitura) |
| Costs | `costs.py` | `ADWs/logs/metrics.json` | — (somente leitura) |
| Integrations | `integrations.py` | `.env` + verificações de saúde das integrações | — (somente leitura) |
| Backups | `backups.py` | Diretório `backups/` + S3 | ZIPs de backup |
| Config | `config.py` | Tabela `runtime_configs` | SQLite |
| Systems | `systems.py` | Tabela `systems` | SQLite |
| Files | `files.py` | Sistema de arquivos do workspace | — (somente leitura) |
| Services | `services.py` | Status Docker/processos + terminal | WebSocket |

## Fluxo de Alto Nível

```mermaid
flowchart TD
    subgraph User
        Browser[Browser]
        CLI[Claude Code CLI]
    end

    subgraph Dashboard
        FE[React Frontend<br/>port 5173/8080]
        BE[Flask Backend<br/>port 8080]
        DB[(SQLite<br/>evonexus.db)]
    end

    subgraph Execution
        SCHED[Scheduler<br/>scheduler.py]
        RUNNER[ADW Runner<br/>runner.py]
        CLAUDE[Claude Code<br/>subprocess]
    end

    subgraph Storage
        MEM[memory/]
        WS[workspace/]
        LOGS[ADWs/logs/]
        CFG[config/*.yaml]
        AGENTS[.claude/agents/]
        SKILLS[.claude/skills/]
    end

    subgraph External
        MCP[MCP Servers<br/>Google, Linear, Notion, Figma]
        API[REST APIs<br/>Stripe, Omie, Discord, Fathom]
        OAUTH[OAuth Providers<br/>YouTube, Instagram, LinkedIn]
        TELE[Telegram Bot]
        WEBHOOK[Incoming Webhooks]
    end

    Browser --> FE
    FE -->|REST API| BE
    BE --> DB
    BE -->|reads| MEM
    BE -->|reads| LOGS
    BE -->|reads| CFG
    BE -->|reads| AGENTS
    BE -->|reads| SKILLS

    SCHED -->|spawns| RUNNER
    BE -->|triggers| RUNNER
    RUNNER -->|subprocess| CLAUDE
    CLAUDE -->|reads| AGENTS
    CLAUDE -->|reads| SKILLS
    CLAUDE -->|reads/writes| MEM
    CLAUDE -->|reads/writes| WS
    CLAUDE --> MCP
    CLAUDE --> API
    RUNNER -->|writes| LOGS
    RUNNER -->|notifies| TELE

    WEBHOOK -->|POST /api/triggers/webhook/:id| BE
    BE -->|fires trigger| RUNNER

    CLI -->|direct use| CLAUDE
```

### Fluxo de Requisição: Usuário do Dashboard Visualiza Agentes

1. Browser carrega a página `/#/agents` (`dashboard/frontend/src/pages/Agents.tsx`)
2. React chama `GET /api/agents` via wrapper fetch em `api.ts`
3. Rota Flask (`routes/agents.py`) escaneia arquivos `.claude/agents/*.md`
4. Faz o parse do frontmatter YAML + conteúdo markdown de cada arquivo de agente
5. Retorna array JSON de objetos de agente
6. React renderiza cards de agentes com metadados

### Fluxo de Requisição: Webhook de Trigger Dispara

1. Serviço externo envia `POST /api/triggers/webhook/:id` com payload
2. Flask valida que o trigger existe e está habilitado (`routes/triggers.py`)
3. Cria um registro `TriggerExecution` (status: pending)
4. Executa Claude Code CLI via ADW runner com o payload de ação do trigger
5. Runner captura a saída, escreve log em `ADWs/logs/`
6. Atualiza `TriggerExecution` com resultado (completed/failed)

### Fluxo de Requisição: Rotina Agendada Executa

1. `scheduler.py` verifica o relógio contra o cronograma de rotinas
2. Chama `run_adw(name, script)` que invoca `ADWs/routines/<script>.py`
3. O script de rotina chama `ADWs/runner.py:run()` com um prompt e agente
4. Runner executa `claude --print --output-format json -p "<prompt>" --agent "<agent>"`
5. Claude Code carrega persona do agente, skills, memória e executa
6. Runner faz parse da saída JSON, extrai uso de tokens, escreve log JSONL
7. Se Telegram estiver configurado, envia notificação de resumo

## Integrações Externas

| Integração | Direção | Protocolo | Dados Trocados |
|-----------|---------|-----------|----------------|
| Google Calendar | Leitura/Escrita | MCP (OAuth) | Eventos, disponibilidade |
| Gmail | Leitura/Escrita | MCP (OAuth) | Emails, rascunhos |
| Linear | Leitura/Escrita | MCP (chave API) | Issues, projetos, status |
| GitHub | Leitura/Escrita | MCP + CLI `gh` | PRs, issues, releases, reviews |
| Notion | Leitura/Escrita | MCP (OAuth) | Páginas, databases |
| Telegram | Leitura/Escrita | Bot API + Plugin MCP | Mensagens, notificações |
| Discord | Leitura/Escrita | Bot API + Plugin MCP | Mensagens, canais, reações |
| Stripe | Leitura | API REST | Cobranças, assinaturas, MRR |
| Omie ERP | Leitura/Escrita | API REST | Clientes, notas fiscais (NF-e), financeiro |
| Fathom | Leitura | API REST | Transcrições de reuniões, itens de ação |
| Todoist | Leitura/Escrita | CLI | Tarefas, projetos |
| YouTube | Leitura | OAuth + API REST | Análises do canal, estatísticas de vídeos |
| Instagram | Leitura | OAuth + API REST | Análises do perfil, métricas de posts |
| LinkedIn | Leitura | OAuth + API REST | Análises de perfil/organização |
| Evolution API | Leitura/Escrita | API REST | Mensagens WhatsApp, grupos |
| Canva | Leitura/Escrita | MCP | Designs, apresentações |
| Figma | Leitura | MCP | Arquivos de design, protótipos |
| Amplitude | Leitura | MCP | Análises de produto |
| Intercom | Leitura/Escrita | MCP | Conversas de suporte |
| HubSpot | Leitura/Escrita | MCP | Contatos CRM, deals |
| Servidor de licenciamento | Escrita (uma vez) | API REST | Registro de instalação |

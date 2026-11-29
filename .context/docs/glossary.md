---
type: doc
name: glossary
description: Project terminology, type definitions, domain entities, and business rules
category: glossary
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

# Glossário e Conceitos de Domínio

## Definições de Tipos

Estes são os modelos SQLAlchemy definidos em `dashboard/backend/models.py`:

| Modelo | Tabela | Propósito |
|--------|--------|-----------|
| `User` | `users` | Usuário do dashboard com username, email, hash de senha, role, avatar |
| `AuditLog` | `audit_log` | Log imutável de ações do usuário (ação, recurso, detalhe, IP) |
| `ScheduledTask` | `scheduled_tasks` | Tarefas únicas ou futuras com tipo (skill/prompt/script), agente, status |
| `Trigger` | `triggers` | Automação orientada a eventos (tipo webhook/evento, fonte, payload de ação) |
| `TriggerExecution` | `trigger_executions` | Histórico de execução de triggers (status, duração, resultado) |
| `RuntimeConfig` | `runtime_configs` | Armazenamento chave-valor de configuração em runtime |
| `System` | `systems` | Registro de sistemas externos (nome, URL, container, tipo) |
| `Role` | `roles` | Role RBAC com blob JSON de permissões |

## Enumerações

### Roles de Usuário
- `admin` — Acesso total a todos os recursos
- `operator` — Pode visualizar e executar, mas não gerenciar usuários ou auditoria
- `viewer` — Acesso somente leitura a dashboards

### Status de Tarefa
`pending` | `running` | `completed` | `failed` | `cancelled`

### Tipos de Ação de Tarefa / Trigger
`skill` | `prompt` | `script`

### Tipos de Trigger
`webhook` | `event`

### Fontes de Trigger
`github` | `stripe` | `linear` | `telegram` | `discord` | `custom`

### Tipos de Sistema
`docker` | `external` | `iframe`

### Permissões de Recurso
Cada recurso suporta um subconjunto de ações: `view`, `execute`, `manage`

Recursos: `chat`, `services`, `systems`, `integrations`, `reports`, `agents`, `memory`, `skills`, `costs`, `config`, `users`, `audit`, `files`, `templates`, `routines`, `scheduler`, `tasks`, `triggers`, `mempalace`

## Termos Principais

| Termo | Definição |
|-------|-----------|
| **ADW** | Agent-Driven Workflow. Um script Python em `ADWs/routines/` que invoca o Claude Code CLI para executar uma rotina de negócios (ex.: briefing matinal, pulso financeiro). |
| **Agent** | Uma persona de IA especializada definida em `.claude/agents/<name>.md`. Cada agente tem um domínio (finanças, projetos, comunidade, etc.), personalidade e anti-patterns. São 16 agentes core. |
| **Skill** | Uma capacidade reutilizável definida em `.claude/skills/<prefix>/<name>.md`. Skills são invocadas por agentes durante a execução. ~130 skills organizadas por prefixo (social-, fin-, int-, etc.). |
| **Routine** | Um ADW agendado. Rotinas core executam diariamente/semanalmente/mensalmente via scheduler. Rotinas customizadas ficam em `ADWs/routines/custom/` (gitignored). |
| **Trigger** | Uma automação orientada a eventos que reage a eventos externos (webhooks do GitHub, Stripe, etc.) e executa uma skill, prompt ou script. Definido em `config/triggers.yaml` ou via interface do dashboard. |
| **Memory** | O sistema de conhecimento de duas camadas. Hot cache no `CLAUDE.md` (fatos-chave, termos, pessoas). Deep storage em `memory/` (perfis completos, glossário, detalhes de projetos). Operações: ingest, query, lint. |
| **MemPalace** | Uma visualização em grafo do sistema de memória, mostrando relacionamentos entre entradas de memória. Acessível via dashboard. |
| **Runner** | O motor de execução em `ADWs/runner.py`. Executa Claude Code CLI como subprocesso, captura saída JSON, registra métricas, envia notificações via Telegram. |
| **Scheduler** | O loop cron em `scheduler.py` que executa rotinas no cronograma. Lê do cronograma hardcoded + `config/routines.yaml`. |
| **MCP** | Model Context Protocol. Usado para conectar o Claude Code a serviços externos (Google, Linear, Notion, etc.) via servidores MCP configurados em `.mcp.json`. |
| **Workspace** | O diretório raiz contendo todos os dados operacionais. Pastas de domínio (daily-logs, projects, finance, etc.) ficam sob a raiz do workspace ou `workspace/`. |
| **Dashboard** | O painel de administração web (Flask + React) para monitorar agentes, rotinas, custos, memória, triggers e mais. Roda na porta 8080. |
| **Nxz** | Nxz Sistemas Inteligentes, a empresa que construiu o EvoNexus. |
| **Evolution API** | Um projeto open-source de API WhatsApp da EvolutionAPI. EvoNexus integra-se com ele para mensagens via WhatsApp. |
| **EvoGo** | Evolution Go, um companion baseado em Go da Evolution API. |
| **Hot cache** | O arquivo `CLAUDE.md`, que contém contexto frequentemente necessário (pessoas, termos, projetos, preferências). Carregado automaticamente pelo Claude Code. |
| **Deep storage** | A árvore de diretórios `memory/` com perfis completos, detalhes de projetos, glossário e arquivos de contexto. Consultado sob demanda. |
| **Seed** | Dados padrão criados na primeira inicialização: roles embutidas (admin, operator, viewer) e sistemas padrão. Veja `models.py:seed_roles()` e `seed_systems()`. |
| **WAL mode** | SQLite Write-Ahead Logging. Habilitado na inicialização para acesso de leitura concorrente. |
| **Rich** | Biblioteca Python usada pelo ADW runner para saída formatada no terminal (painéis, progresso, cores). |
| **Custom agent** | Agentes criados pelo usuário com prefixo `custom-` em `.claude/agents/`. Gitignored, pessoais ao workspace. |
| **Agent memory** | Armazenamento persistente por agente em `.claude/agent-memory/<agent-name>/`. Usado para manter contexto entre sessões. |

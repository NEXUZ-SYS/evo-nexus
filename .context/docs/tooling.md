---
type: doc
name: tooling
description: Scripts, IDE settings, automation, and developer productivity tips
category: tooling
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

# Guia de Ferramentas e Produtividade

## Ferramentas Necessárias

| Ferramenta | Versão | Propósito | Instalação |
|------------|--------|-----------|------------|
| Python | >= 3.10 | Backend, ADWs, scheduler, backup, setup | Gerenciador de pacotes do sistema |
| Node.js | LTS | Builds do frontend | [nodejs.org](https://nodejs.org) |
| npm | (incluído) | Gestão de pacotes JS | Vem com Node.js |
| uv | mais recente | Gestão de pacotes Python (rápido) | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Claude Code | mais recente | Motor de execução de IA | `npm install -g @anthropic-ai/claude-code` |
| Git | >= 2.x | Controle de versão | Gerenciador de pacotes do sistema |
| GNU Make | >= 4.x | Executor de tarefas | Pré-instalado na maioria dos sistemas |

### Ferramentas Opcionais

| Ferramenta | Propósito | Quando Necessário |
|------------|-----------|-------------------|
| Docker + Docker Compose | Deploy containerizado | Deploy em produção/VPS |
| screen | Gestão de processos em background | Executando bots Telegram/Discord localmente |
| CLI `gh` | Operações GitHub | Ao usar a integração com GitHub |
| CLI `todoist` | Gestão de tarefas Todoist | Ao usar a integração com Todoist |
| AWS CLI | Upload de backups para S3 | Ao usar `make backup-s3` |

## Automação Recomendada

### Makefile (Executor Principal de Tarefas)

O `Makefile` na raiz do projeto é o ponto de entrada central para todas as operações. Execute `make help` para ver todos os 40+ targets.

**Targets principais:**

```bash
make setup              # Wizard de setup interativo
make dashboard-app      # Build frontend + inicia Flask (porta 8080)
make scheduler          # Inicia scheduler de rotinas
make run R=<id>         # Executa qualquer rotina por ID
make list-routines      # Lista todas as rotinas disponíveis
```

**Gestão de servidores:**

```bash
make telegram           # Inicia bot Telegram em screen
make telegram-stop      # Para bot Telegram
make discord-channel    # Inicia bot do canal Discord
make imessage           # Inicia canal iMessage
```

**Monitoramento:**

```bash
make metrics            # Uso de tokens + custo por rotina
make logs               # Logs JSONL mais recentes
make logs-detail        # Listagem detalhada de logs
make logs-tail          # Saída completa do log mais recente
```

**Backup/restore:**

```bash
make backup             # Backup local
make backup-s3          # Backup local + S3
make restore FILE=<path> MODE=merge  # Restaurar a partir de backup
make backup-list        # Listar backups disponíveis
```

**Docker:**

```bash
make docker-build       # Build das imagens
make docker-dashboard   # Inicia container do dashboard
make docker-telegram    # Inicia container do Telegram
make docker-run ADW=good_morning.py  # Executa rotina no Docker
make docker-down        # Para todos os containers
make docker-logs        # Tail dos logs dos containers
```

**Experimental (equipes de agentes):**

```bash
make team-strategy      # Digest estratégico via agentes paralelos (~3-5x custo de tokens)
make team-dashboard     # Dashboard via agentes paralelos
make team-weekly        # Revisão semanal via agentes paralelos
```

### Scheduler (`scheduler.py`)

Executa como processo persistente (`make scheduler`). Executa rotinas nos horários configurados:

- Rotinas diárias: briefing matinal (07:00), triagem de email (07:15), sync de reuniões (a cada 30min), análises sociais (18:00), licenciamento (18:30), pulso financeiro (19:00), comunidade (20:00), EOD (21:00), sync de memória (21:15), dashboard (21:30)
- Rotinas semanais: Financeiro semanal, licenciamento semanal, revisão semanal, tendências, digest estratégico, revisões Linear/GitHub, comunidade semanal, lint de memória, check-in de saúde
- Rotinas mensais: Kickoff de fechamento, comunidade mensal, licenciamento mensal, social mensal

Rotinas customizadas podem ser adicionadas via `config/routines.yaml`.

### Sistema de Backup (`backup.py`)

Backup completo do workspace com:
- Coleta seletiva de arquivos (dados operacionais gitignored: .env, memory, agent-memory, logs, DB)
- Compressão ZIP com manifest (contagem de arquivos, tamanhos, checksums)
- Upload opcional para S3 com bucket e prefixo configuráveis
- Restauração com modos merge ou replace
- Listagem de backups locais e S3

### ADW Runner (`ADWs/runner.py`)

O motor de execução para todas as rotinas:
- Invoca Claude Code CLI como subprocesso com `--print --output-format json`
- Saída Rich no terminal (painéis, indicadores de progresso)
- Escrita de logs JSONL em `ADWs/logs/`
- Agregação de métricas em `ADWs/logs/metrics.json`
- Extração de tokens e custos da saída do Claude CLI
- Notificação opcional via Telegram na conclusão
- Timeout de 900 segundos por rotina

### Wizard de Setup (`setup.py`)

Setup guiado interativo:
- Verifica pré-requisitos (Python, Node, uv, Claude Code)
- Cria estrutura de diretórios
- Gera `.env` a partir do template
- Instala dependências Python e Node
- Executa build inicial do frontend

### Build de Documentação

```bash
make docs-build         # Regenera docs/llms-full.txt + sincroniza com site/public/docs/
```

Concatena todos os arquivos `docs/*.md` em um único `llms-full.txt` para consumo por LLMs, depois copia os docs para o diretório público do site de marketing.

### Configuração de IDE

Nenhuma configuração específica de IDE é distribuída. Recomendações:
- **VSCode**: Instalar extensões ESLint, Tailwind CSS IntelliSense, Python
- **Cursor/Claude Code**: O diretório `.claude/` fornece contexto completo (CLAUDE.md, rules, agents, skills)
- **Python LSP**: Apontar para o ambiente virtual gerenciado pelo uv (`.venv/`)

### Arquivos de Ambiente

| Arquivo | Propósito |
|---------|-----------|
| `.env` | Ambiente ativo (gitignored) |
| `.env.example` | Template com todas as variáveis documentadas |
| `config/workspace.yaml` | Configurações no nível do workspace |
| `config/routines.yaml` | Cronograma de rotinas customizadas |
| `config/triggers.yaml` | Definições de triggers de eventos |
| `.mcp.json` | Configuração de servidores MCP para o Claude Code |
| `pyproject.toml` | Metadados do projeto Python + dependências |
| `dashboard/frontend/package.json` | Dependências do frontend |
| `site/package.json` | Dependências do site de marketing |

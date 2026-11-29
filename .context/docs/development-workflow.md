---
type: doc
name: development-workflow
description: Day-to-day engineering processes, branching, and contribution guidelines
category: workflow
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

# Fluxo de Desenvolvimento

## Branching e Releases

- **Branch principal**: `main` — sempre pronta para deploy
- **Branches de feature**: `feature/<name>` ou `<name>` — curta duração, mergeadas via PR
- **Tags de release**: Versionamento semântico (`v0.11.1`), tags na main
- **Estilo de commit**: Prefixos estilo Conventional Commits observados no histórico: `release:`, `fix:`, `feat:`, etc.
- **Changelog**: Mantido manualmente em `CHANGELOG.md`

### Processo de Release

1. Atualize a versão em `pyproject.toml`
2. Atualize o `CHANGELOG.md` com as notas de release
3. Faça commit com `release: vX.Y.Z — descrição`
4. Crie tag se necessário
5. Faça rebuild do dashboard: `make dashboard-app`
6. Para deploys Docker: `make docker-build && docker compose up -d`

## Desenvolvimento Local

### Pré-requisitos

- Python >= 3.10
- Node.js (para builds do frontend)
- [uv](https://github.com/astral-sh/uv) (gerenciador de pacotes Python recomendado, fallback: pip)
- Claude Code CLI (comando `claude` disponível no PATH)
- Opcional: Docker + Docker Compose para deploy containerizado

### Setup Inicial

```bash
# 1. Execute o wizard de setup interativo
make setup

# 2. Configure o ambiente
cp .env.example .env
# Edite .env com suas chaves de API

# 3. Instale dependências Python
uv sync

# 4. Instale dependências do frontend
cd dashboard/frontend && npm install
cd ../../site && npm install
```

### Executando Localmente

```bash
# Dashboard completo (build frontend + inicia Flask)
make dashboard-app
# Acesse em http://localhost:8080

# Servidor de dev do frontend (hot reload)
cd dashboard/frontend && npm run dev
# Acesse em http://localhost:5173 (chamadas API proxiadas para :8080)

# Dev do site de marketing
cd site && npm run dev

# Executar uma rotina específica
make run R=morning

# Iniciar o scheduler
make scheduler

# Iniciar bot do Telegram
make telegram

# Iniciar canal Discord
make discord-channel
```

### Targets Principais do Make

| Comando | Propósito |
|---------|-----------|
| `make help` | Listar todos os targets disponíveis |
| `make setup` | Wizard de setup interativo |
| `make dashboard-app` | Build + servir dashboard |
| `make scheduler` | Iniciar scheduler de rotinas |
| `make run R=<id>` | Executar qualquer rotina por ID |
| `make list-routines` | Listar todas as rotinas disponíveis |
| `make backup` | Criar backup local |
| `make backup-s3` | Criar backup + upload para S3 |
| `make restore FILE=<path>` | Restaurar a partir de backup |
| `make metrics` | Mostrar métricas de tokens/custos |
| `make logs` | Mostrar logs de execução mais recentes |
| `make docs-build` | Regenerar docs + sincronizar com site |

### Desenvolvimento com Docker

```bash
# Build das imagens
make docker-build

# Iniciar container do dashboard
make docker-dashboard

# Iniciar container do bot Telegram
make docker-telegram

# Executar rotina no Docker
make docker-run ADW=good_morning.py

# Ver logs
make docker-logs

# Parar tudo
make docker-down
```

### Estrutura do Projeto para Desenvolvedores

- **Alterações no backend**: Edite arquivos em `dashboard/backend/`. Flask faz auto-reload no modo dev.
- **Alterações no frontend**: Execute `npm run dev` em `dashboard/frontend/` para hot reload. O servidor de dev faz proxy das chamadas API para o backend.
- **Novo agente**: Crie `.claude/agents/<name>.md` com frontmatter YAML definindo persona, domínio e anti-patterns.
- **Nova skill**: Crie `.claude/skills/<prefix>/<name>.md`. Atualize o índice `.claude/skills/CLAUDE.md`.
- **Nova rotina**: Crie `ADWs/routines/<name>.py` usando a API do runner. Adicione um target no Makefile ou entrada em `config/routines.yaml`.
- **Novo trigger**: Adicione em `config/triggers.yaml` ou crie via interface do dashboard.

## Expectativas de Code Review

- Todas as alterações em arquivos core (`dashboard/backend/`, `ADWs/runner.py`, `scheduler.py`, `backup.py`) devem ser revisadas
- Definições de agentes e skills (`.claude/agents/`, `.claude/skills/`) podem ser iteradas mais livremente
- Arquivos de memória (`memory/`) e arquivos do workspace não são revisados (são dados operacionais)
- Agentes customizados (`custom-*.md`) e rotinas customizadas (`ADWs/routines/custom/`) são gitignored e pessoais
- Garanta que `.env` e `dashboard/data/` nunca sejam commitados (ambos são gitignored)
- Lint do frontend: `cd dashboard/frontend && npm run lint`
- Atualmente não existe suíte de testes automatizados (veja `testing-strategy.md` para a abordagem)

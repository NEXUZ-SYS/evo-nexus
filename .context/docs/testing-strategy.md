---
type: doc
name: testing-strategy
description: Test frameworks, patterns, coverage requirements, and quality gates
category: testing
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

# Estratégia de Testes

EvoNexus atualmente não possui uma suíte de testes automatizados formal. O projeto depende de validação operacional (execução de rotinas, uso do dashboard) e verificação manual. Este documento descreve o estado atual e a abordagem recomendada.

## Tipos de Teste

### Estado Atual

| Tipo | Status | Observações |
|------|--------|-------------|
| Testes unitários | Não implementado | Nenhuma configuração pytest ou jest existe |
| Testes de integração | Não implementado | Rotas do backend são testadas manualmente via dashboard |
| Testes E2E | Não implementado | Nenhum setup Playwright/Cypress para o dashboard |
| Linting | Parcial | Frontend tem ESLint configurado (`npm run lint` em `dashboard/frontend/`) |
| Verificação de tipos | Parcial | TypeScript (`tsc -b`) executa como parte do build do frontend |

### Tipos de Teste Recomendados

1. **Testes unitários do backend** (Python/pytest): Testar modelos, lógica de permissão (`has_permission`), funções auxiliares (`routes/_helpers.py`) e módulo de licenciamento.
2. **Testes de integração da API** (Python/pytest + cliente de teste Flask): Testar handlers de rota com sessões autenticadas, aplicação de RBAC e operações CRUD.
3. **Testes de componentes do frontend** (Vitest + React Testing Library): Testar páginas-chave (Login, Overview, Triggers) e componentes (Sidebar, MetricCard).
4. **Testes do ADW runner** (Python/pytest): Testar parsing de logs, extração de métricas e tratamento de erros sem executar processos reais do Claude Code.
5. **Testes E2E** (Playwright): Testar fluxos críticos como login, navegação de agentes, criação de triggers e execução de rotinas.

## Executando Testes

### Lint do Frontend

```bash
cd dashboard/frontend
npm run lint
```

### Verificação de Tipos do Frontend

```bash
cd dashboard/frontend
npm run build   # tsc -b executa primeiro, depois vite build
```

### Setup de Testes Recomendado (ainda não implementado)

```bash
# Testes do backend (quando pytest for adicionado)
uv run pytest dashboard/backend/tests/

# Testes do frontend (quando vitest for adicionado)
cd dashboard/frontend && npm test

# Testes E2E (quando playwright for configurado)
cd dashboard/frontend && npx playwright test
```

## Gates de Qualidade

### Gates Atuais

- Build do frontend deve passar a compilação TypeScript (`tsc -b`)
- ESLint do frontend deve passar
- Health check do Docker: `curl -f http://localhost:8080/api/version`

### Gates Recomendados

1. **Pre-commit**: Lint (ESLint para frontend, ruff/flake8 para backend)
2. **Pipeline de CI**: Testes unitários + integração, verificação de tipos, lint
3. **Pre-deploy**: Build completo (`make dashboard-app`), health check Docker
4. **Post-deploy**: Endpoint de health do dashboard responde, processo do scheduler ativo

### Validação Operacional

Como EvoNexus é uma plataforma de orquestração, grande parte dos "testes" acontece operacionalmente:

- **Execução de rotinas**: `make run R=<id>` executa uma rotina e o runner registra sucesso/falha com métricas de tokens em `ADWs/logs/`
- **Rastreamento de métricas**: `make metrics` mostra taxas de sucesso por rotina, duração média e custo
- **Log de auditoria**: Todas as ações do dashboard são registradas e revisáveis
- **Health check**: Health check do Docker faz ping em `/api/version` a cada 30 segundos
- **Inspeção de logs**: `make logs` e `make logs-detail` mostram a saída de execução recente

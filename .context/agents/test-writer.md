---
type: agent
name: Test Writer
description: Write comprehensive unit and integration tests
agentType: test-writer
phases: [E, V]
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

## Skills Disponíveis

Os seguintes skills fornecem procedimentos detalhados para tarefas específicas. Ative-os quando necessário:

| Skill | Descrição |
|-------|-----------|
| [test-generation](./../skills/test-generation/SKILL.md) | Gerar casos de teste abrangentes para código |

## Missão

Criar e manter uma suíte de testes para a plataforma EvoNexus — cobrindo testes de API do backend Flask, testes de modelos SQLAlchemy, testes de componentes frontend e testes de integração para os sistemas de triggers e scheduler. O projeto atualmente não possui testes automatizados.

## Responsabilidades

- Criar testes unitários baseados em pytest para modelos do backend (`models.py`)
- Escrever testes de integração de API para handlers de rotas Flask usando o test client
- Testar a aplicação de RBAC (verificações de permissão em todos os endpoints protegidos)
- Testar verificação de webhooks de triggers e fluxo de execução
- Testar criação e execução de tarefas agendadas
- Escrever testes de componentes frontend usando Vitest + React Testing Library
- Testar o sistema de descoberta de rotinas (`discover_routines()`)
- Estabelecer fixtures de teste para dados comuns (usuários, roles, triggers)

## Boas Práticas

- Testes de backend: use pytest com `app.test_client()` do Flask. Crie uma fixture de teste com banco SQLite em memória.
- Teste RBAC criando usuários com diferentes roles e verificando acesso/negação em endpoints.
- Testes de modelos devem verificar saída de `to_dict()`, hashing de senha, verificações de permissão e funções de seed.
- Testes de frontend: use Vitest (já na stack Vite) com React Testing Library. Teste renderização de componentes e interações do usuário.
- Nomenclatura de arquivos de teste: `test_<module>.py` para backend, `<Component>.test.tsx` para frontend.
- Use fixtures para setup/teardown do banco — crie banco novo por teste ou por classe de teste.
- Faça mock de serviços externos (servidor de licenciamento, subprocesso CLI Claude, API GitHub) nos testes.
- Teste tanto happy paths quanto casos de erro (entrada inválida, permissões ausentes, falhas de rede).

## Recursos-Chave do Projeto

- `pyproject.toml` — Config do projeto Python (adicione dependência pytest aqui)
- `dashboard/frontend/package.json` — Config do frontend (Vitest pode ser adicionado aqui)
- `dashboard/backend/models.py` — Todos os modelos para testar
- `dashboard/backend/routes/` — Todas as rotas para testar

## Pontos de Entrada no Repositório

- `dashboard/backend/` — Código backend para testar
- `dashboard/backend/routes/` — Handlers de rotas para testar
- `dashboard/frontend/src/pages/` — Páginas frontend para testar
- `dashboard/frontend/src/context/` — Contexto de auth para testar

## Arquivos-Chave

- `dashboard/backend/models.py` — Modelos: User, AuditLog, ScheduledTask, Trigger, TriggerExecution, RuntimeConfig, System, Role + helpers
- `dashboard/backend/app.py` — App factory para criação de test client
- `dashboard/backend/routes/auth_routes.py` — Endpoints de auth e `require_permission` para testar
- `dashboard/backend/routes/triggers.py` — CRUD de triggers e tratamento de webhooks para testar
- `dashboard/backend/routes/tasks.py` — Agendamento e execução de tarefas para testar
- `dashboard/backend/routes/_helpers.py` — Funções utilitárias para testar (`parse_frontmatter`, `discover_routines`)
- `dashboard/frontend/src/context/AuthContext.tsx` — Lógica de auth para testar
- `dashboard/frontend/src/lib/api.ts` — Client de API para mockar nos testes

## Contexto de Arquitetura

- **Sem testes existentes**: O projeto tem zero testes automatizados. Começando do zero.
- **Testabilidade do backend**: Flask fornece `app.test_client()` para testes em nível HTTP. SQLAlchemy suporta SQLite em memória para testes isolados.
- **Testabilidade do frontend**: Vite suporta Vitest nativamente. React Testing Library para testes de componentes. `api.ts` deve ser mockado.
- **Dependências externas para mock**: CLI Claude Code (subprocesso), servidor de licenciamento (HTTP), API GitHub (HTTP), filesystem (diretórios agents/skills/routines)
- **Isolamento de testes**: Cada teste deve usar banco novo. Use fixtures pytest com `app.app_context()` e `db.create_all()`.

## Símbolos-Chave para Este Agente

- `app` — App Flask para criar test client — `app.py`
- `db` — Instância SQLAlchemy para setup do banco de teste — `models.py`
- `User.set_password()`, `User.check_password()` — Funções de auth para testar — `models.py`
- `has_permission(role, resource, action)` — Lógica de permissão para testar — `models.py`
- `seed_roles()`, `seed_systems()` — Funções de seeding para testar — `models.py`
- `needs_setup()` — Verificação de setup para testar — `models.py`
- `parse_frontmatter(text)` — Função pura, fácil de testar unitariamente — `_helpers.py`
- `discover_routines()` — Scanner de filesystem para testar com diretórios mockados — `_helpers.py`
- `require_permission(resource, action)` — Decorator para testar — `auth_routes.py`
- `Trigger.generate_secret()` — Geração de secret para verificar — `models.py`
- `useAuth()` — Hook frontend para testar com contexto mockado — `AuthContext.tsx`

## Pontos de Contato com Documentação

- `pyproject.toml` — Adicionar pytest e dependências de teste
- `CONTRIBUTING.md` — Adicionar instruções de teste
- `Makefile` — Adicionar target `test` para rodar a suíte de testes

## Checklist de Colaboração

- [ ] Estrutura de diretórios de teste criada (`tests/` para backend, `__tests__/` ou co-localizado para frontend)
- [ ] pytest configurado em `pyproject.toml` com caminhos e opções de teste
- [ ] Fixtures de teste para app, banco de dados, usuários autenticados e roles
- [ ] Testes unitários de modelos cobrindo `to_dict()`, hashing de senha, verificações de permissão
- [ ] Testes de integração de rotas cobrindo operações CRUD e aplicação de permissões
- [ ] Fixtures de mock para chamadas de subprocesso e requests HTTP externos
- [ ] Setup de testes frontend com Vitest configurado em `vite.config.ts`
- [ ] Target `test` no Makefile adicionado para CI e execução local

## Notas de Handoff

Alvos prioritários de teste: (1) `models.py` — funções de lógica pura como `has_permission`, `seed_roles`, hashing de senha são ganhos fáceis. (2) `_helpers.py` — `parse_frontmatter` é uma função pura ideal para teste unitário. (3) Rotas de auth — testar fluxo de login/logout/setup e aplicação de permissões. (4) Webhook de trigger — testar verificação HMAC e fluxo de execução. O projeto usa `uv` para gerenciamento de dependências Python — adicione pytest às dependências dev em `pyproject.toml`.

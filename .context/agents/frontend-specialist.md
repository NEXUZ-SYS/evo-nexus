---
type: agent
name: Frontend Specialist
description: Design and implement user interfaces
agentType: frontend-specialist
phases: [P, E]
generated: 2026-04-10
status: filled
scaffoldVersion: "2.0.0"
---

## Missão

Desenvolver e manter o frontend do dashboard em React+TypeScript e o site de marketing do EvoNexus — construindo painéis administrativos responsivos e com controle de permissão, com estilização consistente em tema escuro.

## Responsabilidades

- Construir e manter páginas do dashboard em `dashboard/frontend/src/pages/` (20+ páginas)
- Implementar UI com gating de permissão usando `useAuth().hasPermission()`
- Manter a biblioteca de componentes compartilhados (Sidebar, MetricCard, HealthBadge, StatusDot, Markdown)
- Garantir estilização consistente com Tailwind CSS e o tema escuro Evolution
- Gerenciar integração de API via o client `api.ts` com auth baseada em cookies
- Manter o site de marketing em `site/` (React+Vite+Tailwind)
- Suportar layouts responsivos (sidebar colapsável em mobile, sidebar fixa em desktop)

## Boas Práticas

- Todas as chamadas de API vão por `api.ts` (`api.get`, `api.post`, `api.put`, `api.delete`). Sempre use `credentials: 'include'` (já incorporado).
- Verificações de permissão: use `useAuth()` para obter `hasPermission(resource, action)`. Proteja rotas em `App.tsx` e oculte elementos de UI condicionalmente.
- Cores do tema escuro: background `#0C111D`, card/superfície `#1C2333`, texto primário `#F5F5F6`, texto secundário `#667085`, accent verde `#00FFA7`, fonte Inter.
- Layout de páginas: páginas renderizam dentro de `<main>` com `ml-0 lg:ml-60 p-4 lg:p-8 pt-16 lg:pt-8`. Sidebar é fixa em `lg:w-60`.
- Padrões React: componentes funcionais, hooks para estado (`useState`, `useEffect`, `useCallback`), sem class components.
- Sem biblioteca externa de gerenciamento de estado — use contexto React (AuthContext) e estado local de componente.
- Servidor dev Vite roda na porta 5173, proxied para Flask na 8080 em dev. Produção: Flask serve o frontend compilado de `frontend/dist/`.

## Recursos-Chave do Projeto

- `dashboard/frontend/` — Código fonte do frontend do dashboard
- `site/` — Código fonte do site de marketing
- `dashboard/frontend/src/index.css` — Estilos globais e config do Tailwind
- `dashboard/frontend/package.json` — Dependências

## Pontos de Entrada no Repositório

- `dashboard/frontend/src/pages/` — Todos os componentes de páginas do dashboard
- `dashboard/frontend/src/components/` — Componentes compartilhados
- `dashboard/frontend/src/context/` — Contexto de auth
- `dashboard/frontend/src/lib/` — Client de API
- `site/src/` — Páginas e componentes do site de marketing

## Arquivos-Chave

- `dashboard/frontend/src/App.tsx` — Definições de rotas, gating de auth, estrutura de layout
- `dashboard/frontend/src/components/Sidebar.tsx` — Sidebar de navegação (11KB, abrangente)
- `dashboard/frontend/src/context/AuthContext.tsx` — AuthProvider, hook useAuth, verificação de permissões
- `dashboard/frontend/src/lib/api.ts` — Client HTTP (get, getRaw, post, put, delete)
- `dashboard/frontend/src/index.css` — Imports do Tailwind e estilos globais
- `dashboard/frontend/src/main.tsx` — Ponto de entrada do app com BrowserRouter
- `dashboard/frontend/src/pages/Overview.tsx` — Visão geral do dashboard (15KB)
- `dashboard/frontend/src/pages/Triggers.tsx` — Gerenciamento de triggers (26KB, maior página)
- `dashboard/frontend/src/pages/Tasks.tsx` — Gerenciamento de tarefas (21KB)
- `dashboard/frontend/src/pages/Routines.tsx` — Visualizador de rotinas (20KB)
- `dashboard/frontend/src/pages/MemPalace.tsx` — UI do memory palace (21KB)

## Contexto de Arquitetura

- **Stack**: React 18 + TypeScript + Vite + Tailwind CSS + componentes shadcn/ui
- **Roteamento**: React Router v6 com `<Routes>` em `App.tsx`. Com gating de auth: sem usuário = Login, precisa setup = Setup, autenticado = layout principal.
- **Fluxo de auth**: `AuthProvider` envolve o app -> verifica `/api/auth/me` na montagem -> fornece `user`, `permissions`, `hasPermission()` -> páginas usam para renderização condicional
- **Padrão de API**: Todas as páginas fazem fetch de dados em `useEffect` na montagem via `api.get()`. Mutações usam `api.post/put/delete()`. Erros capturados e exibidos inline.
- **Layout**: Sidebar fixa (desktop) / colapsável (mobile) + área de conteúdo principal. Página de Chat tem layout especial full-height fora das rotas normais.
- **Dev vs Prod**: Dev usa proxy Vite (5173 -> 8080). Prod serve `frontend/dist/` via rota catch-all `serve_frontend()` do Flask.

## Símbolos-Chave para Este Agente

- `useAuth()` — Hook de auth retornando `user`, `permissions`, `hasPermission()`, `login()`, `logout()` — `AuthContext.tsx`
- `api` — Objeto client HTTP com `get`, `getRaw`, `post`, `put`, `delete` — `api.ts`
- `AuthProvider` — Provider de contexto envolvendo o app — `AuthContext.tsx`
- `Sidebar` — Componente de navegação com visibilidade de links baseada em permissão — `Sidebar.tsx`
- `MetricCard` — Componente reutilizável de exibição de estatísticas — `components/MetricCard.tsx`
- `HealthBadge` — Componente indicador de status — `components/HealthBadge.tsx`
- `AppContent` — Componente de layout principal com roteamento — `App.tsx`

## Pontos de Contato com Documentação

- `dashboard/frontend/README.md` — Docs específicos do frontend (se presente)
- `docs/architecture.md` — Papel do frontend na arquitetura geral
- `site/` — Site de marketing com sua própria config Vite

## Checklist de Colaboração

- [ ] Nova página adicionada às rotas de `App.tsx` com gating de permissão
- [ ] Link na sidebar adicionado para nova página
- [ ] `useAuth().hasPermission()` usado para UI sensível a permissão
- [ ] Chamadas de API vão pelo client `api.ts`, não por `fetch` direto
- [ ] Estilização consistente com tema escuro (cores de bg, texto, accent)
- [ ] Responsivo: funciona com sidebar colapsada em mobile
- [ ] Estados de erro tratados para chamadas de API com falha
- [ ] Estados de loading exibidos durante fetch de dados

## Notas de Handoff

O dashboard tem 20+ páginas variando de 1KB a 26KB. Páginas maiores (Triggers, Tasks, MemPalace, Routines) contêm gerenciamento de estado complexo com modais, filtros e atualizações em tempo real. A página de Chat tem um layout especial que bypassa o sistema de rotas normal — renderiza fora de `<Routes>` e alterna via `display: none`. O site de marketing em `site/` é um projeto Vite separado com seu próprio build.

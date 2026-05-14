# exgraph-web Implementation Roadmap

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **Scope note:** This is a master roadmap covering 9 vertical slices over ~3 months (solo). Slice 0 is fully decomposed into TDD-granular steps below. Slices 1–5 list file maps and task outlines — each gets its own detailed plan written via `superpowers:writing-plans` at kickoff. Slices 6–9 are deferred to v1.1 (post-3-month).

**Goal:** Port `exgrpah-npm` (Ink TUI + MCP client + skills) to a self-hosted web app (`exgraph-web`) with multi-agent orchestration: NestJS backend, Next.js + shadcn frontend, Postgres + Redis + Neo4j + MCP behind docker-compose. Reuses logic from `exgrpah-npm` and infra modules from sibling `dp-pack` NestJS project.

**Architecture:** Single docker-compose with `web`, `api`, `mcp`, `neo4j`, `postgres`, `redis`. NestJS API hosts orchestrator (planner → executor → critic), BullMQ DAG executor, MCP client, Vercel-AI-SDK-streamed chat over WebSocket. Next.js 15 App Router frontend with shadcn primitives and react-flow for DAG/graph viz.

**Tech Stack:**
- Monorepo: pnpm workspaces + turborepo
- Backend: NestJS, TypeScript, Prisma (Postgres), BullMQ (Redis), socket.io, xstate v5, zod
- Frontend: Next.js 15 App Router, shadcn/ui, Vercel AI SDK (`useChat`), react-flow, react-markdown + shiki
- LLM: Anthropic SDK first; OpenAI/Ollama/Azure adapters added in slice 4
- MCP: stdio-spawned proxy from `exgrpah-npm/mcp-proxy.js`, ported to TypeScript
- Auth: Auth.js (NextAuth) + Nest JWT guard (reused from `dp-pack`)
- Testing: vitest (unit), supertest (Nest e2e), Playwright (web e2e)

**Source projects to reuse:**
- `../exgrpah-npm/` — JS reference for: MCP client (`src/client.js`), MCP proxy (`mcp-proxy.js`), session manifest (`src/session.js`), extractors (`src/extractors/*.js`), save logic (`src/save.js`), skills (`skills/*/SKILL.md`), templates (`templates/*.md`)
- `../../expert_graph_beta/` — MCP server + docker-compose neo4j+mcp stack to copy verbatim into `infra/`
- `../../dp-pack/backend/` — copy `src/common/{logger.ts,zod.pipe.ts,exception-filter.ts}`, `src/audit/`, `src/auth/` JWT guard pattern

**Scope and pacing:**
- All 10 slices (0-9) have detailed plans. Slices 7-9 originally deferred to v1.1; now planned in full per user request — execute after v1.0 (slice 0-6) ships, OR run them earlier in parallel if team capacity allows.
- Slice 6 (memory/skills/macros): only `skills/skill.loader` and reactive memory subscription; YAML macros still deferred to v1.1 backlog.
- LLM adapters: Anthropic only in slices 1-3, add OpenAI in slice 4, Ollama/Azure to v1.1 backlog.
- Single project per install (no project switcher); `project_id` column still present, hardcoded.
- No Auth.js login UI in slice 1 — single hardcoded dev user; real JWT login lands slice 4.

---

## Repo layout (final, end of slice 5)

```
exgraph-web/
├── package.json                       # pnpm workspace root
├── pnpm-workspace.yaml
├── turbo.json
├── docker-compose.yml                 # web, api, mcp, neo4j, postgres, redis
├── .env.example
├── infra/
│   ├── mcp/                           # copied from expert_graph_beta/server
│   └── neo4j/                         # init scripts
├── packages/
│   └── shared/                        # zod schemas, shared TS types, DTOs
│       ├── package.json
│       ├── src/
│       │   ├── chat.schemas.ts
│       │   ├── job.schemas.ts
│       │   ├── agent.schemas.ts
│       │   ├── plan.schemas.ts
│       │   └── index.ts
│       └── tsconfig.json
├── apps/
│   ├── api/                           # NestJS
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── prisma/
│   │   │   ├── schema.prisma
│   │   │   └── migrations/
│   │   ├── src/
│   │   │   ├── main.ts
│   │   │   ├── app.module.ts
│   │   │   ├── common/                # logger, exception filter, zod pipe (from dp-pack)
│   │   │   ├── auth/                  # JWT guard (from dp-pack)
│   │   │   ├── projects/
│   │   │   ├── chat/
│   │   │   ├── orchestrator/
│   │   │   ├── agents/
│   │   │   ├── jobs/
│   │   │   ├── dag/
│   │   │   ├── bus/
│   │   │   ├── memory/                # state.store, snapshot, graph.client
│   │   │   ├── llm/
│   │   │   ├── tools/
│   │   │   ├── skills/
│   │   │   ├── plans/
│   │   │   ├── watcher/
│   │   │   └── workflows/
│   │   └── test/
│   └── web/                           # Next.js 15
│       ├── package.json
│       ├── next.config.mjs
│       ├── tsconfig.json
│       ├── tailwind.config.ts
│       ├── components.json            # shadcn
│       ├── src/
│       │   ├── app/
│       │   │   ├── (auth)/login/
│       │   │   ├── dashboard/
│       │   │   ├── chat/[sessionId]/
│       │   │   ├── agents/
│       │   │   ├── jobs/
│       │   │   ├── plans/[id]/
│       │   │   ├── graph/
│       │   │   ├── settings/
│       │   │   └── api/health/route.ts
│       │   ├── components/
│       │   │   ├── ui/                # shadcn
│       │   │   ├── chat/
│       │   │   ├── jobs/
│       │   │   └── plans/
│       │   ├── lib/
│       │   │   ├── ws-client.ts
│       │   │   └── api-client.ts
│       │   └── hooks/
│       │       └── useWsChat.ts
│       └── tests/                     # Playwright
└── docs/
    └── superpowers/
        ├── specs/
        └── plans/
            ├── 2026-05-14-exgraph-web-roadmap.md            # this file
            ├── 2026-05-14-exgraph-web-slice0.md             # detailed below
            ├── 2026-05-21-exgraph-web-slice1.md
            ├── 2026-05-28-exgraph-web-slice2.md
            ├── 2026-06-11-exgraph-web-slice3.md
            ├── 2026-06-25-exgraph-web-slice4.md
            ├── 2026-07-02-exgraph-web-slice5.md
            ├── 2026-07-16-exgraph-web-slice6-lite.md
            ├── 2026-07-23-exgraph-web-slice7.md
            ├── 2026-07-30-exgraph-web-slice8.md
            └── 2026-08-06-exgraph-web-slice9.md
```

---

## Slice-by-slice plan

Each slice is **demoable end-to-end** and merges to `main` only when its demo passes. Per-slice detailed plans are written via `superpowers:writing-plans` at the start of that slice — the outlines below are the contract for that planning call.

### Slice 0 — Skeleton (1 wk) — FULLY DETAILED BELOW

See `2026-05-14-exgraph-web-slice0.md`. Demo: `docker compose up` → browser shows `API ok / DB ok / MCP ok`.

### Slice 1 — Chat MVP (1–2 wk)

**Goal:** Browser parity with current `exgrpah-npm` TUI. Single agent, MCP tool calls, streaming, persistence.

**Files to create (backend):**
- `apps/api/src/auth/jwt.guard.ts` — copy pattern from `dp-pack/backend/src/customers/customer-session.guard.ts`; single hardcoded user for slice 1
- `apps/api/src/chat/chat.module.ts`, `chat.gateway.ts`, `chat.controller.ts`, `chat.service.ts`
- `apps/api/src/memory/state.store.ts` — Prisma wrapper for `session`, `message`, `mention`
- `apps/api/src/memory/graph.client.ts` — port `exgrpah-npm/src/client.js` to TS, inject as Nest provider
- `apps/api/src/llm/llm.adapter.ts`, `apps/api/src/llm/providers/anthropic.ts` — single provider
- `apps/api/src/llm/ledger.service.ts` — token/cost recording
- `apps/api/src/tools/tool.registry.ts` — wraps MCP `tools/list` with cache
- `apps/api/src/tools/tool.filter.ts` — allowlist per agent (default: all)
- `apps/api/src/skills/skill.loader.ts` — port `exgrpah-npm/src/utils/skill-loader.js`
- `apps/api/src/skills/skill.registry.ts`

**Files to create (frontend):**
- `apps/web/src/lib/ws-client.ts` — socket.io client w/ reconnect
- `apps/web/src/hooks/useWsChat.ts` — adapts Vercel AI SDK `useChat` transport to WS
- `apps/web/src/app/chat/[sessionId]/page.tsx`
- `apps/web/src/components/chat/{MessageList,ToolCallCard,AgentBadge,ChatInput,SessionSidebar}.tsx`
- `apps/web/src/app/(auth)/login/page.tsx` — minimal form (no Auth.js yet, hits `/auth/dev-login`)

**Prisma migration:** `session`, `message`, `mention`, `usage_ledger` tables.

**Key task outlines (each becomes 4–6 TDD steps when slice-1 plan is written):**
1. Prisma schema + first migration (vitest contract test against migrated DB)
2. `state.store.ts` CRUD with integration test against pg in CI
3. `graph.client.ts` port + supertest mock proxy
4. `tool.registry.ts` cached list + filter
5. `anthropic.ts` adapter w/ streamed `messages.stream` + token accounting
6. `chat.service.ts` turn loop: load history → adapter stream → tool call → save → emit WS frames
7. `chat.gateway.ts` socket.io namespace `/chat`, room per session
8. `ws-client.ts` + `useWsChat.ts` adapter (Vercel AI SDK accepts custom transport via `fetch`-replacement)
9. UI components, shadcn install, markdown renderer
10. Playwright e2e: open session → send "list components" → assert tool-call card + response

**Demo:** open browser, login (dev), send message, watch tool calls stream, see message persisted across reload.

### Slice 2 — Job queue + DAG (1–2 wk)

**Goal:** Pre-canned DAG submitted via API runs through BullMQ with parallel ready nodes; UI shows nodes lighting up.

**Files (backend):**
- `apps/api/src/jobs/{job.entity.ts,job.module.ts,job.queue.ts,job.worker.ts,job.controller.ts}`
- `apps/api/src/dag/dag.executor.ts` — topo sort, ready-set scheduling, snapshot per node
- `apps/api/src/memory/snapshot.service.ts`
- `apps/api/src/bus/event.bus.ts` — redis pub/sub wrapper, topics: `job.*`, `dag.*`

**Files (frontend):**
- `apps/web/src/app/jobs/page.tsx` — list, status filters
- `apps/web/src/app/jobs/[id]/page.tsx` — detail w/ react-flow DAG view
- `apps/web/src/components/jobs/{JobRow,DagView,JobActions}.tsx`

**Prisma:** `job` and `snapshot` tables.

**Tasks:**
1. Prisma migration for `job`, `snapshot`
2. `event.bus.ts` w/ Redis pub/sub + topic helpers
3. `job.queue.ts` BullMQ producer/consumer wrapper
4. `dag.executor.ts` topo sort + ready-set + bounded concurrency
5. Snapshot service: write `state_jsonb` per node completion
6. REST `POST /jobs` accepting DAG JSON
7. WS subscription on `/jobs/:id` for live status
8. react-flow DAG view bound to bus events
9. Cancel + retry endpoints
10. Playwright e2e: submit fixture DAG → assert 3 nodes light up in order

**Demo:** POST a 5-node DAG, watch the visual graph animate green as nodes finish.

### Slice 3 — Planner / Executor / Critic (2 wk)

**Goal:** Goal → planner agent emits DAG → executor dispatches to agent runners → critic evaluates each output → result lands in Neo4j.

**Files:**
- `apps/api/src/orchestrator/{orchestrator.module.ts,orchestrator.service.ts,planner.service.ts,executor.service.ts,critic.service.ts,policy.service.ts}`
- `apps/api/src/agents/{agent.entity.ts,agent.module.ts,agent.registry.ts,agent.runner.ts,agent.controller.ts}`
- Seed agents: `planner`, `coder`, `critic` w/ tool allowlists

**Prisma:** `agent`, `policy` tables; add `agent_id` FK to `message`, `job`, `trace`, `usage_ledger`.

**Tasks (outline):**
1. Prisma migration + seed for default agents/policies
2. `agent.runner.ts` one-tick LLM call w/ tool loop
3. `planner.service.ts` system prompt + JSON output schema (zod-validated)
4. `executor.service.ts` walks DAG, calls runner per node
5. `critic.service.ts` LLM-as-judge w/ accept/retry/escalate output
6. `policy.service.ts` retry, backoff, escalation rules
7. `orchestrator.service.ts` top-level `run(goal)` glue
8. Chat UI: agent-tagged turns w/ `AgentBadge`
9. Playwright e2e: send "build login component" → planner emits ≥3 tasks → coder runs → critic passes

**Demo:** type a goal in chat → DAG appears in side panel → tasks run → result component saved to graph.

### Slice 4 — Agent registry + policies + 2nd LLM (1 wk)

**Goal:** UI CRUD for agents and policies; OpenAI adapter; live ledger view.

**Files:**
- `apps/api/src/llm/providers/openai.ts`
- `apps/api/src/agents/agent.controller.ts` (full CRUD)
- `apps/api/src/auth/jwt.guard.ts` — promote to real Auth.js + bcrypt user table
- `apps/web/src/app/agents/page.tsx`, `apps/web/src/app/agents/[id]/page.tsx`
- `apps/web/src/app/settings/page.tsx` — LLM key form, MCP config, policy editor
- `apps/web/src/components/agents/{AgentCard,AgentForm,PolicyForm}.tsx`

**Prisma:** `user` table (real bcrypt); update guard.

**Tasks (outline):**
1. `openai.ts` adapter w/ streaming + tool calls
2. Provider switch in `agent.runner.ts` keyed by `agent.model`
3. Agent CRUD endpoints + zod DTO
4. Policy CRUD endpoints
5. Ledger view component
6. Auth.js credentials provider in `apps/web` + Nest JWT verify middleware
7. Playwright e2e: change planner from sonnet → opus via UI, re-run goal, assert model field in ledger

**Demo:** swap planner model in UI dropdown, re-run a goal, ledger shows new model + cost.

### Slice 5 — Plans + workflows (1–2 wk)

**Goal:** Paste PLAN.md → parsed into task DAG → executed → checkboxes written back to file.

**Files:**
- `apps/api/src/plans/{plan.module.ts,plan.parser.ts,plan.executor.ts,plan.controller.ts}`
- `apps/api/src/workflows/workflow.machine.ts` — xstate v5 FSMs for `plan` / `deliver` / `debug` modes (mirror `exgrpah-npm/skills/{plan,deliver,fix}/SKILL.md`)
- `apps/web/src/app/plans/[id]/page.tsx` — react-flow plan DAG + checkbox toggles
- `apps/web/src/components/plans/{PlanUploader,PlanDagView,ModeSwitcher}.tsx`

**Prisma:** `plan` table.

**Tasks (outline):**
1. `plan.parser.ts` markdown → task tree (port logic from `exgrpah-npm/src/extractors/plan.js`)
2. Vitest cases against `exgrpah-npm/templates/PLAN.md` and `POD_PLAN.md`
3. `plan.executor.ts` walks tasks, creates jobs, listens for completion, writes `- [x]` back
4. xstate `workflow.machine` with three modes + transitions matching skill docs
5. UI: upload PLAN.md, see DAG, click execute, watch checkboxes flip
6. Playwright e2e: upload fixture PLAN.md → execute → assert 3 checkboxes toggle

**Demo:** drop `PLAN.md` into UI, hit execute, see plan run and the original file get checkboxes ticked.

### Slice 6 (lite) — Skill loader + reactive memory (1 wk)

**Goal:** Skills from `exgrpah-npm/skills/*/SKILL.md` callable as tools; file watcher emits bus events that trigger reactive jobs.

**Files:**
- `apps/api/src/skills/skill.registry.ts` (full)
- `apps/api/src/watcher/watcher.service.ts` — chokidar on project root → bus events
- Wire watcher → orchestrator on `file.changed` events

**Cut from PLAN.md slice 6:** YAML macros, full skill UI page → v1.1.

**Demo:** edit a file in the project → bus emits `file.changed` → orchestrator triggers `sync` skill → component re-saved to graph.

### Slice 7 — Trace + replay + observability (1 wk)

Trace logger interceptor on agent runner / graph client / job queue. Replay viewer w/ scrubber rebuilds chat + DAG state at any past timestamp. Pino + OpenTelemetry + Prometheus `/metrics`. Dashboard charts (latency, failure %, cost by model).

See `2026-07-23-exgraph-web-slice7.md`. **Demo:** scrub through past session, see decisions replay step-by-step.

### Slice 8 — Multi-agent concurrency + A2A bus (1-2 wk)

`AgentPool` (bounded p-queue). `A2AService` w/ topics `agent.<id>.msg`. Agents get virtual `send_to_agent` tool + inbox drain between rounds. `ConversationService` keeps agents alive on inbound messages. Chat UI: per-agent thread tabs + merged Main.

See `2026-07-30-exgraph-web-slice8.md`. **Demo:** 3 agents (planner/coder/reviewer) collaborate, reviewer sends change request to coder, coder iterates.

### Slice 9 — Hardening (1-2 wk)

RBAC via `@Roles()` + `RolesGuard`. `@nestjs/throttler` w/ Redis storage. helmet + compression + body limits. Cron `backup` compose service (pg_dump + neo4j-admin), documented `restore.md` + `verify-restore.ts`. Admin users UI. Full Playwright suite covering all slice demos, run nightly in CI. Container hardening (non-root, healthchecks, digest-pinned images). Error budget service w/ webhook.

See `2026-08-06-exgraph-web-slice9.md`. **Demo:** invite users w/ roles, viewer is read-only, rate limit kicks in, backup → restore round-trip verified.

---

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Vercel AI SDK ↔ NestJS WS impedance | Custom transport in `useWsChat`; integration test in slice 1 |
| Neo4j + Postgres dual-write drift | Postgres = orchestrator state only; Neo4j = domain graph; never duplicate |
| BullMQ has no real DAG support | Own `dag.executor.ts` resolves deps; BullMQ runs leaf jobs only |
| MCP schema drift | `graph.client.ts` caches schema at startup; contract test against pinned `expert_graph_beta` commit in CI |
| Token cost runaway in slice 3 | Policy budgets mandatory before slice 3 lands |
| Solo 3mo timeline slip | Slices 6–9 are explicit cuts; slice 0–5 = 8–10 wk + 2–4 wk buffer |

---

## How to use this roadmap

1. **Start now:** open `2026-05-14-exgraph-web-slice0.md`, execute task-by-task with `superpowers:executing-plans` or `superpowers:subagent-driven-development`.
2. **At slice 1 kickoff:** invoke `superpowers:writing-plans` with the slice 1 outline above as the spec; produces TDD-granular plan.
3. **Repeat per slice.** Update this roadmap as scope shifts.
4. **At end of each slice:** invoke `superpowers:finishing-a-development-branch` to merge.

# exgraph v2 — Multi-Agent Orchestrator Webapp

> Self-hosted web app | NestJS backend | Next.js + shadcn + Vercel AI SDK frontend | Full multi-agent v1 scope

## 1. Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  Browser  — Next.js 15 + shadcn/ui + Vercel AI SDK           │
│  /chat  /agents  /jobs  /traces  /graph  /plans  /settings   │
└──────────────────────────────────────────────────────────────┘
                    │ HTTP + SSE/WebSocket
                    ▼
┌──────────────────────────────────────────────────────────────┐
│  NestJS backend (TypeScript)                                 │
│  Edge:        ChatGateway (WS), REST controllers, Auth       │
│  Core:        Orchestrator (planner→executor→critic)         │
│               AgentRegistry  JobQueue  DAGExecutor  Bus      │
│  Memory:      StateStore (Postgres)  GraphClient (MCP)       │
│  Adapters:    LLMAdapter (OpenAI/Anthropic/Ollama/Azure)     │
│               MCPClient (stdio→TCP→Neo4j)                    │
│               FileWatcher  TraceLogger                       │
└──────────────────────────────────────────────────────────────┘
       │              │              │              │
       ▼              ▼              ▼              ▼
   Postgres       MCP server      Neo4j         LLM providers
   (state)        (Docker)        (graph)       (cloud/local)
```

Single `docker-compose.yml`: `web`, `api`, `mcp`, `neo4j`, `postgres`, `redis`.

## 2. Backend module map (NestJS)

```
src/
├── auth/                       # JWT + session, single-tenant team
├── projects/                   # project_id, members, settings
├── chat/
│   ├── chat.gateway.ts         # WS: send/recv messages, stream tokens
│   ├── chat.controller.ts      # REST: threads, history
│   └── chat.service.ts         # turn handling, calls orchestrator
├── orchestrator/
│   ├── orchestrator.service.ts # top-level: receive goal → plan → exec
│   ├── planner.service.ts      # planner agent: goal → task DAG
│   ├── executor.service.ts     # runs DAG nodes via agents
│   ├── critic.service.ts       # evaluates results, retry/escalate
│   └── policy.service.ts       # budgets, retries, escalation rules
├── agents/
│   ├── agent.entity.ts         # role, model, system, tool subset
│   ├── agent.registry.ts       # CRUD + lookup
│   ├── agent.runner.ts         # one LLM turn for one agent
│   └── agent.controller.ts     # REST/WS
├── jobs/
│   ├── job.entity.ts
│   ├── job.queue.ts            # BullMQ on redis, dep resolution
│   ├── job.worker.ts
│   └── job.controller.ts
├── dag/
│   └── dag.executor.ts         # topo sort, parallel ready nodes, snapshots
├── bus/
│   └── event.bus.ts            # redis pub/sub: agent.*, job.*, file.*
├── memory/
│   ├── state.store.ts          # Prisma → Postgres
│   ├── snapshot.service.ts     # step-level checkpoints
│   └── graph.client.ts         # MCP wrapper, schema cache, retry
├── llm/
│   ├── llm.adapter.ts
│   ├── providers/{openai,anthropic,ollama,azure}.ts
│   └── ledger.service.ts       # token/cost
├── tools/
│   ├── tool.registry.ts        # MCP tools + macros + skills as tools
│   ├── tool.filter.ts          # allowlist per agent
│   └── macro.loader.ts         # YAML macros
├── skills/
│   ├── skill.loader.ts         # .js/.json executable + .md docs
│   └── skill.registry.ts
├── plans/
│   ├── plan.parser.ts          # PLAN.md → task list
│   └── plan.executor.ts        # walks steps, writes back checkboxes
├── watcher/
│   └── watcher.service.ts      # chokidar → bus events
├── trace/
│   ├── trace.logger.ts         # append jsonl per session
│   └── trace.controller.ts     # query/replay
└── workflows/
    └── workflow.machine.ts     # xstate FSMs: plan/deliver/debug modes
```

## 3. Data model (Postgres via Prisma)

```
project(id, name, mcp_config, created_at)
user(id, email, role)
session(id, project_id, status, current_mode, resume_mode, topic, opened_at, closed_at)
agent(id, project_id, role, model, system_prompt, tools_allow[], policy_id)
message(id, session_id, agent_id, role, content_jsonb, tokens_in, tokens_out, created_at)
job(id, session_id, type, payload_jsonb, status, deps_uuid[], agent_id,
    retries, dedup_key, created_at, started_at, finished_at)
snapshot(id, job_id, state_jsonb, created_at)
trace(id, session_id, kind, actor, input_jsonb, output_jsonb, elapsed_ms, ts)
mention(id, session_id, kind, name)
usage_ledger(id, session_id, agent_id, job_id, tokens_in, tokens_out, cost_usd, ts)
policy(id, name, retries, backoff, escalate_model, budget_tokens, budget_cost)
skill(id, project_id, name, kind, manifest_jsonb)
macro(id, project_id, name, definition_yaml)
plan(id, project_id, name, source_md, parsed_tasks_jsonb)
```

Graph data (components, decisions, patterns, project metadata) stays in Neo4j via MCP. Postgres = orchestrator state only.

## 4. Frontend (Next.js + shadcn + Vercel AI SDK)

```
app/
├── (auth)/login
├── dashboard/                      # KPIs: active sessions, jobs, cost
├── chat/[sessionId]/
│   ├── page.tsx
│   ├── components/
│   │   ├── MessageList.tsx
│   │   ├── ToolCallCard.tsx
│   │   ├── AgentBadge.tsx
│   │   ├── AttachDialog.tsx
│   │   ├── SlashMenu.tsx
│   │   └── ModeSwitcher.tsx
│   └── hooks/useChat.ts            # Vercel AI SDK + WS adapter
├── agents/
│   ├── page.tsx                    # registry CRUD
│   └── [id]/page.tsx               # config, policy, transcript
├── jobs/
│   ├── page.tsx                    # queue: running/pending/failed
│   └── [id]/page.tsx               # detail, DAG view, retry/cancel
├── traces/[sessionId]/             # replay decisions, model+tool log
├── graph/                          # graph browser
├── plans/[id]/                     # task DAG visual, exec controls
├── skills/                         # skill manager
├── settings/                       # LLM keys, MCP config, policies
└── api/
    └── chat/route.ts               # proxy to NestJS WS via SSE if needed
```

shadcn primitives: Tabs, Card, Sheet, Command (slash menu), Tooltip, Sonner, Table, Resizable.
Viz: react-flow (DAG/graph). Markdown: react-markdown + shiki.

Chat layout:
```
┌────────────────┬─────────────────────────────────┬──────────────┐
│ Sessions       │  Chat stream (messages+tools)   │ Right panel  │
│ + New          │  ──────────────────────────────  │ tabs:        │
│ - feat/login   │  user > help me ship login      │  • Agents    │
│ - bug/email    │  planner > [DAG produced]       │  • Jobs      │
│                │  coder > save_component(...)    │  • Context   │
│ Agents         │  critic > looks good            │  • Trace     │
│ ● planner      │  ──────────────────────────────  │  • Files     │
│ ● coder        │  [input + slash menu]           │              │
└────────────────┴─────────────────────────────────┴──────────────┘
```

## 5. Multi-agent flow (full v1)

```
user goal
  ↓
Orchestrator.run(goal)
  ↓
Planner agent      ─► DAG JSON written to job table
  ↓
DAGExecutor        ─► for each ready node:
  ↓                     pick agent by role
                        AgentRunner.tick(agent, jobPayload)
                          ↳ LLM call (streamed to WS)
                          ↳ tool calls via MCP (allowlisted)
                          ↳ Critic.evaluate(result)
                             ↳ accept | retry | escalate (swap model)
                        write snapshot
                        emit bus event: job.completed
  ↓
Terminal node done → Critic final review → respond to user
```

Concurrency: ready nodes parallel, bounded pool. Events stream to UI as agent-tagged turns. User can interject (injects new job into queue).

## 6. Gap closure mapping

| Gap | Module |
|---|---|
| Multi-agent | `agents/`, `agent.runner` |
| Planner/executor | `orchestrator/planner` + `executor` |
| Work queue | `jobs/` (BullMQ + redis) |
| Agent identity | `agent_id` on every msg/job/trace |
| DAG | `dag.executor` |
| Workflow FSM | `workflows/workflow.machine` (xstate) |
| Reactive memory | `bus` + MCP notifications |
| Feedback loop | `critic.service` |
| Executable skills | `skills/skill.loader` |
| A2A messaging | `bus` (redis pub/sub) |
| Plan execution | `plans/plan.executor` |
| Retry/escalation | `policy.service` + middleware |
| Budget | `ledger.service` + policy caps |
| Checkpoint | `snapshot.service` per DAG node |
| Macros | `tools/macro.loader` |
| Headless | API-first; CLI = thin client |
| Event bus | `bus/event.bus` |
| Trace replay | `trace/` |
| Schema contract | `graph.client` caches MCP schema, validates |
| Single state store | Postgres + Prisma |
| Workflow resume | job table + snapshots + dedup_key |
| Resume policy | `session.resume_mode` column |

## 7. Phases (vertical slices, each demoable)

### Slice 0 — Skeleton (1 wk)
- Monorepo: `apps/web`, `apps/api`, `packages/shared`
- docker-compose: postgres, redis, neo4j, mcp, api, web
- Prisma schema bootstrap, NestJS scaffold, Next.js scaffold
- Health check end-to-end
- **Demo**: open browser, see "API ok / DB ok / MCP ok"

### Slice 1 — Chat MVP (1–2 wk)
- Auth (single-team JWT)
- Single-agent chat over WS
- MCP tool calls, streaming, persistence to Postgres
- Session list, message render, markdown, tool-call cards
- **Demo**: parity with current TUI, in browser

### Slice 2 — Job queue + DAG (1–2 wk)
- BullMQ + redis
- DAGExecutor w/ parallel ready nodes
- Snapshot on each node
- Jobs UI: list, detail, cancel, retry
- **Demo**: submit pre-canned DAG, watch nodes light up

### Slice 3 — Planner / Executor / Critic (2 wk)
- Planner agent role: goal → task JSON
- Executor dispatches to agents
- Critic evaluates each output
- Chat shows agent-tagged turns
- **Demo**: "build login component" → planner emits 5 tasks → coder runs → critic approves → result in graph

### Slice 4 — Agent registry + policies (1 wk)
- Agent CRUD UI (role, model, tools allowlist, policy)
- Policy: retries, backoff, escalation, budget
- Ledger view: tokens/cost per agent/session
- **Demo**: swap planner model from sonnet→opus via UI

### Slice 5 — Plans + workflows (1–2 wk)
- PLAN.md parser, plan executor
- xstate workflows for plan/deliver/debug modes
- Plan DAG viz (react-flow)
- Checkbox writeback to file
- **Demo**: paste PLAN.md → click "execute" → tasks run

### Slice 6 — Memory + skills + macros (1–2 wk)
- Reactive memory via MCP notifications + bus
- Executable skills (.js manifest)
- YAML macros as virtual tools
- Skills UI
- **Demo**: file change → bus event → auto-save → critic check

### Slice 7 — Trace + replay + observability (1 wk)
- Trace logger middleware
- Trace viewer w/ replay
- Metrics: latencies, failure rates, cost
- **Demo**: pick old session, replay decisions

### Slice 8 — Multi-agent + A2A bus (1–2 wk)
- Concurrent agents on bounded pool
- Bus topics: `agent.<id>.msg`, `job.*`, `file.*`
- A2A messaging primitive
- Chat UI: thread per agent + merged "main"
- **Demo**: 3 agents (planner/coder/reviewer) collaborate on real task

### Slice 9 — Hardening
- Auth roles (admin/dev/viewer)
- Rate limits, abuse caps
- Backup/restore postgres + neo4j
- E2E tests w/ Playwright

**Total**: ~10–14 weeks.

## 8. Tech choices

- Monorepo: pnpm workspaces + turborepo
- ORM: Prisma (Postgres)
- Queue: BullMQ (redis)
- Bus: redis pub/sub
- Workflows: xstate v5
- WS: socket.io or native ws + Nest gateway
- Streaming chat: Vercel AI SDK (`useChat`) — adapter to WS
- Auth: NextAuth/Auth.js + Nest JWT guard
- Validation: zod (shared package)
- Testing: vitest, Playwright, supertest
- CI: GitHub Actions
- Observability: pino, OpenTelemetry (later)

## 9. Risks

- Vercel AI SDK ↔ NestJS WS impedance — custom adapter needed
- Neo4j + Postgres dual-write consistency — keep concerns split
- BullMQ DAG support thin — own dep resolver
- Concurrent agent token cost — budgets mandatory from slice 4
- MCP schema drift — pin server version + contract test in CI

## 10. Open questions

- Team size and timeline?
- Reuse from dp-pack (auth, audit, logger)?
- Local LLM (Ollama) priority for slice 1 or later?
- Multi-project per install or single?

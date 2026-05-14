# exgraph-web Slice 3 — Planner / Executor / Critic Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** User types a goal in chat → planner agent emits task DAG → DAG executor dispatches each node to an agent runner → critic evaluates each result → final answer streams back as chat. Concrete demo: "build a login component" produces ≥3 nodes (`design_component`, `save_component`, `link_decision`), runs to completion, component appears in Neo4j.

**Architecture:** New `agent` job type extends slice-2 worker. `AgentRunner` performs one LLM turn for one agent with a tool allowlist. `PlannerService`, `ExecutorService`, `CriticService` glue together via `OrchestratorService.run(goal)` which: (1) creates a planner job → planner returns JSON DAG → (2) `DagExecutor.submit` with agent nodes → (3) on each `node.completed`, critic evaluates; if `retry` flagged, executor re-enqueues with bumped retry count; if `escalate`, swaps `agent.model` to escalation model from policy. Bus events `agent.*` stream to chat for live agent-tagged turns.

**Tech additions:** none new. xstate v5 deferred to slice 5.

---

## File map

**Create — backend:**
- `apps/api/src/agents/agents.module.ts`
- `apps/api/src/agents/agent.entity.ts` (Prisma types re-export)
- `apps/api/src/agents/agent.registry.ts`
- `apps/api/src/agents/agent.runner.ts`
- `apps/api/src/agents/agent.runner.spec.ts`
- `apps/api/src/agents/agent.seed.ts`
- `apps/api/src/orchestrator/orchestrator.module.ts`
- `apps/api/src/orchestrator/orchestrator.service.ts`
- `apps/api/src/orchestrator/planner.service.ts`
- `apps/api/src/orchestrator/planner.service.spec.ts`
- `apps/api/src/orchestrator/executor.service.ts`
- `apps/api/src/orchestrator/critic.service.ts`
- `apps/api/src/orchestrator/policy.service.ts`
- `apps/api/src/jobs/job.worker.ts` — extend w/ `agent` type
- `apps/api/test/orchestrator.e2e.spec.ts`

**Create — shared:**
- `packages/shared/src/agent.schemas.ts`
- `packages/shared/src/plan.schemas.ts`

**Modify — frontend:**
- `apps/web/src/components/chat/Message.tsx` — render agent badge per message
- `apps/web/src/components/chat/AgentBadge.tsx` — show role + model
- `apps/web/src/app/chat/[sessionId]/page.tsx` — right panel: live DAG view of current orchestrator run

---

## Prisma migration `slice3-agents`

```prisma
model Agent {
  id           String   @id @default(uuid())
  projectId    String
  role         String                                       // planner | coder | critic | reviewer | custom
  name         String
  model        String                                       // e.g. claude-sonnet-4-6
  systemPrompt String
  toolsAllow   String[]                                     // empty = all
  policyId     String?
  createdAt    DateTime @default(now())
  policy       Policy?  @relation(fields: [policyId], references: [id])
  @@unique([projectId, name])
}

model Policy {
  id              String  @id @default(uuid())
  name            String
  retries         Int     @default(2)
  backoffMs       Int     @default(2000)
  escalateModel   String?
  budgetTokens    Int?
  budgetCostUsd   Decimal? @db.Decimal(10,4)
  agents          Agent[]
}

// add to Message + Job + UsageLedger:
//   agentId  String?   already present on Message + UsageLedger in slice 1
// add to Job:
//   agentId  String?   already present
```

Run: `pnpm --filter @exgraph/api exec prisma migrate dev --name slice3-agents`.

Seed defaults via `agent.seed.ts`, called from `main.ts` on boot if `Agent.count() === 0`:

```ts
export async function seedDefaultAgents(prisma: PrismaService) {
  const projectId = await ensureDefaultProject(prisma);
  const cautious = await prisma.policy.upsert({ where: { name_unique: { name: 'default' } } as any, create: { name: 'default', retries: 2, backoffMs: 2000, escalateModel: 'claude-opus-4-7' }, update: {} });
  const defs = [
    { role: 'planner', name: 'planner',  model: 'claude-sonnet-4-6', systemPrompt: PLANNER_PROMPT, toolsAllow: [] /* read-only */ },
    { role: 'coder',   name: 'coder',    model: 'claude-sonnet-4-6', systemPrompt: CODER_PROMPT,   toolsAllow: ['save_component','save_decision','get_component','list_components','save_pattern'] },
    { role: 'critic',  name: 'critic',   model: 'claude-sonnet-4-6', systemPrompt: CRITIC_PROMPT,  toolsAllow: [] },
  ];
  for (const d of defs) await prisma.agent.upsert({ where: { projectId_name: { projectId, name: d.name } }, create: { ...d, projectId, policyId: cautious.id }, update: {} });
}
```

Prompts live in `apps/api/src/agents/prompts/{planner,coder,critic}.md` (shipped as bundled assets, loaded via `fs.readFile` at boot).

---

## Tasks

### Task 1: Shared agent + plan schemas

`packages/shared/src/agent.schemas.ts`:

```ts
import { z } from 'zod';
export const AgentRole = z.enum(['planner','coder','critic','reviewer','custom']);
export const AgentDto = z.object({
  id: z.string(), role: AgentRole, name: z.string(), model: z.string(),
  systemPrompt: z.string(), toolsAllow: z.array(z.string()),
  policyId: z.string().nullable(),
});
export const PolicyDto = z.object({
  id: z.string(), name: z.string(),
  retries: z.number(), backoffMs: z.number(),
  escalateModel: z.string().nullable(),
  budgetTokens: z.number().nullable(), budgetCostUsd: z.string().nullable(),
});
```

`packages/shared/src/plan.schemas.ts`:

```ts
import { z } from 'zod';
export const PlannerTask = z.object({
  id: z.string(),
  agent: z.string(),                                            // agent name
  description: z.string(),
  toolHints: z.array(z.string()).default([]),
  input: z.record(z.unknown()).default({}),
  deps: z.array(z.string()).default([]),
});
export const PlannerOutput = z.object({
  goal: z.string(),
  tasks: z.array(PlannerTask).min(1).max(50),
});
export type PlannerOutput = z.infer<typeof PlannerOutput>;

export const CriticVerdict = z.enum(['accept','retry','escalate','reject']);
export const CriticOutput = z.object({
  verdict: CriticVerdict,
  reason: z.string(),
  retryWith: z.record(z.unknown()).optional(),
});
```

Commit.

---

### Task 2: Agent registry + runner

`apps/api/src/agents/agent.registry.ts`:

```ts
@Injectable()
export class AgentRegistry {
  constructor(private prisma: PrismaService) {}
  byName(projectId: string, name: string) {
    return this.prisma.agent.findUniqueOrThrow({ where: { projectId_name: { projectId, name } }, include: { policy: true } });
  }
  byRole(projectId: string, role: string) {
    return this.prisma.agent.findFirstOrThrow({ where: { projectId, role }, include: { policy: true } });
  }
}
```

`apps/api/src/agents/agent.runner.ts`:

```ts
@Injectable()
export class AgentRunner {
  constructor(private llm: LlmAdapter, private tools: ToolRegistry, private graph: GraphClient, private ledger: LedgerService, private bus: EventBus) {}

  /** One agent turn — may include several tool-call rounds. Returns final assistant content + structured output if asked. */
  async run(args: {
    agent: AgentWithPolicy;
    sessionId: string;
    projectId: string;
    userPrompt: string;
    structured?: z.ZodTypeAny;
    maxToolRounds?: number;
  }): Promise<{ text: string; structured?: unknown; tokensIn: number; tokensOut: number }> {
    const tools = this.tools.list(args.agent.toolsAllow);
    const history: Array<{role:'user'|'assistant'|'tool'; content: unknown}> = [{ role: 'user', content: args.userPrompt }];
    let totalIn = 0, totalOut = 0;
    let lastText = '';

    for (let round = 0; round < (args.maxToolRounds ?? 6); round++) {
      const stream = await this.llm.stream({ systemPrompt: args.agent.systemPrompt, messages: history, tools, model: args.agent.model });
      let text = '';
      const calls: Array<{toolCallId:string; name:string; args:Record<string,unknown>}> = [];
      let usage = { tokensIn: 0, tokensOut: 0 };
      for await (const evt of stream) {
        if (evt.kind === 'token') text += evt.delta;
        else if (evt.kind === 'toolCall') calls.push(evt);
        else if (evt.kind === 'done') usage = { tokensIn: evt.tokensIn, tokensOut: evt.tokensOut };
      }
      totalIn += usage.tokensIn; totalOut += usage.tokensOut;
      await this.ledger.record({ sessionId: args.sessionId, projectId: args.projectId, agentId: args.agent.id, model: args.agent.model, ...usage });
      await this.bus.publish('agent.events', { kind: 'agent.text', agentId: args.agent.id, sessionId: args.sessionId, text });
      lastText = text;
      history.push({ role: 'assistant', content: text });
      if (!calls.length) break;
      for (const c of calls) {
        try {
          const result = await this.graph.callTool(c.name, c.args);
          history.push({ role: 'tool', content: { toolCallId: c.toolCallId, name: c.name, result } });
          await this.bus.publish('agent.events', { kind: 'agent.toolCall', agentId: args.agent.id, sessionId: args.sessionId, name: c.name, args: c.args, result });
        } catch (e: any) {
          history.push({ role: 'tool', content: { toolCallId: c.toolCallId, name: c.name, error: e.message } });
        }
      }
    }
    let structured: unknown | undefined;
    if (args.structured) {
      try { structured = args.structured.parse(JSON.parse(extractJsonBlock(lastText))); } catch (e: any) { throw new Error(`agent ${args.agent.name} output failed schema: ${e.message}`); }
    }
    return { text: lastText, structured, tokensIn: totalIn, tokensOut: totalOut };
  }
}
```

`extractJsonBlock(text)` — pull first fenced ` ```json ... ``` ` or first balanced `{...}`. Helper lives in `agent.runner.ts`.

- [ ] **Spec:** stub `LlmAdapter` returning a streamed tool call then text, assert `graph.callTool` invoked and final text returned. Commit.

---

### Task 3: Planner service

`apps/api/src/orchestrator/planner.service.ts`:

```ts
@Injectable()
export class PlannerService {
  constructor(private registry: AgentRegistry, private runner: AgentRunner) {}
  async plan(args: { projectId: string; sessionId: string; goal: string }): Promise<PlannerOutput> {
    const planner = await this.registry.byRole(args.projectId, 'planner');
    const userPrompt = `Goal:\n${args.goal}\n\nReturn a JSON object matching schema:\n${JSON.stringify(PlannerOutput.shape, null, 2)}\n\nRules:\n- 1 to 50 tasks\n- Each task picks an agent by name from: planner, coder, critic\n- Tasks must form a DAG (no cycles)\n- Prefer "coder" for save_* operations, "critic" only for review steps`;
    const r = await this.runner.run({ agent: planner, sessionId: args.sessionId, projectId: args.projectId, userPrompt, structured: PlannerOutput });
    return r.structured as PlannerOutput;
  }
}
```

- [ ] **Spec:** stub runner to return fixture PlannerOutput JSON, assert parsed. Commit.

---

### Task 4: Critic service

`apps/api/src/orchestrator/critic.service.ts`:

```ts
@Injectable()
export class CriticService {
  constructor(private registry: AgentRegistry, private runner: AgentRunner) {}
  async judge(args: { projectId: string; sessionId: string; task: PlannerTask; result: unknown }): Promise<CriticOutput> {
    const critic = await this.registry.byRole(args.projectId, 'critic');
    const userPrompt = `Task description:\n${args.task.description}\n\nResult:\n${JSON.stringify(args.result).slice(0,4000)}\n\nReturn JSON: { verdict: "accept"|"retry"|"escalate"|"reject", reason: string, retryWith?: object }`;
    const r = await this.runner.run({ agent: critic, sessionId: args.sessionId, projectId: args.projectId, userPrompt, structured: CriticOutput });
    return r.structured as CriticOutput;
  }
}
```

Commit.

---

### Task 5: Policy service

`apps/api/src/orchestrator/policy.service.ts`:

```ts
@Injectable()
export class PolicyService {
  constructor(private prisma: PrismaService, private ledger: LedgerService) {}
  async canRetry(jobId: string): Promise<boolean> {
    const job = await this.prisma.job.findUniqueOrThrow({ where: { id: jobId } });
    const agent = job.agentId ? await this.prisma.agent.findUnique({ where: { id: job.agentId }, include: { policy: true } }) : null;
    const max = agent?.policy?.retries ?? 2;
    return job.retries < max;
  }
  async escalateModel(agentId: string): Promise<string | null> {
    const a = await this.prisma.agent.findUniqueOrThrow({ where: { id: agentId }, include: { policy: true } });
    return a.policy?.escalateModel ?? null;
  }
  async checkBudget(sessionId: string, policyId: string | null): Promise<{ ok: boolean; reason?: string }> {
    if (!policyId) return { ok: true };
    const p = await this.prisma.policy.findUniqueOrThrow({ where: { id: policyId } });
    const totals = await this.ledger.totals(sessionId);
    if (p.budgetTokens && totals.tokens > p.budgetTokens) return { ok: false, reason: `tokens > ${p.budgetTokens}` };
    if (p.budgetCostUsd && Number(totals.cost) > Number(p.budgetCostUsd)) return { ok: false, reason: `cost > $${p.budgetCostUsd}` };
    return { ok: true };
  }
}
```

`LedgerService.totals(sessionId)` adds `sum(tokensIn+tokensOut)` and `sum(costUsd)`.

Commit.

---

### Task 6: Executor — agent job type

Extend `apps/api/src/jobs/job.worker.ts` `execute()`:

```ts
case 'agent': {
  const { agentName, description, input } = job.payload as { agentName: string; description: string; input: Record<string, unknown> };
  const agent = await this.agentRegistry.byName(job.projectId, agentName);
  const userPrompt = `${description}\n\nInput:\n${JSON.stringify(input, null, 2)}`;
  const r = await this.runner.run({ agent, sessionId: job.sessionId!, projectId: job.projectId, userPrompt });
  return { text: r.text, tokens: { in: r.tokensIn, out: r.tokensOut } };
}
```

Add `projectId` column to `Job` (Prisma migration `slice3-job-project`):

```prisma
model Job {
  // ...
  projectId String
}
```

Commit.

---

### Task 7: Orchestrator service

`apps/api/src/orchestrator/orchestrator.service.ts`:

```ts
@Injectable()
export class OrchestratorService implements OnModuleInit {
  constructor(
    private planner: PlannerService,
    private critic: CriticService,
    private policy: PolicyService,
    private dag: DagExecutor,
    private prisma: PrismaService,
    private bus: EventBus,
  ) {}

  async onModuleInit() {
    await this.bus.subscribePattern('dag.events');
    this.bus.on('dag.events', (evt: DagEvent) => { if (evt.kind === 'node.completed') void this.onCompleted(evt); });
  }

  async run(args: { projectId: string; sessionId: string; goal: string }): Promise<{ dagId: string }> {
    const plan = await this.planner.plan(args);
    const dagId = await this.dag.submit({
      sessionId: args.sessionId,
      concurrency: 4,
      nodes: plan.tasks.map((t) => ({ id: t.id, type: 'agent', deps: t.deps, payload: { agentName: t.agent, description: t.description, input: t.input } })),
    });
    return { dagId };
  }

  private async onCompleted(evt: Extract<DagEvent, { kind: 'node.completed' }>) {
    const job = await this.prisma.job.findUniqueOrThrow({ where: { id: evt.jobId } });
    if (job.type !== 'agent') return;
    const verdict = await this.critic.judge({ projectId: job.projectId, sessionId: job.sessionId!, task: { id: job.id, agent: 'unknown', description: '', toolHints: [], input: {}, deps: [] }, result: job.result });
    if (verdict.verdict === 'accept') return;
    if (verdict.verdict === 'reject') {
      await this.prisma.job.update({ where: { id: job.id }, data: { status: 'failed', error: `critic reject: ${verdict.reason}` } });
      return;
    }
    if (!(await this.policy.canRetry(job.id))) {
      await this.prisma.job.update({ where: { id: job.id }, data: { status: 'failed', error: `retries exhausted: ${verdict.reason}` } });
      return;
    }
    let newModel: string | undefined;
    if (verdict.verdict === 'escalate' && job.agentId) {
      const m = await this.policy.escalateModel(job.agentId); if (m) newModel = m;
    }
    await this.prisma.job.update({ where: { id: job.id }, data: { status: 'pending', retries: { increment: 1 }, payload: { ...(job.payload as object), ...verdict.retryWith, ...(newModel ? { __overrideModel: newModel } : {}) } as never } });
    await this.dag.tick(job.dagId, 4);
  }
}
```

Commit.

---

### Task 8: Chat command — invoke orchestrator

Wire in `ChatService`: when user message starts with `/run ` (slice-3 convention), call `OrchestratorService.run({ goal: textWithoutPrefix })` and stream `dag.events` + `agent.events` as `WsFrame`s into the chat. Otherwise fall back to slice-1 single-agent loop.

Add new `WsFrame` variants to `packages/shared/src/chat.schemas.ts`:

```ts
z.object({ kind: z.literal('orchestratorStarted'), sessionId: z.string(), dagId: z.string() }),
z.object({ kind: z.literal('agentTurn'), sessionId: z.string(), agentName: z.string(), text: z.string() }),
z.object({ kind: z.literal('nodeStatus'), sessionId: z.string(), nodeId: z.string(), status: z.string() }),
```

- [ ] **e2e:** invoke `/run save a component called WidgetA` → assert ≥1 agent job, `save_component` MCP call made (mocked GraphClient), critic accepts. Commit.

---

### Task 9: Frontend — agent-tagged turns + live DAG side panel

- [ ] `AgentBadge.tsx` — color per role: planner=indigo, coder=teal, critic=amber.
- [ ] `Message.tsx` — render badge when `agentId` set; map to agent name via cached `/agents` fetch.
- [ ] `chat/[sessionId]/page.tsx` — right panel shows live DagView (re-used from slice 2) when orchestrator running.
- [ ] Playwright: type `/run build a login component` → assert `agentBadge[planner]`, `agentBadge[coder]`, `agentBadge[critic]` appear → assert side panel shows ≥3 green nodes.

Commit.

---

## Demo (slice 3 acceptance)

1. `docker compose up -d`, login.
2. New session, type `/run build a Login component with email + password fields`.
3. Watch: planner badge → DAG appears in side panel → coder runs `save_component` → critic posts `accept` → final assistant turn summarizes.
4. Open `/graph` (re-uses MCP `list_components`) → `Login` component listed.
5. Tag `slice-3-orchestrator`.

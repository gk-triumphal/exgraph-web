# exgraph-web Slice 8 — Multi-Agent Concurrency + A2A Bus

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** Multiple agents run concurrently on a bounded worker pool. Agents talk to each other via the bus (`agent.<id>.msg` topics). Chat UI shows per-agent threads plus a merged "main" stream. Demo: 3 agents (planner, coder, reviewer) collaborate on a real task with cross-agent messages visible.

**Architecture:** `AgentPool` is a process-local bounded semaphore (default 4). `AgentRunner.run` acquires from the pool before LLM stream + tool loop. New `A2AService` exposes `send(from, to, payload)` (publishes to `agent.<to>.msg`) and `subscribe(agentId)` (returns async iterator over inbound). Agents get a virtual tool `send_to_agent({to, content})` and an inbox surfaced as system messages between rounds. Frontend chat adds per-agent tabs; "Main" tab interleaves all agent turns.

**Tech additions:** `p-queue` for bounded concurrency.

---

## File map

**Create — backend:**
- `apps/api/src/agents/agent.pool.ts`
- `apps/api/src/agents/agent.pool.spec.ts`
- `apps/api/src/agents/a2a.service.ts`
- `apps/api/src/agents/a2a.service.spec.ts`
- `apps/api/src/agents/a2a.tool.ts`
- `apps/api/src/agents/conversation.service.ts`
- `apps/api/test/multi-agent.e2e.spec.ts`

**Create — shared:**
- `packages/shared/src/a2a.schemas.ts`

**Create — frontend:**
- `apps/web/src/components/chat/AgentThreadTabs.tsx`
- `apps/web/src/components/chat/AgentThread.tsx`
- `apps/web/src/hooks/useAgentThreads.ts`
- `apps/web/tests/multi-agent.spec.ts`

**Modify:**
- `apps/api/src/agents/agent.runner.ts` — pool acquire/release + read inbox between rounds + register `send_to_agent` virtual tool
- `apps/api/src/orchestrator/orchestrator.service.ts` — drop forced serialization; let DAG executor parallelize
- `apps/api/src/dag/dag.executor.ts` — raise default concurrency to pool capacity
- `apps/api/src/chat/chat.gateway.ts` — multiplex `agent.events` frames per agent room
- `apps/api/src/chat/chat.service.ts` — record A2A messages as `Message` rows w/ a new role: `'agent2agent'`
- `apps/api/prisma/schema.prisma` — `Message.role` already free-form string; add index on `(sessionId, agentId)`

---

## Prisma migration `slice8-a2a`

```prisma
model AgentMessage {
  id          String   @id @default(uuid())
  sessionId   String
  fromAgentId String
  toAgentId   String
  payload     Json
  read        Boolean  @default(false)
  createdAt   DateTime @default(now())
  @@index([toAgentId, read, createdAt])
}
```

Run: `pnpm --filter @exgraph/api exec prisma migrate dev --name slice8-a2a`.

---

## Tasks

### Task 1: Shared schemas

`packages/shared/src/a2a.schemas.ts`:

```ts
import { z } from 'zod';
export const A2AContent = z.object({ kind: z.literal('text'), text: z.string() }).or(z.object({ kind: z.literal('json'), data: z.record(z.unknown()) }));
export const A2AMessage = z.object({
  id: z.string(),
  sessionId: z.string(),
  fromAgentId: z.string(),
  toAgentId: z.string(),
  payload: A2AContent,
  createdAt: z.string(),
});
export const SendToAgentArgs = z.object({ to: z.string(), text: z.string().optional(), data: z.record(z.unknown()).optional() });
```

Commit.

---

### Task 2: AgentPool

`apps/api/src/agents/agent.pool.ts`:

```ts
import PQueue from 'p-queue';
@Injectable()
export class AgentPool {
  private queue = new PQueue({ concurrency: Number(process.env.AGENT_POOL_CONCURRENCY ?? 4) });
  run<T>(label: string, fn: () => Promise<T>): Promise<T> { return this.queue.add(fn) as Promise<T>; }
  get inflight() { return this.queue.pending + this.queue.size; }
}
```

`AgentRunner.run` is wrapped:

```ts
return this.pool.run(`agent:${args.agent.name}`, () => this.runInner(args));
```

- [ ] **Spec:** dispatch 8 fake `runInner` tasks each taking 100ms w/ concurrency 4 — total wall time ≈ 200ms not 800ms; `inflight` peak = 4. Commit.

---

### Task 3: A2AService + tool

`apps/api/src/agents/a2a.service.ts`:

```ts
@Injectable()
export class A2AService {
  constructor(private prisma: PrismaService, private bus: EventBus) {}
  async send(args: { sessionId: string; fromAgentId: string; toAgentId: string; payload: A2AContent }): Promise<A2AMessage> {
    const row = await this.prisma.agentMessage.create({ data: { ...args, payload: args.payload as never } });
    await this.bus.publish(`agent.${args.toAgentId}.msg`, row);
    await this.bus.publish('agent.events', { kind: 'agent.a2a', sessionId: args.sessionId, from: args.fromAgentId, to: args.toAgentId, payload: args.payload });
    return row as unknown as A2AMessage;
  }
  async drainInbox(agentId: string, sessionId: string): Promise<A2AMessage[]> {
    const rows = await this.prisma.agentMessage.findMany({ where: { toAgentId: agentId, sessionId, read: false }, orderBy: { createdAt: 'asc' }, take: 32 });
    if (rows.length) await this.prisma.agentMessage.updateMany({ where: { id: { in: rows.map((r) => r.id) } }, data: { read: true } });
    return rows as unknown as A2AMessage[];
  }
}
```

`apps/api/src/agents/a2a.tool.ts`:

```ts
@Injectable()
export class A2ATool {
  constructor(private a2a: A2AService, private registry: AgentRegistry) {}
  asTools(): LlmTool[] {
    return [
      { name: 'send_to_agent', description: 'Send a message to another agent in this session.',
        inputSchema: { type: 'object', required: ['to'], properties: { to: { type: 'string', description: 'agent name' }, text: { type: 'string' }, data: { type: 'object' } } } },
    ];
  }
  async call(name: string, args: Record<string, unknown>, ctx: { sessionId: string; projectId: string; fromAgentId: string }): Promise<unknown> {
    if (name !== 'send_to_agent') throw new Error(`A2ATool: unknown ${name}`);
    const dto = SendToAgentArgs.parse(args);
    const toAgent = await this.registry.byName(ctx.projectId, dto.to);
    const payload = dto.text ? { kind: 'text', text: dto.text } : { kind: 'json', data: dto.data ?? {} };
    return await this.a2a.send({ sessionId: ctx.sessionId, fromAgentId: ctx.fromAgentId, toAgentId: toAgent.id, payload: payload as never });
  }
}
```

`ToolRegistry.list` adds `A2ATool.asTools()`. `AgentRunner` dispatcher routes `send_to_agent` to `A2ATool.call` (mirroring slice 6's skill-tool dispatch).

- [ ] **Spec:** `send` writes row + publishes both topics; `drainInbox` returns and marks read. Commit.

---

### Task 4: AgentRunner — pool + inbox drain

Update `AgentRunner.runInner`:

```ts
async runInner(args: RunArgs) {
  // ...same as before for first round
  for (let round = 0; round < (args.maxToolRounds ?? 6); round++) {
    const inbox = await this.a2a.drainInbox(args.agent.id, args.sessionId);
    if (inbox.length) {
      history.push({ role: 'user', content: `[Inbound messages from other agents]\n${inbox.map(formatA2A).join('\n---\n')}` });
    }
    // existing LLM stream + tool loop
    // tool dispatch:
    const isA2A    = c.name === 'send_to_agent';
    const isSkill  = ['load_skill','run_skill'].includes(c.name);
    const result   =
      isA2A   ? await this.a2aTool.call(c.name, c.args, { sessionId: args.sessionId, projectId: args.projectId, fromAgentId: args.agent.id })
      : isSkill ? await this.skillTool.call(c.name, c.args)
      : await this.graph.callTool(c.name, c.args);
    // ...
  }
}
```

Long-lived agents (slice 8 doesn't add them yet — they're still job-scoped) thus see inbox at next turn. For "live" multi-agent sessions, the executor re-enqueues an agent job whenever its inbox is non-empty and DAG isn't complete (added Task 5).

Commit.

---

### Task 5: Conversation service — keep agents alive

`apps/api/src/agents/conversation.service.ts`:

```ts
@Injectable()
export class ConversationService implements OnModuleInit {
  constructor(private bus: EventBus, private dag: DagExecutor, private prisma: PrismaService) {}
  async onModuleInit() {
    await this.bus.subscribePattern('agent.*.msg');
    this.bus.on('*', async ({ channel, payload }) => {
      if (!/^agent\..+\.msg$/.test(channel)) return;
      const msg = payload as { toAgentId: string; sessionId: string };
      // Find a completed job for this agent on this session; spawn a follow-up agent job to consume inbox.
      const lastJob = await this.prisma.job.findFirst({ where: { sessionId: msg.sessionId, agentId: msg.toAgentId, type: 'agent', status: 'completed' }, orderBy: { finishedAt: 'desc' } });
      if (!lastJob) return;                                          // agent never ran in this session — ignore
      // Avoid storm: only spawn one follow-up at a time per agent/session.
      const pending = await this.prisma.job.findFirst({ where: { sessionId: msg.sessionId, agentId: msg.toAgentId, status: { in: ['pending','ready','running'] } } });
      if (pending) return;
      await this.dag.submit({
        sessionId: msg.sessionId, concurrency: 1,
        nodes: [{ id: `inbox-${randomUUID()}`, type: 'agent', deps: [], payload: { agentName: 'lookup-via-id', input: { mode: 'inbox-drain' } } }],
      });
    });
  }
}
```

(Lookup-via-id: `JobWorker.execute` for `agent` jobs accepts either `agentName` or `agentId` in payload — extend payload schema accordingly.)

- [ ] **Spec:** simulate `send` to agent w/ prior completed job → asserts new pending job enqueued. Commit.

---

### Task 6: Frontend — agent thread tabs

- [ ] `hooks/useAgentThreads.ts` — listens to `chat` WS; bins frames by `agentId` (or `agentName`) into `Record<agentId, ChatMessage[]>` plus a merged `mainOrder`.
- [ ] `AgentThreadTabs.tsx` — shadcn `Tabs` ("Main", then one per agent). Live count badge per tab.
- [ ] `AgentThread.tsx` — message list scoped to one agent; A2A `agent.a2a` frames render as connecting arrows w/ `from→to` label.
- [ ] Playwright `tests/multi-agent.spec.ts`: trigger `/run cooperate on auth flow` → assert ≥2 agent tabs + at least one A2A arrow rendered.

Commit.

---

### Task 7: Demo fixture — reviewer agent + collaborative goal

Add seed for `reviewer` agent (role: `reviewer`, model `claude-sonnet-4-6`, tools allow: read-only). Tweak planner prompt: when goal mentions "review", emit a step assigned to `reviewer` and instruct reviewer to call `send_to_agent` if it wants changes.

- [ ] **e2e** `multi-agent.e2e.spec.ts`: orchestrate "build and review login component"; assert: planner job done, coder job done, reviewer job done, at least one `AgentMessage` row exists `from=reviewer to=coder`. Commit.

---

## Demo (slice 8 acceptance)

1. `/run build and review a Login component`.
2. Watch DAG: planner → (coder + reviewer in parallel as deps allow).
3. Chat UI shows 3 tabs (Main, coder, reviewer). Reviewer's thread shows a `send_to_agent` event → coder's thread shows the inbound system msg → coder follow-up turn.
4. Final result: component saved + reviewer's verdict appended as critic-style message.
5. Tag `slice-8-multi-agent-a2a`.

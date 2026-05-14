# exgraph-web Slice 2 — Job Queue + DAG Executor Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** Submit a pre-canned DAG via REST → BullMQ runs ready nodes in parallel → each node writes a snapshot → live UI shows nodes light up green as they finish. No agents yet — node payload `{ kind: 'echo' | 'sleep' | 'mcp_call', ... }` exercised by a stub worker. Real agent dispatch lands slice 3.

**Architecture:** `JobQueue` wraps BullMQ producer/consumer. `DagExecutor` owns topological scheduling — keeps a `ready set` of jobs whose deps are all `completed`, enqueues up to `concurrency` at a time, and snapshots state per completion. `EventBus` wraps redis pub/sub: topics `job.*` and `dag.*`. WS gateway `/jobs/:id` subscribes to bus events and forwards to the browser.

**Tech additions:** `bullmq`, `ioredis`, `reactflow`.

---

## File map

**Create — backend:**
- `apps/api/src/bus/bus.module.ts`
- `apps/api/src/bus/event.bus.ts`
- `apps/api/src/bus/event.bus.spec.ts`
- `apps/api/src/jobs/jobs.module.ts`
- `apps/api/src/jobs/job.controller.ts`
- `apps/api/src/jobs/job.service.ts`
- `apps/api/src/jobs/job.queue.ts`
- `apps/api/src/jobs/job.worker.ts`
- `apps/api/src/jobs/job.types.ts`
- `apps/api/src/dag/dag.module.ts`
- `apps/api/src/dag/dag.executor.ts`
- `apps/api/src/dag/dag.executor.spec.ts`
- `apps/api/src/dag/topo.ts`
- `apps/api/src/memory/snapshot.service.ts`
- `apps/api/test/dag.e2e.spec.ts`

**Create — shared:**
- `packages/shared/src/job.schemas.ts`
- `packages/shared/src/dag.schemas.ts`

**Create — frontend:**
- `apps/web/src/lib/jobs-api.ts`
- `apps/web/src/app/jobs/page.tsx`
- `apps/web/src/app/jobs/[id]/page.tsx`
- `apps/web/src/components/jobs/JobRow.tsx`
- `apps/web/src/components/jobs/JobStatusPill.tsx`
- `apps/web/src/components/jobs/DagView.tsx`
- `apps/web/src/components/jobs/JobActions.tsx`
- `apps/web/src/hooks/useJobStream.ts`
- `apps/web/tests/dag.spec.ts`

---

## Prisma migration `slice2-jobs`

```prisma
model Job {
  id          String   @id @default(uuid())
  dagId       String                                       // group key — all nodes of one DAG share this
  sessionId   String?
  type        String                                       // echo | sleep | mcp_call (slice 2 stubs)
  payload     Json
  status      String   @default("pending")                 // pending | ready | running | completed | failed | canceled
  deps        String[]                                     // job IDs this depends on
  retries     Int      @default(0)
  agentId     String?
  dedupKey    String?
  attemptsMax Int      @default(3)
  result      Json?
  error       String?
  createdAt   DateTime @default(now())
  startedAt   DateTime?
  finishedAt  DateTime?
  snapshots   Snapshot[]
  @@index([dagId, status])
  @@unique([dedupKey])
}

model Snapshot {
  id        String   @id @default(uuid())
  jobId     String
  job       Job      @relation(fields: [jobId], references: [id])
  state     Json
  createdAt DateTime @default(now())
  @@index([jobId, createdAt])
}
```

Run: `pnpm --filter @exgraph/api exec prisma migrate dev --name slice2-jobs`.

---

## Tasks

### Task 1: Shared schemas

`packages/shared/src/job.schemas.ts`:

```ts
import { z } from 'zod';
export const JobStatus = z.enum(['pending','ready','running','completed','failed','canceled']);
export const JobType = z.enum(['echo','sleep','mcp_call','agent']);
export const JobDto = z.object({
  id: z.string(), dagId: z.string(), type: JobType, status: JobStatus,
  deps: z.array(z.string()), payload: z.record(z.unknown()),
  retries: z.number(), agentId: z.string().nullable(),
  result: z.unknown().nullable(), error: z.string().nullable(),
  createdAt: z.string(), startedAt: z.string().nullable(), finishedAt: z.string().nullable(),
});
export type JobDto = z.infer<typeof JobDto>;
```

`packages/shared/src/dag.schemas.ts`:

```ts
import { z } from 'zod';
import { JobType } from './job.schemas.js';
export const DagNodeInput = z.object({ id: z.string(), type: JobType, payload: z.record(z.unknown()), deps: z.array(z.string()).default([]) });
export const DagSubmitDto = z.object({ sessionId: z.string().optional(), concurrency: z.number().min(1).max(16).default(4), nodes: z.array(DagNodeInput).min(1) });
export type DagSubmitDto = z.infer<typeof DagSubmitDto>;
export const DagEvent = z.discriminatedUnion('kind', [
  z.object({ kind: z.literal('node.ready'), jobId: z.string() }),
  z.object({ kind: z.literal('node.running'), jobId: z.string() }),
  z.object({ kind: z.literal('node.completed'), jobId: z.string(), result: z.unknown() }),
  z.object({ kind: z.literal('node.failed'), jobId: z.string(), error: z.string() }),
  z.object({ kind: z.literal('dag.completed'), dagId: z.string() }),
  z.object({ kind: z.literal('dag.failed'), dagId: z.string(), error: z.string() }),
]);
export type DagEvent = z.infer<typeof DagEvent>;
```

Commit `feat(shared): job + dag schemas`.

---

### Task 2: EventBus (redis pub/sub)

`apps/api/src/bus/event.bus.ts`:

```ts
import { Inject, Injectable, OnModuleDestroy, OnModuleInit } from '@nestjs/common';
import Redis from 'ioredis';
import { EventEmitter } from 'node:events';

@Injectable()
export class EventBus extends EventEmitter implements OnModuleInit, OnModuleDestroy {
  private pub!: Redis; private sub!: Redis;
  async onModuleInit() {
    const url = process.env.REDIS_URL ?? 'redis://localhost:6379';
    this.pub = new Redis(url); this.sub = new Redis(url);
    this.sub.on('pmessage', (_p, channel, raw) => {
      try { this.emit(channel, JSON.parse(raw)); this.emit('*', { channel, payload: JSON.parse(raw) }); } catch {}
    });
  }
  async subscribePattern(pattern: string) { await this.sub.psubscribe(pattern); }
  async publish(topic: string, payload: unknown) { await this.pub.publish(topic, JSON.stringify(payload)); }
  async onModuleDestroy() { await this.pub.quit(); await this.sub.quit(); }
}
```

- [ ] **Spec:** publish on `job.foo` and assert subscriber receives. Use a real local Redis (already in compose) or a test-container.
- [ ] **Commit.**

---

### Task 3: Pure topological scheduler

`apps/api/src/dag/topo.ts`:

```ts
export type Node = { id: string; deps: string[] };
export function detectCycle(nodes: Node[]): string[] | null {
  const map = new Map(nodes.map((n) => [n.id, n]));
  const WHITE = 0, GRAY = 1, BLACK = 2;
  const color = new Map<string, number>(nodes.map((n) => [n.id, WHITE]));
  const stack: string[] = [];
  function dfs(id: string): string[] | null {
    const c = color.get(id);
    if (c === GRAY) return [...stack, id];
    if (c === BLACK) return null;
    color.set(id, GRAY); stack.push(id);
    for (const d of map.get(id)?.deps ?? []) { const r = dfs(d); if (r) return r; }
    stack.pop(); color.set(id, BLACK);
    return null;
  }
  for (const n of nodes) { const r = dfs(n.id); if (r) return r; }
  return null;
}

export function nextReady(nodes: Node[], completed: Set<string>, inflight: Set<string>): string[] {
  return nodes
    .filter((n) => !completed.has(n.id) && !inflight.has(n.id) && n.deps.every((d) => completed.has(d)))
    .map((n) => n.id);
}
```

- [ ] **Spec:** 5-node DAG (A→B,A→C, B→D, C→D, D→E). Walk: complete A then `nextReady` = [B,C]; complete B,C then = [D]; etc. Cycle detection: A→B→A returns `['A','B','A']`.
- [ ] **Commit `feat(api): topo scheduler + cycle detection`.**

---

### Task 4: JobQueue + worker (BullMQ)

`apps/api/src/jobs/job.queue.ts`:

```ts
@Injectable()
export class JobQueue implements OnModuleInit, OnModuleDestroy {
  private queue!: Queue; private worker!: Worker;
  constructor(private prisma: PrismaService, private graph: GraphClient, private bus: EventBus) {}
  async onModuleInit() {
    const connection = { url: process.env.REDIS_URL ?? 'redis://localhost:6379' };
    this.queue = new Queue('jobs', { connection });
    this.worker = new Worker('jobs', async (bullJob) => this.run(bullJob.data.jobId), { connection, concurrency: 8 });
    this.worker.on('completed', () => {});
    this.worker.on('failed', (_j, err) => { /* logged via job row */ });
  }
  async enqueue(jobId: string) { await this.queue.add('run', { jobId }, { jobId }); }

  private async run(jobId: string) {
    await this.prisma.job.update({ where: { id: jobId }, data: { status: 'running', startedAt: new Date() } });
    await this.bus.publish('dag.events', { kind: 'node.running', jobId });
    const job = await this.prisma.job.findUniqueOrThrow({ where: { id: jobId } });
    try {
      const result = await this.execute(job);
      await this.prisma.job.update({ where: { id: jobId }, data: { status: 'completed', finishedAt: new Date(), result: result as never } });
      await this.bus.publish('dag.events', { kind: 'node.completed', jobId, result });
    } catch (e: any) {
      await this.prisma.job.update({ where: { id: jobId }, data: { status: 'failed', finishedAt: new Date(), error: e.message } });
      await this.bus.publish('dag.events', { kind: 'node.failed', jobId, error: e.message });
    }
  }

  private async execute(job: any): Promise<unknown> {
    switch (job.type) {
      case 'echo':     return job.payload;
      case 'sleep':    await new Promise((r) => setTimeout(r, Number(job.payload?.ms ?? 100))); return { slept: job.payload?.ms };
      case 'mcp_call': return await this.graph.callTool(String(job.payload.tool), (job.payload.args ?? {}) as Record<string, unknown>);
      default: throw new Error(`unknown job type: ${job.type}`);
    }
  }
  async onModuleDestroy() { await this.worker.close(); await this.queue.close(); }
}
```

- [ ] **Spec** — enqueue an `echo` job, wait for `node.completed`, assert payload echo. Commit.

---

### Task 5: DAG executor

`apps/api/src/dag/dag.executor.ts`:

```ts
@Injectable()
export class DagExecutor {
  constructor(
    private prisma: PrismaService,
    private queue: JobQueue,
    private snapshots: SnapshotService,
    private bus: EventBus,
  ) {}

  async submit(dag: DagSubmitDto): Promise<string> {
    const cycle = detectCycle(dag.nodes);
    if (cycle) throw new BadRequestException(`cycle: ${cycle.join('→')}`);
    const dagId = randomUUID();
    const idMap = new Map<string, string>();           // input node id → real job id
    await this.prisma.$transaction(async (tx) => {
      for (const n of dag.nodes) idMap.set(n.id, randomUUID());
      for (const n of dag.nodes) {
        await tx.job.create({ data: {
          id: idMap.get(n.id)!, dagId, type: n.type, payload: n.payload as never,
          deps: n.deps.map((d) => idMap.get(d) ?? d),
          status: n.deps.length ? 'pending' : 'ready',
          sessionId: dag.sessionId ?? null,
        }});
      }
    });
    void this.tick(dagId, dag.concurrency);
    return dagId;
  }

  async tick(dagId: string, concurrency: number) {
    const jobs = await this.prisma.job.findMany({ where: { dagId } });
    const completed = new Set(jobs.filter((j) => j.status === 'completed').map((j) => j.id));
    const inflight  = new Set(jobs.filter((j) => j.status === 'running' || j.status === 'ready').map((j) => j.id));
    if (jobs.every((j) => j.status === 'completed')) { await this.bus.publish('dag.events', { kind: 'dag.completed', dagId }); return; }
    if (jobs.some((j) => j.status === 'failed')) { await this.bus.publish('dag.events', { kind: 'dag.failed', dagId, error: 'node failed' }); return; }

    const ready = nextReady(jobs.map((j) => ({ id: j.id, deps: j.deps })), completed, inflight);
    const slots = Math.max(0, concurrency - inflight.size);
    for (const jobId of ready.slice(0, slots)) {
      await this.prisma.job.update({ where: { id: jobId }, data: { status: 'ready' } });
      await this.bus.publish('dag.events', { kind: 'node.ready', jobId });
      await this.queue.enqueue(jobId);
    }
  }

  async onNodeEvent(evt: DagEvent) {
    if (evt.kind === 'node.completed') {
      const job = await this.prisma.job.findUniqueOrThrow({ where: { id: evt.jobId } });
      await this.snapshots.write(job.id, { result: evt.result, completedAt: new Date().toISOString() });
      await this.tick(job.dagId, 4);                                       // re-check ready set
    }
    if (evt.kind === 'node.failed') {
      const job = await this.prisma.job.findUniqueOrThrow({ where: { id: evt.jobId } });
      await this.tick(job.dagId, 4);
    }
  }
}
```

Subscribe `DagExecutor.onNodeEvent` to `EventBus` on `dag.events.*` in module setup.

- [ ] **Unit spec:** stub queue, drive `tick` manually through `onNodeEvent` calls, assert order of `enqueue` invocations matches topo order. Use the 5-node fixture from Task 3.
- [ ] **Commit.**

---

### Task 6: Snapshot service

`apps/api/src/memory/snapshot.service.ts`:

```ts
@Injectable()
export class SnapshotService {
  constructor(private prisma: PrismaService) {}
  write(jobId: string, state: unknown) { return this.prisma.snapshot.create({ data: { jobId, state: state as never } }); }
  list(jobId: string) { return this.prisma.snapshot.findMany({ where: { jobId }, orderBy: { createdAt: 'asc' } }); }
}
```

Commit.

---

### Task 7: REST + WS endpoints

`apps/api/src/jobs/job.controller.ts`:

```ts
@Controller()
@UseGuards(JwtGuard)
export class JobController {
  constructor(private dag: DagExecutor, private prisma: PrismaService) {}

  @Post('dags') submit(@Body() body: unknown) {
    const dto = DagSubmitDto.parse(body);
    return this.dag.submit(dto).then((dagId) => ({ dagId }));
  }
  @Get('dags/:id/jobs') list(@Param('id') dagId: string) {
    return this.prisma.job.findMany({ where: { dagId }, orderBy: { createdAt: 'asc' } });
  }
  @Post('jobs/:id/retry') async retry(@Param('id') id: string) {
    await this.prisma.job.update({ where: { id }, data: { status: 'pending', error: null, result: undefined } });
    return { ok: true };
  }
  @Post('jobs/:id/cancel') cancel(@Param('id') id: string) {
    return this.prisma.job.update({ where: { id }, data: { status: 'canceled' } });
  }
}
```

`apps/api/src/jobs/job.gateway.ts`:

```ts
@WebSocketGateway({ namespace: '/jobs' })
export class JobGateway implements OnGatewayInit {
  @WebSocketServer() server!: Server;
  constructor(private bus: EventBus) {}
  async afterInit() {
    await this.bus.subscribePattern('dag.events');
    this.bus.on('dag.events', (evt: DagEvent) => this.server.emit('event', evt));
  }
}
```

- [ ] **e2e test** in `test/dag.e2e.spec.ts` — submit 5-node fixture, await `dag.completed`, assert all jobs `completed`, snapshot count = node count. Commit.

---

### Task 8: Frontend — jobs UI + react-flow

```
pnpm --filter @exgraph/web add reactflow
pnpm --filter @exgraph/web exec npx shadcn@latest add table tabs
```

- [ ] **`hooks/useJobStream.ts`** — socket.io client on `/jobs` namespace, returns `(dagId) → { jobs, events }`.
- [ ] **`components/jobs/DagView.tsx`** — react-flow, node color keyed on status (`pending` gray, `ready` blue pulse, `running` blue, `completed` green, `failed` red).
- [ ] **`app/jobs/page.tsx`** — table of DAGs (group jobs by `dagId`), status counts.
- [ ] **`app/jobs/[id]/page.tsx`** — DagView + per-node detail Sheet w/ snapshot list + retry/cancel buttons.
- [ ] **Playwright `tests/dag.spec.ts`** — POST a fixture DAG via api, open jobs page, assert all 5 nodes turn green within 10s.

Commit `feat(web): jobs UI w/ react-flow DAG view`.

---

## Demo (slice 2 acceptance)

Fixture DAG (saved as `apps/api/test/fixtures/dag-demo.json`):
```json
{
  "concurrency": 3,
  "nodes": [
    { "id": "a", "type": "echo",  "payload": { "msg": "hello" } },
    { "id": "b", "type": "sleep", "payload": { "ms": 500 }, "deps": ["a"] },
    { "id": "c", "type": "sleep", "payload": { "ms": 800 }, "deps": ["a"] },
    { "id": "d", "type": "echo",  "payload": { "msg": "after b+c" }, "deps": ["b","c"] },
    { "id": "e", "type": "echo",  "payload": { "msg": "done" }, "deps": ["d"] }
  ]
}
```

1. `curl -X POST :3001/dags -H authorization: ... -d @fixture` → `{dagId}`.
2. Open `/jobs/<dagId>` → watch a→{b,c parallel}→d→e flip green.
3. Tag `slice-2-jobs-dag`, merge.

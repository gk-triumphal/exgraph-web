# exgraph-web Slice 7 — Trace + Replay + Observability

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** Every agent turn, tool call, LLM stream, and DAG transition is recorded as a structured `trace` row. UI replay viewer steps through a past session decision-by-decision. Metrics dashboard shows latency p50/p95, failure rate, and cost per model per day. Pino + OpenTelemetry plumbed.

**Architecture:** `TraceLogger` is a Nest interceptor on `AgentRunner.run`, `GraphClient.callTool`, `LlmAdapter.stream`, and bus events. Writes append-only `trace` rows + JSONL on disk under `/var/exgraph/traces/<sessionId>.jsonl` (configurable). OTel SDK initialized in `main.ts` w/ OTLP exporter env-controlled (defaults off). Replay viewer reads `trace` rows chronologically and re-renders the chat + DAG state as it was at any point in time.

**Tech additions:** `pino`, `pino-pretty`, `@opentelemetry/sdk-node`, `@opentelemetry/auto-instrumentations-node`, `@opentelemetry/exporter-trace-otlp-http`, `prom-client`, `nivo` (or `recharts`) for charts.

---

## File map

**Create — backend:**
- `apps/api/src/trace/trace.module.ts`
- `apps/api/src/trace/trace.logger.ts`
- `apps/api/src/trace/trace.interceptor.ts`
- `apps/api/src/trace/trace.controller.ts`
- `apps/api/src/trace/trace.service.ts`
- `apps/api/src/trace/jsonl.writer.ts`
- `apps/api/src/trace/jsonl.writer.spec.ts`
- `apps/api/src/trace/trace.replay.ts`
- `apps/api/src/observability/observability.module.ts`
- `apps/api/src/observability/otel.bootstrap.ts`
- `apps/api/src/observability/metrics.controller.ts`
- `apps/api/src/observability/metrics.registry.ts`
- `apps/api/test/trace.e2e.spec.ts`

**Create — shared:**
- `packages/shared/src/trace.schemas.ts`
- `packages/shared/src/metrics.schemas.ts`

**Create — frontend:**
- `apps/web/src/app/traces/[sessionId]/page.tsx`
- `apps/web/src/components/traces/TraceTimeline.tsx`
- `apps/web/src/components/traces/TraceEventRow.tsx`
- `apps/web/src/components/traces/ReplayScrubber.tsx`
- `apps/web/src/components/traces/ReplayChat.tsx`
- `apps/web/src/components/traces/ReplayDag.tsx`
- `apps/web/src/app/dashboard/page.tsx`
- `apps/web/src/components/dashboard/MetricsChart.tsx`
- `apps/web/src/components/dashboard/CostByModel.tsx`
- `apps/web/src/components/dashboard/FailureRate.tsx`
- `apps/web/tests/trace-replay.spec.ts`

**Modify:**
- `apps/api/src/main.ts` — call `bootstrapOtel()` before `NestFactory.create`
- `apps/api/src/agents/agent.runner.ts` — wrap each turn with `traceLogger.span('agent.turn', ...)`
- `apps/api/src/memory/graph.client.ts` — emit `trace` on every `callTool`
- `apps/api/src/jobs/job.queue.ts` — emit on `node.running`/`node.completed`/`node.failed`
- `apps/api/src/common/logger.ts` — swap baseline to pino

---

## Prisma migration `slice7-trace`

```prisma
model Trace {
  id         String   @id @default(uuid())
  sessionId  String?
  dagId      String?
  jobId      String?
  kind       String                                       // agent.turn | tool.call | llm.stream | dag.event | http.request
  actor      String?                                      // agent id / system
  input      Json     @default("{}")
  output     Json     @default("{}")
  elapsedMs  Int
  ok         Boolean  @default(true)
  errorMsg   String?
  ts         DateTime @default(now())
  @@index([sessionId, ts])
  @@index([kind, ts])
}
```

Run: `pnpm --filter @exgraph/api exec prisma migrate dev --name slice7-trace`.

---

## Tasks

### Task 1: Shared schemas

`packages/shared/src/trace.schemas.ts`:

```ts
import { z } from 'zod';
export const TraceKind = z.enum(['agent.turn','tool.call','llm.stream','dag.event','http.request']);
export const TraceDto = z.object({
  id: z.string(), sessionId: z.string().nullable(),
  dagId: z.string().nullable(), jobId: z.string().nullable(),
  kind: TraceKind, actor: z.string().nullable(),
  input: z.unknown(), output: z.unknown(),
  elapsedMs: z.number(), ok: z.boolean(), errorMsg: z.string().nullable(),
  ts: z.string(),
});
```

`packages/shared/src/metrics.schemas.ts`:

```ts
export const MetricsBucket = z.object({
  bucketTs: z.string(),                       // ISO date / hour key
  p50: z.number(), p95: z.number(),
  count: z.number(), failures: z.number(),
});
export const CostByModelPoint = z.object({ day: z.string(), model: z.string(), costUsd: z.number(), tokensIn: z.number(), tokensOut: z.number() });
```

Commit.

---

### Task 2: TraceLogger + JSONL writer

`apps/api/src/trace/trace.logger.ts`:

```ts
@Injectable()
export class TraceLogger {
  constructor(private prisma: PrismaService, private jsonl: JsonlWriter) {}

  async span<T>(args: { kind: TraceKind; sessionId?: string|null; dagId?: string|null; jobId?: string|null; actor?: string|null; input: unknown; }, fn: () => Promise<T>): Promise<T> {
    const start = Date.now();
    try {
      const output = await fn();
      await this.write({ ...args, output, ok: true, elapsedMs: Date.now() - start });
      return output;
    } catch (e: any) {
      await this.write({ ...args, output: null, ok: false, errorMsg: e.message, elapsedMs: Date.now() - start });
      throw e;
    }
  }

  private async write(row: Omit<TraceDto,'id'|'ts'> & { output: unknown; errorMsg?: string|null }) {
    const created = await this.prisma.trace.create({ data: { ...row, input: row.input as never, output: row.output as never, errorMsg: row.errorMsg ?? null } });
    await this.jsonl.appendLine(row.sessionId ?? 'global', created);
  }
}
```

`apps/api/src/trace/jsonl.writer.ts`:

```ts
@Injectable()
export class JsonlWriter implements OnModuleDestroy {
  private streams = new Map<string, fs.WriteStream>();
  private dir = process.env.TRACE_DIR ?? '/var/exgraph/traces';
  async appendLine(sessionId: string, row: unknown) {
    let s = this.streams.get(sessionId);
    if (!s) {
      await fsp.mkdir(this.dir, { recursive: true });
      s = fs.createWriteStream(path.join(this.dir, `${sessionId}.jsonl`), { flags: 'a' });
      this.streams.set(sessionId, s);
    }
    await new Promise<void>((res, rej) => s!.write(JSON.stringify(row) + '\n', (e) => e ? rej(e) : res()));
  }
  async onModuleDestroy() { for (const [, s] of this.streams) s.end(); }
}
```

- [ ] **Spec:** `appendLine` writes valid JSONL; reading back the file yields N rows for N calls. Commit.

---

### Task 3: Instrument call sites

- [ ] `GraphClient.callTool` → wrap body in `this.traceLogger.span({ kind:'tool.call', sessionId: ctx?.sessionId ?? null, actor: ctx?.agentId ?? null, input: { name, args } }, () => realCall())`. To thread context, add an optional `traceCtx` parameter (defaulting to `null`); update `AgentRunner` to pass `{ sessionId, agentId }`.
- [ ] `AgentRunner.run` → wrap whole `for-each-round` loop in one `span({ kind:'agent.turn' })`.
- [ ] `JobQueue.run` → wrap `execute(job)` in `span({ kind:'dag.event', jobId, dagId })`.
- [ ] `EventBus` no instrumentation (publishes are too high-volume; rely on consumer spans).
- [ ] Spec: e2e (`trace.e2e.spec.ts`) drives a `/run` flow, then asserts `trace` rows: ≥1 `agent.turn`, ≥1 `tool.call`, ≥1 `dag.event`, all w/ non-zero `elapsedMs`.

Commit `feat(api): trace logger instrumentation across runner/tools/jobs`.

---

### Task 4: TraceController — query + replay snapshots

`apps/api/src/trace/trace.controller.ts`:

```ts
@Controller('traces')
@UseGuards(JwtGuard)
export class TraceController {
  constructor(private prisma: PrismaService, private replay: TraceReplay) {}
  @Get('sessions/:id')      list(@Param('id') id: string)                      { return this.prisma.trace.findMany({ where: { sessionId: id }, orderBy: { ts: 'asc' }, take: 5000 }); }
  @Get('sessions/:id/at')   at(@Param('id') id: string, @Query('ts') ts: string) { return this.replay.snapshotAt(id, new Date(ts)); }
  @Get('events')            recent(@Query('kind') kind?: string)                { return this.prisma.trace.findMany({ where: kind ? { kind } : undefined, orderBy: { ts: 'desc' }, take: 200 }); }
}
```

`apps/api/src/trace/trace.replay.ts`:

```ts
@Injectable()
export class TraceReplay {
  constructor(private prisma: PrismaService) {}
  /** Given a sessionId and a timestamp, reconstruct: messages-so-far, dag-state-so-far. */
  async snapshotAt(sessionId: string, ts: Date) {
    const messages = await this.prisma.message.findMany({ where: { sessionId, createdAt: { lte: ts } }, orderBy: { createdAt: 'asc' } });
    const traces  = await this.prisma.trace.findMany({ where: { sessionId, ts: { lte: ts } }, orderBy: { ts: 'asc' } });
    const dagIds = Array.from(new Set(traces.map((t) => t.dagId).filter(Boolean) as string[]));
    const jobs = dagIds.length ? await this.prisma.job.findMany({ where: { dagId: { in: dagIds } } }) : [];
    // For each job, determine its status *at* ts by walking the trace events.
    const jobStatusAtTs: Record<string, string> = {};
    for (const j of jobs) jobStatusAtTs[j.id] = 'pending';
    for (const t of traces) {
      if (t.kind !== 'dag.event' || !t.jobId) continue;
      const out = (t.output as any) ?? {};
      if (out.kind === 'node.ready')      jobStatusAtTs[t.jobId] = 'ready';
      if (out.kind === 'node.running')    jobStatusAtTs[t.jobId] = 'running';
      if (out.kind === 'node.completed')  jobStatusAtTs[t.jobId] = 'completed';
      if (out.kind === 'node.failed')     jobStatusAtTs[t.jobId] = 'failed';
    }
    return { messages, jobs: jobs.map((j) => ({ ...j, status: jobStatusAtTs[j.id] ?? j.status })) };
  }
}
```

- [ ] **Spec:** seed messages + traces w/ known timestamps; assert `snapshotAt(midpoint)` returns half the messages and intermediate job statuses. Commit.

---

### Task 5: Pino + OpenTelemetry bootstrap

`apps/api/src/observability/otel.bootstrap.ts`:

```ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';

export function bootstrapOtel() {
  if (!process.env.OTEL_EXPORTER_OTLP_ENDPOINT) return null;
  const sdk = new NodeSDK({
    serviceName: 'exgraph-api',
    traceExporter: new OTLPTraceExporter({ url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT }),
    instrumentations: [getNodeAutoInstrumentations()],
  });
  sdk.start();
  return sdk;
}
```

`main.ts` change:

```ts
import { bootstrapOtel } from './observability/otel.bootstrap.js';
bootstrapOtel();
import { NestFactory } from '@nestjs/core';
// ...
```

Replace `apps/api/src/common/logger.ts` `appLogger` w/ pino-based:

```ts
import pino from 'pino';
import { LoggerService } from '@nestjs/common';
export const pinoLogger = pino({ level: process.env.LOG_LEVEL ?? 'info', redact: ['req.headers.authorization'] });
export const appLogger: LoggerService = {
  log: (m, ctx) => pinoLogger.info({ ctx }, String(m)),
  error: (m, t, ctx) => pinoLogger.error({ ctx, trace: t }, String(m)),
  warn: (m, ctx) => pinoLogger.warn({ ctx }, String(m)),
  debug: (m, ctx) => pinoLogger.debug({ ctx }, String(m)),
  verbose: (m, ctx) => pinoLogger.trace({ ctx }, String(m)),
};
```

Add `LOG_LEVEL` + `OTEL_EXPORTER_OTLP_ENDPOINT` to `.env.example`.

Commit.

---

### Task 6: Prometheus metrics

`apps/api/src/observability/metrics.registry.ts`:

```ts
import { Counter, Histogram, Registry } from 'prom-client';
export const registry = new Registry();
export const llmTurnLatency = new Histogram({ name: 'exgraph_llm_turn_ms', help: 'agent turn duration ms', labelNames: ['model','role'], buckets: [50,100,250,500,1000,2500,5000,10_000,30_000], registers: [registry] });
export const toolCallLatency = new Histogram({ name: 'exgraph_tool_call_ms', help: 'mcp tool call duration ms', labelNames: ['tool'], buckets: [10,50,100,250,500,1000,5000], registers: [registry] });
export const jobFailures = new Counter({ name: 'exgraph_job_failures_total', help: 'failed jobs', labelNames: ['type'], registers: [registry] });
```

Wire into the same instrumentation points as `TraceLogger` (one helper `recordLatency(label, ms)`).

`metrics.controller.ts`:

```ts
@Controller()
export class MetricsController {
  @Get('metrics') async metrics(@Res() res: Response) {
    res.setHeader('content-type', registry.contentType);
    res.end(await registry.metrics());
  }
}
```

(`/metrics` deliberately unguarded; bind to internal network only in compose.)

Commit.

---

### Task 7: Frontend — replay viewer

```
pnpm --filter @exgraph/web add recharts
pnpm --filter @exgraph/web exec npx shadcn@latest add slider
```

- [ ] `app/traces/[sessionId]/page.tsx` — three-pane: timeline (left), `ReplayChat` (center), `ReplayDag` (right). Top bar has `ReplayScrubber` (Slider over `[firstTs, lastTs]`).
- [ ] `ReplayScrubber` → debounces `GET /traces/sessions/:id/at?ts=...` → updates center+right.
- [ ] `TraceTimeline` lists rows w/ icon per `kind`; click → jump scrubber.
- [ ] `TraceEventRow` shows expandable JSON of `input`/`output`.
- [ ] Playwright: run a known fixture session via api seeding, open `/traces/<id>`, scrub to 50%, assert half the messages visible, half the DAG nodes green.

Commit.

---

### Task 8: Dashboard — metrics charts

- [ ] `GET /metrics-summary` Nest endpoint that aggregates `trace` rows into `MetricsBucket[]` (per hour, last 24h) and ledger rows into `CostByModelPoint[]` (per day, last 14 days). Cheap pg aggregation, no Prometheus dep.
- [ ] `app/dashboard/page.tsx` — three Cards: latency line chart (`MetricsChart`), failure rate area chart (`FailureRate`), cost bar chart (`CostByModel`).
- [ ] Playwright: dashboard renders all three w/ at least one data point after fixture run.

Commit.

---

## Demo (slice 7 acceptance)

1. Run a `/run build login` flow → flow finishes.
2. `/dashboard` → latency, failure %, cost by model all populated.
3. `/traces/<sessionId>` → scrub from 0% → 100% → chat + DAG rebuild step by step.
4. `curl localhost:3001/metrics` returns Prometheus exposition (proves `/metrics` works for scrapers).
5. If `OTEL_EXPORTER_OTLP_ENDPOINT` set to a local collector → traces visible in Jaeger UI (manual check).
6. Tag `slice-7-trace-observability`.

# exgraph-web Slice 5 — Plans + xstate Workflows Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** Drop a `PLAN.md` into the UI → parser splits it into a task DAG → orchestrator executes → checkboxes (`- [ ]` → `- [x]`) are written back to the source file as tasks finish. Three modes (`plan` / `deliver` / `debug`) become xstate v5 machines that gate which agents/skills are active and which transitions are allowed.

**Architecture:** `PlanParser` ports `exgrpah-npm/src/extractors/plan.js` semantics plus checkbox + task-list extraction. `PlanExecutor` translates parsed tasks → orchestrator goals, listens for `node.completed`, and rewrites checkboxes in the source markdown via a stable AST edit. `WorkflowMachine` is one xstate v5 actor per session; state determines allowed agents (e.g. `debug` mode = critic+coder only, no planner). Mode switches go through the machine — invalid transitions rejected.

**Tech additions:** `xstate@5`, `remark` + `remark-parse` + `unified` for AST checkbox rewrite, `react-flow` (already in).

---

## File map

**Create — backend:**
- `apps/api/src/plans/plans.module.ts`
- `apps/api/src/plans/plan.controller.ts`
- `apps/api/src/plans/plan.service.ts`
- `apps/api/src/plans/plan.parser.ts`
- `apps/api/src/plans/plan.parser.spec.ts`
- `apps/api/src/plans/plan.executor.ts`
- `apps/api/src/plans/plan.executor.spec.ts`
- `apps/api/src/plans/checkbox.writer.ts`
- `apps/api/src/plans/checkbox.writer.spec.ts`
- `apps/api/src/workflows/workflows.module.ts`
- `apps/api/src/workflows/workflow.machine.ts`
- `apps/api/src/workflows/workflow.machine.spec.ts`
- `apps/api/src/workflows/workflow.service.ts`
- `apps/api/test/plans.e2e.spec.ts`

**Create — shared:**
- `packages/shared/src/plan-doc.schemas.ts`
- `packages/shared/src/workflow.schemas.ts`

**Create — frontend:**
- `apps/web/src/app/plans/page.tsx`
- `apps/web/src/app/plans/[id]/page.tsx`
- `apps/web/src/components/plans/PlanUploader.tsx`
- `apps/web/src/components/plans/PlanDagView.tsx`
- `apps/web/src/components/plans/ModeSwitcher.tsx`
- `apps/web/src/components/plans/CheckboxList.tsx`
- `apps/web/tests/plans.spec.ts`

**Modify:**
- `apps/api/src/chat/chat.service.ts` — `/mode <plan|deliver|debug>` slash command → `WorkflowService.transition`
- `apps/api/src/orchestrator/orchestrator.service.ts` — consult `WorkflowService` for which agents are active for the session's current mode

---

## Prisma migration `slice5-plans`

```prisma
model Plan {
  id            String   @id @default(uuid())
  projectId     String
  name          String
  sourceMd      String                                          // original markdown text
  sourcePath    String?                                         // original file path on host, for writeback
  parsedTasks   Json
  status        String   @default("draft")                      // draft | running | done | failed
  dagId         String?
  createdAt     DateTime @default(now())
  @@index([projectId, status])
}

// add to Session:
//   currentMode + resumeMode already in slice 1
```

Run: `pnpm --filter @exgraph/api exec prisma migrate dev --name slice5-plans`.

---

## Tasks

### Task 1: Shared plan-doc schemas

`packages/shared/src/plan-doc.schemas.ts`:

```ts
import { z } from 'zod';
export const PlanTaskNode = z.object({
  id: z.string(),                                    // slug from heading or task line
  title: z.string(),
  description: z.string(),
  agent: z.string().default('coder'),
  deps: z.array(z.string()).default([]),
  checkboxLine: z.number().int().nullable(),          // line index in source markdown
  done: z.boolean().default(false),
});
export const PlanDoc = z.object({
  name: z.string(),
  description: z.string(),
  tasks: z.array(PlanTaskNode),
});
export type PlanDoc = z.infer<typeof PlanDoc>;
```

`packages/shared/src/workflow.schemas.ts`:

```ts
import { z } from 'zod';
export const WorkflowMode = z.enum(['plan','deliver','debug']);
export const WorkflowEvent = z.enum(['START_DELIVER','BACK_TO_PLAN','START_DEBUG','RESOLVE','PAUSE','RESUME']);
```

Commit.

---

### Task 2: PlanParser

`apps/api/src/plans/plan.parser.ts`:

```ts
import { unified } from 'unified';
import remarkParse from 'remark-parse';
import { PlanDoc, PlanTaskNode } from '@exgraph/shared';

export class PlanParser {
  parse(md: string): PlanDoc {
    const tree = unified().use(remarkParse).parse(md) as any;
    const title = (tree.children.find((c: any) => c.type === 'heading' && c.depth === 1)?.children?.[0]?.value ?? 'plan').trim();
    const desc = firstParagraph(tree) ?? '';
    const tasks: PlanTaskNode[] = [];

    // Strategy: list items with checkbox become tasks; their text becomes title;
    // sibling paragraph text under the item = description; nested list of "depends on:" lines = deps.
    walkLists(tree, (item: any, parentSection: string | null) => {
      if (item.checked === null || item.checked === undefined) return;
      const titleText = mdToString(item.children?.[0]).trim();
      if (!titleText) return;
      const id = slugify(`${parentSection ?? ''} ${titleText}`).slice(0, 60);
      const descText = item.children.slice(1).map(mdToString).join('\n').trim();
      const deps = extractDeps(descText);
      const agent = extractAgent(descText) ?? defaultAgentFor(titleText);
      tasks.push({ id, title: titleText, description: descText, agent, deps, checkboxLine: item.position?.start?.line ?? null, done: !!item.checked });
    });

    return { name: title.slice(0, 160), description: desc.slice(0, 800), tasks };
  }
}
```

Helpers (`slugify`, `walkLists`, `mdToString`, `extractDeps`, `extractAgent`, `defaultAgentFor`, `firstParagraph`) all live in `plan.parser.ts`. `extractDeps` finds lines matching `/^depends on:\s*(.+)$/i` and splits on commas → expected slugs of sibling tasks.

- [ ] **Spec:** parser run against fixture `apps/api/test/fixtures/plan-fixture.md`:

```markdown
# Plan: User auth

Build authentication.

## Tasks

- [ ] Create login component
  Builds React form.
  agent: coder
- [ ] Wire login route
  depends on: create-login-component
  agent: coder
- [x] Decide auth scheme
  agent: planner
```

Assert: 3 tasks, ids `create-login-component`, `wire-login-route`, `decide-auth-scheme`; `wire-login-route.deps = ['create-login-component']`; `decide-auth-scheme.done = true`.

- [ ] Commit.

---

### Task 3: CheckboxWriter

`apps/api/src/plans/checkbox.writer.ts`:

```ts
export class CheckboxWriter {
  /** Returns new markdown with `- [ ]` at given line numbers flipped to `- [x]`. */
  flip(md: string, lines: number[]): string {
    const set = new Set(lines);
    return md.split(/\r?\n/).map((ln, i) => set.has(i + 1) ? ln.replace(/-\s*\[\s\]/, '- [x]') : ln).join('\n');
  }
}
```

- [ ] **Spec:** round-trip — flip line of fixture, re-parse w/ `PlanParser`, assert that task's `.done === true`. Commit.

---

### Task 4: Workflow xstate machine

`apps/api/src/workflows/workflow.machine.ts`:

```ts
import { createMachine, assign } from 'xstate';
import type { WorkflowMode } from '@exgraph/shared';

export const workflowMachine = createMachine({
  id: 'workflow',
  initial: 'plan',
  context: { activeAgents: ['planner','coder','critic'] as string[] },
  states: {
    plan:    { on: { START_DELIVER: 'deliver', START_DEBUG: 'debug' }, entry: assign({ activeAgents: () => ['planner','critic'] }) },
    deliver: { on: { BACK_TO_PLAN: 'plan', START_DEBUG: 'debug', PAUSE: 'paused' }, entry: assign({ activeAgents: () => ['coder','critic'] }) },
    debug:   { on: { RESOLVE: 'deliver', BACK_TO_PLAN: 'plan' }, entry: assign({ activeAgents: () => ['critic','coder'] }) },
    paused:  { on: { RESUME: 'deliver', BACK_TO_PLAN: 'plan' }, entry: assign({ activeAgents: () => [] }) },
  },
});

export function activeAgentsFor(mode: WorkflowMode): string[] {
  if (mode === 'plan') return ['planner','critic'];
  if (mode === 'deliver') return ['coder','critic'];
  if (mode === 'debug') return ['critic','coder'];
  return [];
}
```

`workflow.service.ts` holds one xstate actor per session (in-memory map; rebuilt from `session.currentMode` on demand):

```ts
@Injectable()
export class WorkflowService {
  private actors = new Map<string, Actor<typeof workflowMachine>>();
  constructor(private prisma: PrismaService) {}
  for(sessionId: string, mode: WorkflowMode) {
    let a = this.actors.get(sessionId);
    if (!a) { a = createActor(workflowMachine, { snapshot: undefined }); a.start(); this.actors.set(sessionId, a); }
    if (a.getSnapshot().value !== mode) { /* fast-forward */ a.send({ type: modeToEvent(mode) } as any); }
    return a;
  }
  async transition(sessionId: string, event: WorkflowEvent) {
    const session = await this.prisma.session.findUniqueOrThrow({ where: { id: sessionId } });
    const a = this.for(sessionId, session.currentMode as WorkflowMode);
    a.send({ type: event });
    const next = a.getSnapshot().value as WorkflowMode;
    await this.prisma.session.update({ where: { id: sessionId }, data: { currentMode: next } });
    return next;
  }
  activeAgents(sessionId: string) { return this.actors.get(sessionId)?.getSnapshot().context.activeAgents ?? []; }
}
```

`OrchestratorService.run` filters planner-emitted tasks to keep only those whose `agent` is in `workflow.activeAgents`. If filtered to empty, returns 400 ("no agents active in current mode").

- [ ] **Spec:** state transitions match table; invalid transition (`RESOLVE` from `plan`) throws. Commit.

---

### Task 5: PlanService + PlanExecutor

`apps/api/src/plans/plan.service.ts`:

```ts
@Injectable()
export class PlanService {
  constructor(private prisma: PrismaService, private parser: PlanParser) {}
  async upload(args: { projectId: string; sourceMd: string; sourcePath?: string }) {
    const parsed = this.parser.parse(args.sourceMd);
    return this.prisma.plan.create({ data: { projectId: args.projectId, name: parsed.name, sourceMd: args.sourceMd, sourcePath: args.sourcePath ?? null, parsedTasks: parsed as never } });
  }
}
```

`apps/api/src/plans/plan.executor.ts`:

```ts
@Injectable()
export class PlanExecutor implements OnModuleInit {
  constructor(private prisma: PrismaService, private dag: DagExecutor, private bus: EventBus, private writer: CheckboxWriter) {}
  async onModuleInit() {
    await this.bus.subscribePattern('dag.events');
    this.bus.on('dag.events', (evt: DagEvent) => { if (evt.kind === 'node.completed') void this.onCompleted(evt); });
  }
  async execute(planId: string): Promise<string> {
    const plan = await this.prisma.plan.findUniqueOrThrow({ where: { id: planId } });
    const parsed = plan.parsedTasks as unknown as PlanDoc;
    const pending = parsed.tasks.filter((t) => !t.done);
    const dagId = await this.dag.submit({
      concurrency: 3,
      nodes: pending.map((t) => ({
        id: t.id, type: 'agent', deps: t.deps,
        payload: { agentName: t.agent, description: `${t.title}\n\n${t.description}`, input: { planTaskId: t.id, planId: plan.id, checkboxLine: t.checkboxLine } },
      })),
    });
    await this.prisma.plan.update({ where: { id: planId }, data: { status: 'running', dagId } });
    return dagId;
  }
  private async onCompleted(evt: Extract<DagEvent,{kind:'node.completed'}>) {
    const job = await this.prisma.job.findUniqueOrThrow({ where: { id: evt.jobId } });
    const input = (job.payload as any)?.input as { planId?: string; checkboxLine?: number | null } | undefined;
    if (!input?.planId) return;
    const plan = await this.prisma.plan.findUnique({ where: { id: input.planId } }); if (!plan) return;
    if (typeof input.checkboxLine === 'number') {
      const next = this.writer.flip(plan.sourceMd, [input.checkboxLine]);
      await this.prisma.plan.update({ where: { id: plan.id }, data: { sourceMd: next } });
      if (plan.sourcePath) { try { await fs.writeFile(plan.sourcePath, next, 'utf8'); } catch (e) { /* host fs may be readonly in container */ } }
    }
  }
}
```

`plan.controller.ts`:

```ts
@Controller('plans')
@UseGuards(JwtGuard)
export class PlanController {
  constructor(private svc: PlanService, private exec: PlanExecutor, private prisma: PrismaService) {}
  @Post()           upload(@Req() r: AuthedReq, @Body() body: { sourceMd: string; sourcePath?: string }) { return this.svc.upload({ projectId: r.user.projectId, sourceMd: body.sourceMd, sourcePath: body.sourcePath }); }
  @Get()            list(@Req() r: AuthedReq)        { return this.prisma.plan.findMany({ where: { projectId: r.user.projectId }, orderBy: { createdAt: 'desc' } }); }
  @Get(':id')       get(@Param('id') id: string)     { return this.prisma.plan.findUniqueOrThrow({ where: { id } }); }
  @Post(':id/run')  run(@Param('id') id: string)     { return this.exec.execute(id).then((dagId) => ({ dagId })); }
}
```

- [ ] **e2e:** upload `plan-fixture.md`, run it, await `dag.completed`, assert `Plan.sourceMd` now has 3 of 3 tasks checked. Commit.

---

### Task 6: Frontend — plans UI + mode switcher

```
pnpm --filter @exgraph/web exec npx shadcn@latest add textarea label progress
```

- [ ] `plans/page.tsx` — list w/ "Upload PLAN.md" button → `PlanUploader` (drag-drop or paste textarea, POST `/plans`).
- [ ] `plans/[id]/page.tsx` — split: left `CheckboxList` (live) + right `PlanDagView` (react-flow). Subscribes to `/jobs` namespace filtered by `dagId`.
- [ ] `ModeSwitcher.tsx` (rendered in chat header) — three buttons `plan`/`deliver`/`debug`. Disabled state reflects machine: e.g. you cannot click `deliver` from `debug` directly (must `RESOLVE` first). On click → POST `/sessions/:id/mode` with the appropriate event.
- [ ] Playwright `tests/plans.spec.ts`: upload fixture, click run, assert checkbox 1 + 3 flip within 30s.

Commit `feat(web): plans UI + mode switcher`.

---

## Demo (slice 5 acceptance)

1. `docker compose up -d`, login.
2. `/plans` → upload `PLAN.md` (the project's own roadmap, even).
3. See parsed task list w/ checkboxes; click "Run".
4. Watch DAG side panel + checkboxes flip as agent jobs finish.
5. Open uploaded plan file on disk → checkboxes persisted (if `sourcePath` set + container has rw mount).
6. Tag `slice-5-plans-workflows`.

**Risk note:** plan parser is markdown-format-sensitive. Ship with `plan-fixture.md` + 2 real exgrpah-npm-generated PLAN.md files as parser corpus. Anything that fails the parser at upload time returns a 400 with the offending line — never silently drops tasks.

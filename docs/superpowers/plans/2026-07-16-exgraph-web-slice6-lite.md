# exgraph-web Slice 6 (lite) — Skill Loader + Reactive File Watcher

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal (cut):** Ship just two things from PLAN.md slice 6:
1. **Skill loader as a first-class tool surface** — skills under `exgrpah-npm/skills/*/SKILL.md` (already copied in slice 1) plus project-local `<projectRoot>/.skills/*/SKILL.md` are loadable on demand as agent tools.
2. **Reactive memory** — chokidar watches the mounted project root, emits `file.*` bus events; orchestrator runs a `sync` skill on relevant file changes, refreshing the component graph.

**Deferred to v1.1:** YAML macros, full skill management UI (CRUD beyond list+detail), MCP-notification fan-out.

**Architecture:** `SkillRegistry` already exists (slice 1). Add `skill.tool.ts` which wraps a skill as a virtual tool — agent can call `load_skill(name)` to inject the skill's methodology into its next turn, or `run_skill(name, args)` to invoke a skill's `.js` manifest if present. `WatcherService` (chokidar) → `EventBus` topic `file.changed|added|removed`. `ReactiveOrchestrator` subscribes; debounces 500ms per path; matches against a configurable rule set; enqueues an orchestrator goal.

**Tech additions:** `chokidar`.

---

## File map

**Create — backend:**
- `apps/api/src/skills/skill.tool.ts`
- `apps/api/src/skills/skill.tool.spec.ts`
- `apps/api/src/skills/skill.controller.ts`
- `apps/api/src/watcher/watcher.module.ts`
- `apps/api/src/watcher/watcher.service.ts`
- `apps/api/src/watcher/watcher.service.spec.ts`
- `apps/api/src/watcher/reactive.orchestrator.ts`
- `apps/api/src/watcher/reactive.rules.ts`
- `apps/api/test/reactive.e2e.spec.ts`

**Create — shared:**
- `packages/shared/src/skill.schemas.ts`
- `packages/shared/src/file-event.schemas.ts`

**Create — frontend:**
- `apps/web/src/app/skills/page.tsx`
- `apps/web/src/app/skills/[name]/page.tsx`
- `apps/web/src/components/skills/SkillCard.tsx`
- `apps/web/src/components/skills/SkillMarkdown.tsx`
- `apps/web/tests/skills.spec.ts`

**Modify:**
- `apps/api/src/tools/tool.registry.ts` — surface skills as `load_skill` and `run_skill` virtual tools alongside MCP tools
- `apps/api/src/agents/agent.runner.ts` — when a tool call name is `load_skill` or `run_skill`, route to `SkillTool` instead of `GraphClient`

---

## Prisma migration `slice6-skills`

```prisma
model Skill {
  id         String   @id @default(uuid())
  projectId  String
  name       String                                       // matches dir name under .skills/
  kind       String                                       // doc | executable
  manifest   Json     @default("{}")
  source     String                                       // 'bundled' | 'project'
  path       String
  createdAt  DateTime @default(now())
  @@unique([projectId, name])
}
```

Run: `pnpm --filter @exgraph/api exec prisma migrate dev --name slice6-skills`.

`SkillRegistry.scan()` runs on boot and on watcher's `file.changed` for `.skills/**/SKILL.md` — upserts into this table for the UI to list. Executable skills (`SKILL.js` next to `SKILL.md`) marked `kind: 'executable'`.

---

## Tasks

### Task 1: Shared schemas

`packages/shared/src/skill.schemas.ts`:

```ts
import { z } from 'zod';
export const SkillKind = z.enum(['doc','executable']);
export const SkillDto = z.object({
  id: z.string(),
  name: z.string(),
  kind: SkillKind,
  source: z.enum(['bundled','project']),
  overview: z.string(),
  path: z.string(),
});
export const LoadSkillArgs   = z.object({ name: z.string() });
export const RunSkillArgs    = z.object({ name: z.string(), args: z.record(z.unknown()).default({}) });
```

`packages/shared/src/file-event.schemas.ts`:

```ts
import { z } from 'zod';
export const FileEvent = z.discriminatedUnion('kind', [
  z.object({ kind: z.literal('file.added'),   path: z.string() }),
  z.object({ kind: z.literal('file.changed'), path: z.string() }),
  z.object({ kind: z.literal('file.removed'), path: z.string() }),
]);
```

Commit.

---

### Task 2: SkillTool — virtual tools for agents

`apps/api/src/skills/skill.tool.ts`:

```ts
@Injectable()
export class SkillTool {
  constructor(private registry: SkillRegistry) {}

  asTools(): LlmTool[] {
    return [
      { name: 'load_skill', description: 'Load a skill\'s methodology into the conversation as guidance.', inputSchema: { type: 'object', required: ['name'], properties: { name: { type: 'string' } } } },
      { name: 'run_skill',  description: 'Execute a project-local executable skill by name.',              inputSchema: { type: 'object', required: ['name'], properties: { name: { type: 'string' }, args: { type: 'object' } } } },
    ];
  }

  async call(name: string, args: Record<string, unknown>): Promise<unknown> {
    if (name === 'load_skill') {
      const dto = LoadSkillArgs.parse(args);
      const skill = this.registry.byName(dto.name);
      if (!skill) throw new Error(`unknown skill: ${dto.name}`);
      return { name: skill.name, overview: skill.overview, methodology: skill.methodology };
    }
    if (name === 'run_skill') {
      const dto = RunSkillArgs.parse(args);
      const skill = this.registry.byName(dto.name);
      if (!skill || skill.kind !== 'executable') throw new Error(`not executable: ${dto.name}`);
      const mod = await import(/* @vite-ignore */ skill.path.replace(/SKILL\.md$/, 'SKILL.js'));
      if (typeof mod.run !== 'function') throw new Error(`SKILL.js missing exported run(args)`);
      return await mod.run(dto.args);
    }
    throw new Error(`SkillTool: unknown ${name}`);
  }
}
```

Update `ToolRegistry.list()` to concat `SkillTool.asTools()` (filtered by allowlist exactly like MCP tools).

Update `AgentRunner` tool dispatch:

```ts
const isSkillTool = ['load_skill','run_skill'].includes(c.name);
const result = isSkillTool ? await this.skillTool.call(c.name, c.args) : await this.graph.callTool(c.name, c.args);
```

- [ ] **Spec:** `load_skill({name:'plan'})` returns methodology text from fixture; `run_skill({name:'hello',args:{x:1}})` executes a fixture `SKILL.js` exporting `run(a){ return {x:a.x+1}; }`. Commit.

---

### Task 3: WatcherService

`apps/api/src/watcher/watcher.service.ts`:

```ts
@Injectable()
export class WatcherService implements OnModuleInit, OnModuleDestroy {
  private watcher?: chokidar.FSWatcher;
  constructor(private bus: EventBus) {}
  async onModuleInit() {
    const root = process.env.WATCH_ROOT;
    if (!root) return;                                              // opt-in only
    this.watcher = chokidar.watch(root, {
      ignored: [/node_modules/, /\.git/, /dist/, /\.next/, /\.turbo/],
      ignoreInitial: true, persistent: true, awaitWriteFinish: { stabilityThreshold: 300 },
    });
    const emit = (kind: 'file.added'|'file.changed'|'file.removed', p: string) => this.bus.publish('file.events', { kind, path: p });
    this.watcher.on('add',    (p) => emit('file.added', p));
    this.watcher.on('change', (p) => emit('file.changed', p));
    this.watcher.on('unlink', (p) => emit('file.removed', p));
  }
  async onModuleDestroy() { await this.watcher?.close(); }
}
```

`reactive.rules.ts`:

```ts
export type Rule = { pattern: RegExp; skill: string; argsFor: (path: string) => Record<string, unknown> };
export const DEFAULT_RULES: Rule[] = [
  { pattern: /\/\.skills\/[^/]+\/SKILL\.md$/, skill: 'rescan-skills', argsFor: (p) => ({ path: p }) },
  { pattern: /\.(ts|tsx|js|jsx)$/,            skill: 'sync',          argsFor: (p) => ({ path: p }) },
  { pattern: /\/PLAN\.md$/,                   skill: 'plan',          argsFor: (p) => ({ planPath: p }) },
];
```

`reactive.orchestrator.ts`:

```ts
@Injectable()
export class ReactiveOrchestrator implements OnModuleInit {
  private debounceTimers = new Map<string, NodeJS.Timeout>();
  constructor(private bus: EventBus, private orch: OrchestratorService, private prisma: PrismaService) {}
  async onModuleInit() {
    await this.bus.subscribePattern('file.events');
    this.bus.on('file.events', (evt: FileEvent) => this.handle(evt));
  }
  private handle(evt: FileEvent) {
    if (evt.kind === 'file.removed') return;                                          // ignore deletes for v1.1
    const rule = DEFAULT_RULES.find((r) => r.pattern.test(evt.path));
    if (!rule) return;
    const key = `${rule.skill}::${evt.path}`;
    clearTimeout(this.debounceTimers.get(key));
    const t = setTimeout(async () => {
      this.debounceTimers.delete(key);
      const projectId = await ensureDefaultProject(this.prisma);
      const sessionId = await ensureReactiveSession(this.prisma, projectId);
      await this.orch.run({ projectId, sessionId, goal: `Run skill "${rule.skill}" with args: ${JSON.stringify(rule.argsFor(evt.path))}` });
    }, 500);
    this.debounceTimers.set(key, t);
  }
}
```

`ensureReactiveSession` creates (or reuses) a long-lived session tagged `topic = 'reactive'`.

- [ ] **Spec for WatcherService:** stand up tmp dir + watcher pointed at it; touch `foo.ts`; assert `file.added` published with full path. Use Redis from compose.
- [ ] **Spec for ReactiveOrchestrator:** stub `OrchestratorService.run`; publish `{kind:'file.changed',path:'/x/foo.ts'}`; wait 600ms; assert run called once (debounce collapses bursts). Commit.

---

### Task 4: Skills controller (read-only API for UI)

`apps/api/src/skills/skill.controller.ts`:

```ts
@Controller('skills')
@UseGuards(JwtGuard)
export class SkillController {
  constructor(private prisma: PrismaService, private registry: SkillRegistry) {}
  @Get()            list(@Req() r: AuthedReq) { return this.prisma.skill.findMany({ where: { projectId: r.user.projectId } }); }
  @Get(':name')     get(@Req() r: AuthedReq, @Param('name') name: string) {
    return this.registry.byName(name) ?? this.prisma.skill.findUniqueOrThrow({ where: { projectId_name: { projectId: r.user.projectId, name } } });
  }
  @Post('rescan')   async rescan() { await this.registry.scan(); return { ok: true }; }
}
```

Commit.

---

### Task 5: Frontend — skills browser

```
pnpm --filter @exgraph/web exec npx shadcn@latest add accordion
```

- [ ] `skills/page.tsx` — grid of `SkillCard`s grouped by `source` (bundled vs project). "Rescan" button hits `POST /skills/rescan`.
- [ ] `skills/[name]/page.tsx` — full SKILL.md rendered via `react-markdown`. Top bar: kind badge, `load_skill` example invocation button (copies snippet).
- [ ] Playwright: open `/skills`, click `plan`, assert page contains "5-phase planning" string from `exgrpah-npm/skills/plan/SKILL.md`.

Commit `feat(web): skills browser`.

---

### Task 6: Wire a `sync` skill that exercises reactive loop

The `sync` skill in `exgrpah-npm/skills/sync/SKILL.md` describes git-sync + component re-save. For slice 6 lite, ship a thin bundled executable skill `apps/api/skills/sync/SKILL.js` that:

1. Reads its `args.path`.
2. Re-runs the component extractor against the changed file (port a minimal slice of `exgrpah-npm/src/extractors/components.js`).
3. Calls `save_component` via injected `graphClient`.

`SKILL.js`:

```js
export async function run(args, { graphClient, projectId, logger }) {
  const { extractComponentFromFile } = await import('../../src/extractors/component-single.js');
  const comp = await extractComponentFromFile(args.path);
  if (!comp) return { skipped: true, reason: 'no component detected' };
  await graphClient.callTool('save_component', { project_id: projectId, name: comp.name, description: comp.description, signature: comp.signature ?? '' });
  logger?.info(`reactive-sync: saved ${comp.name}`);
  return { saved: comp.name };
}
```

Port `extractComponentFromFile` from `exgrpah-npm/src/extractors/components.js` into `apps/api/src/extractors/component-single.ts`.

- [ ] **e2e** `test/reactive.e2e.spec.ts`:
  1. Start api w/ `WATCH_ROOT=/tmp/exgraph-react-test`.
  2. Write `Foo.tsx` containing a default export component into watch root.
  3. Wait 1s; assert `graph.callTool('save_component', ...)` was invoked w/ `name: 'Foo'`.

Commit.

---

## Demo (slice 6 lite acceptance)

1. `docker compose up -d` with `WATCH_ROOT=/workspace` mounted in `api` container.
2. Edit any `.tsx` file in mounted project → within ~1s, `/jobs` shows a new reactive orchestrator run → `save_component` MCP call lands → `/graph` shows the component with updated description.
3. `/skills` lists 12+ bundled skills (the originals from `exgrpah-npm/skills`). Open `plan` — methodology renders.
4. Tag `slice-6-lite-reactive-skills`. **v1.0 done.**

**v1.0 wrap-up:** announce internally, snapshot Postgres + Neo4j volumes, draft v1.1 backlog from PLAN.md slices 7–9 (trace replay, A2A bus, hardening, YAML macros).

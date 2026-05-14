# exgraph-web Slice 1 — Chat MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Browser parity with `exgrpah-npm` TUI: single-agent chat over WebSocket, streaming Anthropic responses, MCP tool calls, persistence to Postgres, session sidebar, markdown + tool-call cards.

**Architecture:** NestJS `ChatGateway` (socket.io) hosts a turn loop ported from `exgrpah-npm/src/commands/start.js` and `tui/App.js`. Anthropic adapter streams `messages.stream` deltas as WS frames. `GraphClient` ports `exgrpah-npm/src/client.js` to TS. Next.js chat page uses custom transport over socket.io (Vercel AI SDK `useChat` swapped for `useWsChat` hook).

**Tech additions:** `@anthropic-ai/sdk`, `socket.io`, `socket.io-client`, shadcn primitives (`Button`, `Input`, `Card`, `ScrollArea`, `Sheet`), `react-markdown`, `shiki`.

**Source porting map:**
| Source (`exgrpah-npm`) | Target (`apps/api/src`) |
|---|---|
| `src/client.js` | `memory/graph.client.ts` |
| `src/session.js` | `memory/state.store.ts` |
| `src/commands/start.js` (turn loop) | `chat/chat.service.ts` |
| `src/prompts.js` | `chat/system-prompt.ts` |
| `src/utils/skill-loader.js` | `skills/skill.loader.ts` |
| `src/tools/filter.js` | `tools/tool.filter.ts` |
| `src/llm.js` + provider | `llm/llm.adapter.ts`, `llm/providers/anthropic.ts` |

---

## File map

**Create — backend:**
- `apps/api/src/auth/auth.module.ts`
- `apps/api/src/auth/jwt.guard.ts`
- `apps/api/src/auth/dev-login.controller.ts`
- `apps/api/src/memory/memory.module.ts`
- `apps/api/src/memory/state.store.ts`
- `apps/api/src/memory/graph.client.ts`
- `apps/api/src/memory/graph.client.spec.ts`
- `apps/api/src/llm/llm.module.ts`
- `apps/api/src/llm/llm.adapter.ts`
- `apps/api/src/llm/providers/anthropic.ts`
- `apps/api/src/llm/providers/anthropic.spec.ts`
- `apps/api/src/llm/ledger.service.ts`
- `apps/api/src/tools/tools.module.ts`
- `apps/api/src/tools/tool.registry.ts`
- `apps/api/src/tools/tool.filter.ts`
- `apps/api/src/skills/skills.module.ts`
- `apps/api/src/skills/skill.loader.ts`
- `apps/api/src/skills/skill.registry.ts`
- `apps/api/src/chat/chat.module.ts`
- `apps/api/src/chat/chat.gateway.ts`
- `apps/api/src/chat/chat.controller.ts`
- `apps/api/src/chat/chat.service.ts`
- `apps/api/src/chat/system-prompt.ts`
- `apps/api/test/chat.e2e.spec.ts`

**Create — shared:**
- `packages/shared/src/chat.schemas.ts`
- `packages/shared/src/session.schemas.ts`

**Create — frontend:**
- `apps/web/src/lib/ws-client.ts`
- `apps/web/src/lib/api-client.ts`
- `apps/web/src/hooks/useWsChat.ts`
- `apps/web/src/app/(auth)/login/page.tsx`
- `apps/web/src/app/chat/page.tsx` (redirects to last or new session)
- `apps/web/src/app/chat/[sessionId]/page.tsx`
- `apps/web/src/components/chat/MessageList.tsx`
- `apps/web/src/components/chat/Message.tsx`
- `apps/web/src/components/chat/ToolCallCard.tsx`
- `apps/web/src/components/chat/AgentBadge.tsx`
- `apps/web/src/components/chat/ChatInput.tsx`
- `apps/web/src/components/chat/SessionSidebar.tsx`
- `apps/web/src/components/ui/{button,input,card,scroll-area,sheet}.tsx` (shadcn)
- `apps/web/tests/chat.spec.ts`

**Modify:**
- `apps/api/prisma/schema.prisma` — add models
- `apps/api/src/app.module.ts` — register new modules
- `apps/web/src/app/layout.tsx` — add SWR provider if needed

---

## Prisma migration

Add to `apps/api/prisma/schema.prisma`:

```prisma
model Project {
  id        String   @id @default(uuid())
  name      String
  mcpConfig Json     @default("{}")
  createdAt DateTime @default(now())
  sessions  Session[]
  messages  Message[]
  ledger    UsageLedger[]
}

model User {
  id    String @id @default(uuid())
  email String @unique
  role  String @default("admin")
}

model Session {
  id           String    @id @default(uuid())
  projectId    String
  project      Project   @relation(fields: [projectId], references: [id])
  status       String    @default("active")    // active | closed
  currentMode  String    @default("plan")      // plan | deliver | debug
  resumeMode   String    @default("auto")
  topic        String?
  topicSlug    String?
  openedAt     DateTime  @default(now())
  closedAt     DateTime?
  messages     Message[]
  mentions     Mention[]
  ledger       UsageLedger[]
  @@index([projectId, status])
}

model Message {
  id          String   @id @default(uuid())
  sessionId   String
  session     Session  @relation(fields: [sessionId], references: [id])
  projectId   String
  project     Project  @relation(fields: [projectId], references: [id])
  agentId     String?
  role        String                              // user | assistant | tool | system
  content     Json                                // {text} | {toolCall:{name,args}} | {toolResult:{name,result}}
  tokensIn    Int      @default(0)
  tokensOut   Int      @default(0)
  createdAt   DateTime @default(now())
  @@index([sessionId, createdAt])
}

model Mention {
  id        String  @id @default(uuid())
  sessionId String
  session   Session @relation(fields: [sessionId], references: [id])
  kind      String                                // component | decision | pattern
  name      String
  @@unique([sessionId, kind, name])
}

model UsageLedger {
  id        String   @id @default(uuid())
  sessionId String
  session   Session  @relation(fields: [sessionId], references: [id])
  projectId String
  project   Project  @relation(fields: [projectId], references: [id])
  agentId   String?
  jobId     String?
  tokensIn  Int
  tokensOut Int
  costUsd   Decimal  @db.Decimal(10, 6)
  model     String
  ts        DateTime @default(now())
  @@index([sessionId, ts])
}
```

Run: `pnpm --filter @exgraph/api exec prisma migrate dev --name slice1-chat-mvp`

---

## Tasks

### Task 1: Shared zod schemas

**Files:** `packages/shared/src/{chat,session}.schemas.ts`, `index.ts`

- [ ] **Step 1: Write `chat.schemas.ts`**

```ts
import { z } from 'zod';

export const Role = z.enum(['user', 'assistant', 'tool', 'system']);
export type Role = z.infer<typeof Role>;

export const TextContent  = z.object({ kind: z.literal('text'), text: z.string() });
export const ToolCallContent = z.object({
  kind: z.literal('toolCall'),
  toolCallId: z.string(),
  name: z.string(),
  args: z.record(z.unknown()),
});
export const ToolResultContent = z.object({
  kind: z.literal('toolResult'),
  toolCallId: z.string(),
  name: z.string(),
  result: z.unknown(),
  isError: z.boolean().default(false),
});
export const MessageContent = z.discriminatedUnion('kind', [TextContent, ToolCallContent, ToolResultContent]);
export type MessageContent = z.infer<typeof MessageContent>;

export const ChatMessage = z.object({
  id: z.string(),
  sessionId: z.string(),
  role: Role,
  agentId: z.string().nullable(),
  content: MessageContent,
  tokensIn: z.number().default(0),
  tokensOut: z.number().default(0),
  createdAt: z.string(),
});
export type ChatMessage = z.infer<typeof ChatMessage>;

export const ClientSendMessage = z.object({
  sessionId: z.string(),
  text: z.string().min(1),
});
export const WsFrame = z.discriminatedUnion('kind', [
  z.object({ kind: z.literal('token'), sessionId: z.string(), delta: z.string() }),
  z.object({ kind: z.literal('message'), message: ChatMessage }),
  z.object({ kind: z.literal('toolCall'), sessionId: z.string(), toolCallId: z.string(), name: z.string(), args: z.record(z.unknown()) }),
  z.object({ kind: z.literal('toolResult'), sessionId: z.string(), toolCallId: z.string(), name: z.string(), result: z.unknown(), isError: z.boolean() }),
  z.object({ kind: z.literal('turnDone'), sessionId: z.string() }),
  z.object({ kind: z.literal('error'), sessionId: z.string(), message: z.string() }),
]);
export type WsFrame = z.infer<typeof WsFrame>;
```

- [ ] **Step 2: Write `session.schemas.ts`**

```ts
import { z } from 'zod';
export const Mode = z.enum(['plan', 'deliver', 'debug']);
export const SessionDto = z.object({
  id: z.string(),
  topic: z.string().nullable(),
  status: z.enum(['active', 'closed']),
  currentMode: Mode,
  openedAt: z.string(),
});
export const CreateSessionDto = z.object({ topic: z.string().optional(), mode: Mode.default('plan') });
```

- [ ] **Step 3: Export + commit**

Add re-exports in `packages/shared/src/index.ts`. Run `pnpm --filter @exgraph/shared test` (existing health test still green).

```bash
git commit -m "feat(shared): chat + session zod schemas"
```

---

### Task 2: Port MCP `GraphClient` to TypeScript

**Files:** `apps/api/src/memory/graph.client.ts`, `graph.client.spec.ts`

- [ ] **Step 1: Write failing test against in-process mock proxy**

`graph.client.spec.ts`:

```ts
import { describe, it, expect, beforeAll, afterAll } from 'vitest';
import net from 'node:net';
import { GraphClient } from './graph.client.js';

let server: net.Server;
beforeAll(async () => {
  server = net.createServer((sock) => {
    sock.on('data', (buf) => {
      const lines = buf.toString().trim().split('\n');
      for (const line of lines) {
        const msg = JSON.parse(line);
        if (msg.method === 'initialize') sock.write(JSON.stringify({ jsonrpc: '2.0', id: msg.id, result: { protocolVersion: '2024-11-05' } }) + '\n');
        else if (msg.method === 'tools/list') sock.write(JSON.stringify({ jsonrpc: '2.0', id: msg.id, result: { tools: [{ name: 'save_component' }, { name: 'get_component' }] } }) + '\n');
        else if (msg.method === 'tools/call') sock.write(JSON.stringify({ jsonrpc: '2.0', id: msg.id, result: { content: [{ type: 'text', text: '{"ok":true}' }] } }) + '\n');
      }
    });
  });
  await new Promise<void>((r) => server.listen(0, r));
});
afterAll(() => server.close());

describe('GraphClient', () => {
  it('initializes and lists tools', async () => {
    const port = (server.address() as net.AddressInfo).port;
    const c = new GraphClient({ host: '127.0.0.1', port });
    await c.connect();
    const tools = await c.listTools();
    expect(tools.map((t) => t.name)).toContain('save_component');
    await c.close();
  });

  it('callTool returns parsed JSON', async () => {
    const port = (server.address() as net.AddressInfo).port;
    const c = new GraphClient({ host: '127.0.0.1', port });
    await c.connect();
    const r = await c.callTool('get_component', { name: 'x' });
    expect(r).toEqual({ ok: true });
    await c.close();
  });
});
```

- [ ] **Step 2: Port `client.js` to `graph.client.ts`**

Port `exgrpah-npm/src/client.js` line-for-line to TS. Key differences:
- Connect directly via TCP (`net.createConnection`) instead of spawning `mcp-proxy.js`. The proxy was only needed for stdio↔TCP bridge; backend can speak TCP natively.
- Strongly type `Tool`, `JsonRpcRequest`, `JsonRpcResponse`.
- Inject as Nest provider via `MemoryModule`.

Skeleton:

```ts
import { Injectable, Logger, OnModuleDestroy, OnModuleInit } from '@nestjs/common';
import { EventEmitter } from 'node:events';
import net from 'node:net';

type Tool = { name: string; description?: string; inputSchema?: unknown };
type Pending = { resolve: (v: unknown) => void; reject: (e: Error) => void; timer: NodeJS.Timeout };

@Injectable()
export class GraphClient extends EventEmitter implements OnModuleInit, OnModuleDestroy {
  private readonly logger = new Logger(GraphClient.name);
  private sock?: net.Socket;
  private buffer = '';
  private nextId = 1;
  private pending = new Map<number, Pending>();
  private tools: Tool[] | null = null;
  private closed = false;

  constructor(private opts: { host?: string; port?: number; timeoutMs?: number } = {}) { super(); }

  async onModuleInit() { await this.connect(); }
  async onModuleDestroy() { await this.close(); }

  async connect() {
    const host = this.opts.host ?? process.env.MCP_HOST ?? 'localhost';
    const port = this.opts.port ?? Number(process.env.MCP_PORT ?? 8080);
    await new Promise<void>((resolve, reject) => {
      this.sock = net.createConnection({ host, port }, resolve);
      this.sock.on('data', (b) => this.onData(b));
      this.sock.on('error', reject);
      this.sock.on('close', () => { this.closed = true; this.failAllPending('MCP closed'); });
    });
    await this.request('initialize', { protocolVersion: '2024-11-05', capabilities: { tools: {} }, clientInfo: { name: 'exgraph-web', version: '0.1.0' } });
    await this.notify('notifications/initialized', {});
  }

  async listTools(force = false): Promise<Tool[]> {
    if (this.tools && !force) return this.tools;
    const res = await this.request<{ tools: Tool[] }>('tools/list', {});
    this.tools = res.tools ?? [];
    return this.tools;
  }

  async callTool(name: string, args: Record<string, unknown> = {}): Promise<unknown> {
    const res = await this.request<{ content?: Array<{ type: string; text: string }>; isError?: boolean }>(
      'tools/call', { name, arguments: args },
    );
    if (res.isError) throw new Error(res.content?.[0]?.text ?? `tool ${name} failed`);
    const texts = (res.content ?? []).filter((c) => c.type === 'text').map((c) => c.text);
    const joined = texts.join('\n');
    try { return JSON.parse(joined); } catch { return joined; }
  }

  private request<T = unknown>(method: string, params: Record<string, unknown>): Promise<T> {
    if (this.closed) return Promise.reject(new Error('MCP closed'));
    const id = this.nextId++;
    return new Promise((resolve, reject) => {
      const timer = setTimeout(() => { this.pending.delete(id); reject(new Error(`MCP timeout: ${method}`)); }, this.opts.timeoutMs ?? 30_000);
      this.pending.set(id, { resolve: resolve as (v: unknown) => void, reject, timer });
      this.write({ jsonrpc: '2.0', id, method, params });
    });
  }

  private notify(method: string, params: Record<string, unknown>) { this.write({ jsonrpc: '2.0', method, params }); }

  private write(obj: unknown) {
    if (!this.sock || this.sock.destroyed) throw new Error('MCP socket not writable');
    this.sock.write(JSON.stringify(obj) + '\n');
  }

  private onData(chunk: Buffer) {
    this.buffer += chunk.toString('utf8');
    let idx: number;
    while ((idx = this.buffer.indexOf('\n')) >= 0) {
      const line = this.buffer.slice(0, idx).trim();
      this.buffer = this.buffer.slice(idx + 1);
      if (!line) continue;
      try {
        const msg = JSON.parse(line);
        if (msg.id !== undefined && (msg.result !== undefined || msg.error)) {
          const p = this.pending.get(msg.id);
          if (!p) continue;
          this.pending.delete(msg.id); clearTimeout(p.timer);
          if (msg.error) p.reject(new Error(msg.error.message ?? 'MCP error'));
          else p.resolve(msg.result);
        } else if (msg.method) {
          this.emit('notification', msg);
        }
      } catch (e) { this.logger.warn(`Bad MCP line: ${line.slice(0, 200)}`); }
    }
  }

  private failAllPending(reason: string) {
    for (const [, p] of this.pending) { clearTimeout(p.timer); p.reject(new Error(reason)); }
    this.pending.clear();
  }

  async close() {
    if (this.closed) return;
    this.closed = true;
    this.failAllPending('client.close');
    this.sock?.end(); this.sock?.destroy();
  }
}
```

- [ ] **Step 3: Run test → PASS**, commit `feat(api): GraphClient TS port + spec`.

---

### Task 3: StateStore + auth (dev login)

**Files:** `apps/api/src/memory/state.store.ts`, `apps/api/src/auth/*`

- [ ] **Step 1: Write `state.store.ts`** — thin Prisma wrapper:

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service.js';
import type { ChatMessage } from '@exgraph/shared';

@Injectable()
export class StateStore {
  constructor(private prisma: PrismaService) {}

  async ensureDefaultProject(): Promise<string> {
    const existing = await this.prisma.project.findFirst();
    if (existing) return existing.id;
    const created = await this.prisma.project.create({ data: { name: 'default' } });
    return created.id;
  }

  createSession(projectId: string, mode = 'plan') {
    return this.prisma.session.create({ data: { projectId, currentMode: mode } });
  }

  listSessions(projectId: string) {
    return this.prisma.session.findMany({ where: { projectId }, orderBy: { openedAt: 'desc' }, take: 50 });
  }

  loadHistory(sessionId: string, take = 100) {
    return this.prisma.message.findMany({ where: { sessionId }, orderBy: { createdAt: 'asc' }, take });
  }

  appendMessage(args: { sessionId: string; projectId: string; agentId?: string; role: string; content: unknown; tokensIn?: number; tokensOut?: number; }) {
    return this.prisma.message.create({ data: { ...args, content: args.content as never, tokensIn: args.tokensIn ?? 0, tokensOut: args.tokensOut ?? 0 } });
  }

  recordMention(sessionId: string, kind: 'component'|'decision'|'pattern', name: string) {
    return this.prisma.mention.upsert({ where: { sessionId_kind_name: { sessionId, kind, name } }, create: { sessionId, kind, name }, update: {} });
  }
}
```

- [ ] **Step 2: Dev login (hardcoded user, returns JWT)**

```ts
// apps/api/src/auth/dev-login.controller.ts
import { Body, Controller, Post } from '@nestjs/common';
import { JwtService } from './jwt.service.js';

@Controller('auth')
export class DevLoginController {
  constructor(private jwt: JwtService) {}
  @Post('dev-login')
  async login(@Body() body: { email?: string }) {
    const token = await this.jwt.sign({ sub: 'dev-user', email: body.email ?? 'dev@local', role: 'admin' });
    return { token, user: { id: 'dev-user', email: body.email ?? 'dev@local', role: 'admin' } };
  }
}
```

`jwt.service.ts` + `jwt.guard.ts` lifted from `../../dp-pack/backend/src/auth/...` — adapt to use `process.env.JWT_SECRET` (add to `.env.example`).

- [ ] **Step 3: e2e test for dev login + protected route**, commit.

---

### Task 4: Tool registry + filter + skill loader

**Files:** `apps/api/src/tools/*`, `apps/api/src/skills/*`

- [ ] **Step 1: Port `exgrpah-npm/src/tools/filter.js`** verbatim to `tool.filter.ts`. Hidden tool patterns (`agent_*`, `shell_*`, etc.) unchanged.

- [ ] **Step 2: `tool.registry.ts`** — cached `GraphClient.listTools()` w/ per-agent allowlist:

```ts
@Injectable()
export class ToolRegistry implements OnModuleInit {
  private cached: Tool[] = [];
  constructor(private graph: GraphClient) {}
  async onModuleInit() { await this.refresh(); }
  async refresh() {
    const raw = await this.graph.listTools(true);
    const { kept } = filterTools(raw);
    this.cached = kept;
  }
  list(allow?: string[]): Tool[] {
    if (!allow || !allow.length) return this.cached;
    const set = new Set(allow);
    return this.cached.filter((t) => set.has(t.name));
  }
}
```

- [ ] **Step 3: Port `skill-loader.js`** to TS as `skill.loader.ts`. Skills root resolves to `${process.cwd()}/skills` AND a copy of `exgrpah-npm/skills` baked into the api image (`apps/api/skills/`). Copy `exgrpah-npm/skills/{plan,deliver,fix,init,help,status,sync,inspect,normalize,backfill,ux,search}/SKILL.md` into `apps/api/skills/` at build time.

- [ ] **Step 4: `skill.registry.ts`** — scan + cache. Test against fixture skill dir.

- [ ] **Step 5: Commit `feat(api): tool registry + skill loader`.**

---

### Task 5: Anthropic adapter + ledger

**Files:** `apps/api/src/llm/*`

- [ ] **Step 1: `llm.adapter.ts` interface**

```ts
export type LlmTool = { name: string; description?: string; inputSchema?: unknown };

export type LlmTurnInput = {
  systemPrompt: string;
  messages: Array<{ role: 'user'|'assistant'|'tool'; content: unknown }>;
  tools: LlmTool[];
  model: string;
  maxTokens?: number;
};

export type LlmTurnStream = AsyncIterable<
  | { kind: 'token'; delta: string }
  | { kind: 'toolCall'; toolCallId: string; name: string; args: Record<string, unknown> }
  | { kind: 'done'; tokensIn: number; tokensOut: number; stopReason: string }
>;

export interface LlmAdapter {
  stream(input: LlmTurnInput): Promise<LlmTurnStream>;
}
```

- [ ] **Step 2: `providers/anthropic.ts`** — uses `@anthropic-ai/sdk` `messages.stream`, maps `content_block_delta` → token events, `tool_use` → toolCall events, `message_stop` → done event w/ usage.

- [ ] **Step 3: `ledger.service.ts`** — `record({sessionId, projectId, agentId, model, tokensIn, tokensOut})` → writes `usage_ledger`. Cost calc from a static price table (env-overridable).

- [ ] **Step 4: Unit test the adapter** against a mocked Anthropic stream. Commit.

---

### Task 6: Chat turn loop + system prompt

**Files:** `apps/api/src/chat/{chat.service.ts,system-prompt.ts}`

- [ ] **Step 1: Port `buildSystemPrompt`** (`exgrpah-npm/src/prompts.js`) to `system-prompt.ts`. Inputs: `Project`, `Session`, `Mention[]`, `Tool[]`, `Skill | null`, `SkillRegistry`. Output: string.

- [ ] **Step 2: `chat.service.ts` turn loop:**

```ts
@Injectable()
export class ChatService {
  constructor(
    private store: StateStore,
    private graph: GraphClient,
    private tools: ToolRegistry,
    private skills: SkillRegistry,
    private llm: LlmAdapter,
    private ledger: LedgerService,
  ) {}

  async *handleTurn(sessionId: string, userText: string): AsyncGenerator<WsFrame> {
    const session = await this.store.getSession(sessionId);
    if (!session) throw new Error('session not found');
    const history = await this.store.loadHistory(sessionId);
    const skill = this.skills.byMode(session.currentMode);
    const tools = this.tools.list();
    const system = buildSystemPrompt({ session, history, skill, tools });

    const userMsg = await this.store.appendMessage({ sessionId, projectId: session.projectId, role: 'user', content: { kind: 'text', text: userText } });
    yield { kind: 'message', message: toDto(userMsg) };

    let messages = toLlmHistory(history.concat(userMsg));
    let loop = 0;
    while (loop++ < 6) {
      const stream = await this.llm.stream({ systemPrompt: system, messages, tools, model: process.env.ANTHROPIC_MODEL ?? 'claude-sonnet-4-6' });
      let assistantText = '';
      const toolCalls: Array<{toolCallId:string; name:string; args:Record<string,unknown>}> = [];
      let usage = { tokensIn: 0, tokensOut: 0 };
      for await (const evt of stream) {
        if (evt.kind === 'token') { assistantText += evt.delta; yield { kind: 'token', sessionId, delta: evt.delta }; }
        else if (evt.kind === 'toolCall') { toolCalls.push(evt); yield { kind: 'toolCall', sessionId, ...evt }; }
        else if (evt.kind === 'done') usage = { tokensIn: evt.tokensIn, tokensOut: evt.tokensOut };
      }
      const asst = await this.store.appendMessage({ sessionId, projectId: session.projectId, role: 'assistant', content: { kind: 'text', text: assistantText }, tokensIn: usage.tokensIn, tokensOut: usage.tokensOut });
      yield { kind: 'message', message: toDto(asst) };
      await this.ledger.record({ sessionId, projectId: session.projectId, model: 'claude-sonnet-4-6', ...usage });

      if (!toolCalls.length) { yield { kind: 'turnDone', sessionId }; return; }

      for (const tc of toolCalls) {
        try {
          const result = await this.graph.callTool(tc.name, tc.args);
          await this.store.appendMessage({ sessionId, projectId: session.projectId, role: 'tool', content: { kind: 'toolResult', toolCallId: tc.toolCallId, name: tc.name, result, isError: false } });
          yield { kind: 'toolResult', sessionId, toolCallId: tc.toolCallId, name: tc.name, result, isError: false };
          this.recordMentions(sessionId, tc);
        } catch (e: any) {
          await this.store.appendMessage({ sessionId, projectId: session.projectId, role: 'tool', content: { kind: 'toolResult', toolCallId: tc.toolCallId, name: tc.name, result: e.message, isError: true } });
          yield { kind: 'toolResult', sessionId, toolCallId: tc.toolCallId, name: tc.name, result: e.message, isError: true };
        }
      }
      const refreshed = await this.store.loadHistory(sessionId);
      messages = toLlmHistory(refreshed);
    }
    yield { kind: 'error', sessionId, message: 'tool-call loop exceeded' };
  }

  private recordMentions(sessionId: string, tc: { name: string; args: Record<string, unknown> }) {
    const map: Record<string, 'component'|'decision'|'pattern'> = { save_component: 'component', get_component: 'component', save_decision: 'decision', get_decision: 'decision', save_pattern: 'pattern', get_pattern: 'pattern' };
    const kind = map[tc.name]; if (!kind) return;
    const name = String(tc.args?.name ?? '');
    if (name) void this.store.recordMention(sessionId, kind, name);
  }
}
```

`toLlmHistory` converts DB rows → Anthropic-style content blocks (text, tool_use, tool_result). `toDto` strips Prisma to `ChatMessage`.

- [ ] **Step 3: Unit test `toLlmHistory` mapping** w/ fixture rows. Commit.

---

### Task 7: WebSocket gateway + REST controller

**Files:** `apps/api/src/chat/{chat.gateway.ts,chat.controller.ts,chat.module.ts}`

- [ ] **Step 1: `chat.gateway.ts`** — socket.io namespace `/chat`, room per `sessionId`:

```ts
@WebSocketGateway({ namespace: '/chat', cors: { origin: true, credentials: true } })
export class ChatGateway {
  @WebSocketServer() server!: Server;
  constructor(private chat: ChatService) {}

  @SubscribeMessage('join')
  async onJoin(@MessageBody() body: { sessionId: string }, @ConnectedSocket() sock: Socket) {
    sock.join(body.sessionId);
  }

  @SubscribeMessage('send')
  async onSend(@MessageBody() raw: unknown, @ConnectedSocket() sock: Socket) {
    const { sessionId, text } = ClientSendMessage.parse(raw);
    for await (const frame of this.chat.handleTurn(sessionId, text)) {
      this.server.to(sessionId).emit('frame', frame);
    }
  }
}
```

JWT auth middleware on the namespace via `app.useWebSocketAdapter`.

- [ ] **Step 2: `chat.controller.ts`** — REST endpoints:
  - `POST /sessions` — create
  - `GET /sessions` — list
  - `GET /sessions/:id/messages` — history
  - All `JwtGuard`-protected.

- [ ] **Step 3: e2e test** in `test/chat.e2e.spec.ts` — uses a real WS client; mocks `LlmAdapter` and `GraphClient` providers. Asserts ordering: `message(user) → token×N → toolCall → toolResult → token×N → message(assistant) → turnDone`.

- [ ] **Step 4: Commit.**

---

### Task 8: Frontend — WS client + chat UI

**Files:** `apps/web/src/{lib/ws-client.ts,lib/api-client.ts,hooks/useWsChat.ts,app/chat/...,components/chat/*}`

- [ ] **Step 1: shadcn install**

```
pnpm --filter @exgraph/web exec npx shadcn@latest add button input card scroll-area sheet
```

- [ ] **Step 2: `ws-client.ts`** — socket.io client w/ JWT in `auth` payload, reconnect, typed `emit('join'|'send', ...)` and `on('frame', cb)`.

- [ ] **Step 3: `useWsChat.ts`** — React hook:

```ts
export function useWsChat(sessionId: string) {
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [streaming, setStreaming] = useState('');
  const sockRef = useRef<Socket>();
  useEffect(() => {
    const s = wsConnect();
    sockRef.current = s;
    s.emit('join', { sessionId });
    s.on('frame', (frame: WsFrame) => {
      if (frame.kind === 'token') setStreaming((s) => s + frame.delta);
      else if (frame.kind === 'message') {
        setMessages((m) => [...m, frame.message]);
        if (frame.message.role === 'assistant') setStreaming('');
      }
      else if (frame.kind === 'toolCall' || frame.kind === 'toolResult') {
        setMessages((m) => [...m, /* synthetic display msg */]);
      }
    });
    return () => { s.disconnect(); };
  }, [sessionId]);
  const send = (text: string) => sockRef.current?.emit('send', { sessionId, text });
  return { messages, streaming, send };
}
```

- [ ] **Step 4: UI components** — `MessageList`, `Message`, `ToolCallCard`, `ChatInput`, `SessionSidebar`. Markdown via `react-markdown` w/ `shiki` code blocks. Tool-call cards collapsible, show args + result JSON.

- [ ] **Step 5: Pages**
  - `(auth)/login/page.tsx` — POST `/auth/dev-login`, store token in cookie.
  - `chat/page.tsx` — server component: redirect to latest session or create new.
  - `chat/[sessionId]/page.tsx` — three-pane layout (sidebar, stream, right-panel placeholder).

- [ ] **Step 6: Playwright e2e**: login → create session → send "Show stack" → assert tool-call card `list_stack` appears → assert assistant message renders. Mock anthropic via env var pointing to a stub server in CI; locally requires `ANTHROPIC_API_KEY`.

- [ ] **Step 7: Commit `feat(web): chat MVP wired to api over WS`.**

---

## Demo (slice 1 acceptance)

1. `docker compose up -d`, browser → `/login` → dev login.
2. Sidebar empty → click "New session" → redirect to `/chat/<id>`.
3. Type "list components" → tool call streams in card → assistant reply streams.
4. Reload page → history hydrates from DB.
5. `pnpm test` green at all package levels.
6. Tag `slice-1-chat-mvp`, merge.

**Next:** invoke `superpowers:writing-plans` with Slice 2 outline (already detailed below in `2026-05-28-exgraph-web-slice2.md`) — or skip planning and execute directly from that doc since it's already TDD-actionable.

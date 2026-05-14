# exgraph-web Slice 4 — Agent Registry CRUD + Policies + OpenAI + Real Auth

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** UI to create/edit/delete agents and policies, swap an agent's model in a dropdown, see token+cost ledger per agent and per session, and ship a second LLM provider (OpenAI). Replace dev-login with real Auth.js credentials provider + bcrypt-hashed user table.

**Architecture:** Add `OpenAiProvider` behind same `LlmAdapter` interface. `AgentRunner` picks provider by `agent.model` prefix (`claude-*` → Anthropic, `gpt-*`/`o*` → OpenAI). Move JWT secret + user table into Postgres; Auth.js (NextAuth) credentials provider lives in `apps/web`, NestJS verifies the same JWT.

**Tech additions:** `openai`, `next-auth@5`, `bcrypt`.

---

## File map

**Create — backend:**
- `apps/api/src/llm/providers/openai.ts`
- `apps/api/src/llm/providers/openai.spec.ts`
- `apps/api/src/llm/provider.resolver.ts`
- `apps/api/src/agents/agent.controller.ts`
- `apps/api/src/agents/policy.controller.ts`
- `apps/api/src/agents/agent.dto.ts`
- `apps/api/src/auth/users.service.ts`
- `apps/api/src/auth/users.controller.ts`             # admin bootstrap only
- `apps/api/src/auth/auth.controller.ts`              # POST /auth/login replaces /auth/dev-login

**Modify:**
- `apps/api/src/agents/agent.runner.ts` — inject `ProviderResolver`
- `apps/api/src/auth/jwt.guard.ts` — verify against real `User` row
- delete: `apps/api/src/auth/dev-login.controller.ts`

**Create — shared:**
- `packages/shared/src/auth.schemas.ts`

**Create — frontend:**
- `apps/web/src/app/agents/page.tsx`
- `apps/web/src/app/agents/[id]/page.tsx`
- `apps/web/src/app/agents/new/page.tsx`
- `apps/web/src/app/settings/page.tsx`
- `apps/web/src/app/settings/policies/page.tsx`
- `apps/web/src/components/agents/AgentCard.tsx`
- `apps/web/src/components/agents/AgentForm.tsx`
- `apps/web/src/components/agents/ToolAllowList.tsx`
- `apps/web/src/components/agents/PolicyForm.tsx`
- `apps/web/src/components/agents/LedgerTable.tsx`
- `apps/web/src/app/api/auth/[...nextauth]/route.ts`
- `apps/web/src/lib/auth.ts`
- `apps/web/middleware.ts`
- `apps/web/tests/agents.spec.ts`

---

## Prisma migration `slice4-auth-and-policies-full`

```prisma
model User {
  id           String   @id @default(uuid())
  email        String   @unique
  passwordHash String
  role         String   @default("admin")           // admin | dev | viewer  (roles enforced slice 9)
  createdAt    DateTime @default(now())
}

model Policy {                                       // already exists slice 3, ensure these columns:
  budgetTokens   Int?
  budgetCostUsd  Decimal? @db.Decimal(10,4)
  escalateModel  String?
  retries        Int @default(2)
  backoffMs      Int @default(2000)
}
```

Run: `pnpm --filter @exgraph/api exec prisma migrate dev --name slice4-auth-and-policies`.

Seed first admin via env: on boot, if `User.count() === 0`, create user from `ADMIN_EMAIL` + `ADMIN_PASSWORD_HASH` (operator pre-hashes w/ bcrypt offline).

---

## Tasks

### Task 1: OpenAI provider

`apps/api/src/llm/providers/openai.ts`:

```ts
import OpenAI from 'openai';
import type { LlmAdapter, LlmTurnInput, LlmTurnStream } from '../llm.adapter.js';

@Injectable()
export class OpenAiProvider implements LlmAdapter {
  private client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
  async stream(input: LlmTurnInput): Promise<LlmTurnStream> {
    const tools = input.tools.map((t) => ({ type: 'function' as const, function: { name: t.name, description: t.description ?? '', parameters: t.inputSchema ?? { type: 'object', properties: {} } } }));
    const stream = await this.client.chat.completions.create({
      model: input.model, stream: true,
      messages: [{ role: 'system', content: input.systemPrompt }, ...mapMessages(input.messages)],
      tools, tool_choice: 'auto',
    });
    return mapOpenAiStream(stream);
  }
}
```

`mapOpenAiStream` (helper) converts `delta.content` → `{kind:'token'}`, `delta.tool_calls` accumulation → `{kind:'toolCall'}`, final chunk's `usage` → `{kind:'done'}`. Provider-specific message mapping handles `tool_result` rows.

- [ ] **Spec:** record a fixture stream from OpenAI (or stub), assert mapper output. Commit.

---

### Task 2: Provider resolver

`apps/api/src/llm/provider.resolver.ts`:

```ts
@Injectable()
export class ProviderResolver {
  constructor(private anth: AnthropicProvider, private oai: OpenAiProvider) {}
  resolve(model: string): LlmAdapter {
    if (/^(claude|anthropic)/i.test(model)) return this.anth;
    if (/^(gpt|o[0-9])/i.test(model))       return this.oai;
    throw new Error(`No provider for model: ${model}`);
  }
}
```

Update `AgentRunner` to call `this.providers.resolve(agent.model).stream(...)` instead of injecting a single adapter.

- [ ] **Spec:** resolves both prefixes, throws for unknown. Commit.

---

### Task 3: Agent CRUD endpoints

`apps/api/src/agents/agent.dto.ts`:

```ts
export const CreateAgentDto = z.object({
  role: AgentRole, name: z.string().min(1).max(64),
  model: z.string().min(1),
  systemPrompt: z.string().min(1),
  toolsAllow: z.array(z.string()).default([]),
  policyId: z.string().nullable().default(null),
});
export const UpdateAgentDto = CreateAgentDto.partial();
```

`apps/api/src/agents/agent.controller.ts`:

```ts
@Controller('agents')
@UseGuards(JwtGuard)
export class AgentController {
  constructor(private prisma: PrismaService, private resolver: ProviderResolver) {}
  @Get() list(@Req() req: AuthedReq)   { return this.prisma.agent.findMany({ where: { projectId: req.user.projectId } }); }
  @Get(':id') get(@Param('id') id: string) { return this.prisma.agent.findUniqueOrThrow({ where: { id }, include: { policy: true } }); }
  @Post() create(@Req() req: AuthedReq, @Body() body: unknown) {
    const dto = CreateAgentDto.parse(body); this.resolver.resolve(dto.model); /* validate */
    return this.prisma.agent.create({ data: { ...dto, projectId: req.user.projectId } });
  }
  @Patch(':id') update(@Param('id') id: string, @Body() body: unknown) {
    const dto = UpdateAgentDto.parse(body); if (dto.model) this.resolver.resolve(dto.model);
    return this.prisma.agent.update({ where: { id }, data: dto });
  }
  @Delete(':id') del(@Param('id') id: string) { return this.prisma.agent.delete({ where: { id } }); }
}
```

`policy.controller.ts` analogous for `/policies`.

- [ ] **e2e:** CRUD round-trip, unknown model rejected. Commit.

---

### Task 4: Real auth — User table + Auth.js + Nest JWT verify

Backend `apps/api/src/auth/users.service.ts`:

```ts
@Injectable()
export class UsersService {
  constructor(private prisma: PrismaService) {}
  findByEmail(email: string) { return this.prisma.user.findUnique({ where: { email } }); }
  async verify(email: string, password: string) {
    const u = await this.findByEmail(email); if (!u) return null;
    const ok = await bcrypt.compare(password, u.passwordHash); return ok ? u : null;
  }
}
```

`auth.controller.ts`:

```ts
@Controller('auth')
export class AuthController {
  constructor(private users: UsersService, private jwt: JwtService) {}
  @Post('login') async login(@Body() body: { email: string; password: string }) {
    const u = await this.users.verify(body.email, body.password);
    if (!u) throw new UnauthorizedException();
    const token = await this.jwt.sign({ sub: u.id, email: u.email, role: u.role });
    return { token, user: { id: u.id, email: u.email, role: u.role } };
  }
}
```

`jwt.guard.ts` updated: verify signature w/ `JWT_SECRET`, ensure `sub` row still exists.

Boot-time admin seeder reads `ADMIN_EMAIL` + `ADMIN_PASSWORD_HASH` env.

Frontend Auth.js:

`apps/web/src/lib/auth.ts`:

```ts
import NextAuth, { type NextAuthConfig } from 'next-auth';
import Credentials from 'next-auth/providers/credentials';

export const authConfig: NextAuthConfig = {
  providers: [Credentials({
    credentials: { email: {}, password: {} },
    async authorize(creds) {
      const r = await fetch(`${process.env.API_INTERNAL_URL}/auth/login`, { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify(creds) });
      if (!r.ok) return null;
      const data = await r.json();
      return { id: data.user.id, email: data.user.email, role: data.user.role, apiToken: data.token } as any;
    },
  })],
  callbacks: {
    async jwt({ token, user }) { if (user) (token as any).apiToken = (user as any).apiToken; return token; },
    async session({ session, token }) { (session as any).apiToken = (token as any).apiToken; return session; },
  },
  pages: { signIn: '/login' },
};
export const { handlers, signIn, signOut, auth } = NextAuth(authConfig);
```

`app/api/auth/[...nextauth]/route.ts`:

```ts
export { GET, POST } from '@/lib/auth';
```

`middleware.ts` — protect everything except `/login`:

```ts
import { auth } from '@/lib/auth';
export default auth((req) => { if (!req.auth && req.nextUrl.pathname !== '/login') return Response.redirect(new URL('/login', req.url)); });
export const config = { matcher: ['/((?!_next|favicon.ico|api/auth).*)'] };
```

`ws-client.ts` (slice 1) now reads `session.apiToken` and sends via `auth: { token }`.

- [ ] **e2e:** seeded admin can log in via UI, hit protected page; bad password → 401. Commit.

---

### Task 5: Settings + agents UI

```
pnpm --filter @exgraph/web exec npx shadcn@latest add form select textarea dropdown-menu dialog separator
```

- [ ] `agents/page.tsx` — table of agents (name, role, model, policy, last-used). Row click → detail.
- [ ] `agents/[id]/page.tsx` — `AgentForm` w/ react-hook-form + zodResolver(`UpdateAgentDto`). `ToolAllowList` shows live `/tools` list from MCP w/ checkboxes. `LedgerTable` shows last 50 ledger rows for the agent.
- [ ] `agents/new/page.tsx` — same form, blank.
- [ ] `settings/page.tsx` — env: which provider keys are present (no values, just `✓`/`✗`). MCP host/port. Default policy.
- [ ] `settings/policies/page.tsx` — `PolicyForm` table + edit.
- [ ] Playwright: open `/agents/<plannerId>`, change model from `claude-sonnet-4-6` → `claude-opus-4-7`, save, re-run a goal in chat, open `/agents/<plannerId>` and assert latest ledger row shows new model.

Commit `feat(web): agents + policies CRUD UI`.

---

### Task 6: Wire ledger view to chat page

- [ ] Right panel of chat session adds a "Cost" tab: total tokens + cost for the session + per-agent breakdown. Polls `/sessions/:id/ledger` every 5s.
- [ ] Backend: `chat.controller.ts` adds `GET /sessions/:id/ledger`. Commit.

---

## Demo (slice 4 acceptance)

1. Operator pre-hashes a password, sets `ADMIN_EMAIL` + `ADMIN_PASSWORD_HASH` in `.env`, `docker compose up -d`.
2. `/login` → real Auth.js credentials → redirect to chat.
3. Navigate `/agents`, click planner, change model to `gpt-4.1` (or any OpenAI model), save.
4. New chat session, `/run save a component called WidgetB`.
5. Cost tab shows planner row using OpenAI model + tokens; coder still Anthropic.
6. Tag `slice-4-agents-and-auth`.

# exgraph-web Slice 0 — Skeleton Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up the monorepo skeleton — pnpm + turborepo workspace, NestJS API scaffold, Next.js 15 web scaffold, shared zod package, docker-compose with postgres/redis/neo4j/mcp, Prisma migration bootstrap — such that `docker compose up` followed by opening `http://localhost:3000` shows three health badges: `API ok`, `DB ok`, `MCP ok`.

**Architecture:** Single repo, pnpm workspaces with `apps/api`, `apps/web`, `packages/shared`. NestJS exposes `GET /health` that pings Prisma and MCP. Next.js dashboard route renders three badges polling `/api/health` (which proxies to NestJS). Neo4j and MCP images come from the existing `expert_graph_beta` project — copied into `infra/`, not rebuilt.

**Tech Stack:**
- pnpm 9, Node 20, TypeScript 5.4+
- NestJS 10, Prisma 5, Postgres 16
- Next.js 15 (App Router), React 19, Tailwind 3, shadcn/ui
- BullMQ + ioredis (installed but not wired in slice 0)
- vitest, supertest, Playwright (installed; one smoke test each)
- Docker Compose v2

**Reference projects:**
- `../exgrpah-npm/mcp-proxy.js` — port the MCP TCP-proxy concept later; in slice 0 the API connects to MCP directly via the docker-compose network
- `../../expert_graph_beta/docker-compose.yml` — source for `neo4j` and `mcp` service definitions
- `../../dp-pack/backend/src/common/{logger.ts,exception-filter.ts,zod.pipe.ts}` — copy in slice 0 to lock in shared conventions

---

## File map

**Create:**
- `package.json` — root, private, workspaces
- `pnpm-workspace.yaml`
- `turbo.json`
- `.gitignore`
- `.env.example`
- `.nvmrc` (`20`)
- `docker-compose.yml`
- `infra/mcp/Dockerfile` (copy from `expert_graph_beta`)
- `infra/mcp/server.js` (copy)
- `infra/neo4j/init.cypher` (copy)
- `packages/shared/package.json`
- `packages/shared/tsconfig.json`
- `packages/shared/src/index.ts`
- `packages/shared/src/health.schemas.ts`
- `packages/shared/vitest.config.ts`
- `packages/shared/src/health.schemas.test.ts`
- `apps/api/package.json`
- `apps/api/tsconfig.json`
- `apps/api/tsconfig.build.json`
- `apps/api/nest-cli.json`
- `apps/api/Dockerfile`
- `apps/api/.env.example`
- `apps/api/prisma/schema.prisma`
- `apps/api/src/main.ts`
- `apps/api/src/app.module.ts`
- `apps/api/src/common/logger.ts` (from dp-pack)
- `apps/api/src/common/exception-filter.ts` (from dp-pack)
- `apps/api/src/common/zod.pipe.ts` (from dp-pack)
- `apps/api/src/health/health.module.ts`
- `apps/api/src/health/health.controller.ts`
- `apps/api/src/health/health.service.ts`
- `apps/api/src/health/mcp-probe.ts`
- `apps/api/src/prisma/prisma.module.ts`
- `apps/api/src/prisma/prisma.service.ts`
- `apps/api/test/health.e2e.spec.ts`
- `apps/api/vitest.config.ts`
- `apps/web/package.json`
- `apps/web/tsconfig.json`
- `apps/web/next.config.mjs`
- `apps/web/tailwind.config.ts`
- `apps/web/postcss.config.js`
- `apps/web/components.json`
- `apps/web/Dockerfile`
- `apps/web/.env.example`
- `apps/web/src/app/layout.tsx`
- `apps/web/src/app/page.tsx`
- `apps/web/src/app/globals.css`
- `apps/web/src/app/api/health/route.ts`
- `apps/web/src/components/health-badge.tsx`
- `apps/web/src/components/ui/badge.tsx` (shadcn)
- `apps/web/src/lib/cn.ts`
- `apps/web/tests/health.spec.ts` (Playwright)
- `apps/web/playwright.config.ts`
- `.github/workflows/ci.yml`

---

## Tasks

### Task 1: Initialize monorepo root

**Files:**
- Create: `package.json`
- Create: `pnpm-workspace.yaml`
- Create: `turbo.json`
- Create: `.gitignore`
- Create: `.nvmrc`
- Create: `.env.example`

- [ ] **Step 1: Write `pnpm-workspace.yaml`**

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

- [ ] **Step 2: Write root `package.json`**

```json
{
  "name": "exgraph-web",
  "private": true,
  "packageManager": "pnpm@9.12.0",
  "engines": { "node": ">=20" },
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev --parallel",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "typecheck": "turbo run typecheck"
  },
  "devDependencies": {
    "turbo": "^2.0.6",
    "typescript": "^5.4.5"
  }
}
```

- [ ] **Step 3: Write `turbo.json`**

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**", ".next/**"] },
    "dev": { "cache": false, "persistent": true },
    "lint": {},
    "test": { "dependsOn": ["^build"] },
    "typecheck": { "dependsOn": ["^build"] }
  }
}
```

- [ ] **Step 4: Write `.gitignore`**

```
node_modules
dist
.next
.turbo
*.log
.env
.env.local
coverage
test-results
playwright-report
prisma/dev.db
```

- [ ] **Step 5: Write `.nvmrc`**

```
20
```

- [ ] **Step 6: Write `.env.example`**

```
POSTGRES_USER=exgraph
POSTGRES_PASSWORD=exgraph
POSTGRES_DB=exgraph
DATABASE_URL=postgresql://exgraph:exgraph@localhost:5432/exgraph

REDIS_URL=redis://localhost:6379

NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=neo4j-dev-pass

MCP_HOST=localhost
MCP_PORT=8080

API_PORT=3001
WEB_PORT=3000
ANTHROPIC_API_KEY=
```

- [ ] **Step 7: Install root deps**

Run: `pnpm install`
Expected: lockfile created, no apps yet so warns about empty workspaces — fine.

- [ ] **Step 8: Commit**

```bash
git add package.json pnpm-workspace.yaml turbo.json .gitignore .nvmrc .env.example pnpm-lock.yaml
git commit -m "chore: init pnpm + turborepo monorepo skeleton"
```

---

### Task 2: Shared package with first zod schema and passing test

**Files:**
- Create: `packages/shared/package.json`
- Create: `packages/shared/tsconfig.json`
- Create: `packages/shared/src/index.ts`
- Create: `packages/shared/src/health.schemas.ts`
- Create: `packages/shared/src/health.schemas.test.ts`
- Create: `packages/shared/vitest.config.ts`

- [ ] **Step 1: Write `packages/shared/package.json`**

```json
{
  "name": "@exgraph/shared",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "main": "./src/index.ts",
  "types": "./src/index.ts",
  "exports": { ".": "./src/index.ts" },
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "lint": "echo \"no lint\""
  },
  "dependencies": {
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "typescript": "^5.4.5",
    "vitest": "^2.0.0"
  }
}
```

- [ ] **Step 2: Write `packages/shared/tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "declaration": true,
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*"]
}
```

- [ ] **Step 3: Write the failing test FIRST**

`packages/shared/src/health.schemas.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { HealthStatus } from './health.schemas.js';

describe('HealthStatus', () => {
  it('parses a valid status', () => {
    const parsed = HealthStatus.parse({
      api: 'ok',
      db: 'ok',
      mcp: 'ok',
      checkedAt: '2026-05-14T00:00:00.000Z',
    });
    expect(parsed.api).toBe('ok');
  });

  it('rejects unknown component', () => {
    expect(() => HealthStatus.parse({ api: 'ok', db: 'ok', mcp: 'wat', checkedAt: '' })).toThrow();
  });
});
```

- [ ] **Step 4: Write `vitest.config.ts`**

```ts
import { defineConfig } from 'vitest/config';
export default defineConfig({ test: { environment: 'node' } });
```

- [ ] **Step 5: Install and run test to verify it fails**

Run from repo root:
```
pnpm install
pnpm --filter @exgraph/shared test
```
Expected: FAIL — `Cannot find module './health.schemas.js'`.

- [ ] **Step 6: Write minimal implementation**

`packages/shared/src/health.schemas.ts`:

```ts
import { z } from 'zod';

export const HealthComponent = z.enum(['ok', 'degraded', 'down']);
export type HealthComponent = z.infer<typeof HealthComponent>;

export const HealthStatus = z.object({
  api: HealthComponent,
  db: HealthComponent,
  mcp: HealthComponent,
  checkedAt: z.string(),
});
export type HealthStatus = z.infer<typeof HealthStatus>;
```

`packages/shared/src/index.ts`:

```ts
export * from './health.schemas.js';
```

- [ ] **Step 7: Run test to verify it passes**

Run: `pnpm --filter @exgraph/shared test`
Expected: PASS — 2/2.

- [ ] **Step 8: Commit**

```bash
git add packages/shared pnpm-lock.yaml
git commit -m "feat(shared): zod HealthStatus schema with vitest"
```

---

### Task 3: NestJS API scaffold + Prisma + health endpoint (DB part)

**Files:**
- Create: `apps/api/package.json`
- Create: `apps/api/tsconfig.json`
- Create: `apps/api/tsconfig.build.json`
- Create: `apps/api/nest-cli.json`
- Create: `apps/api/.env.example`
- Create: `apps/api/prisma/schema.prisma`
- Create: `apps/api/src/main.ts`
- Create: `apps/api/src/app.module.ts`
- Create: `apps/api/src/prisma/prisma.service.ts`
- Create: `apps/api/src/prisma/prisma.module.ts`
- Create: `apps/api/src/health/health.module.ts`
- Create: `apps/api/src/health/health.controller.ts`
- Create: `apps/api/src/health/health.service.ts`
- Create: `apps/api/test/health.e2e.spec.ts`
- Create: `apps/api/vitest.config.ts`

- [ ] **Step 1: Write `apps/api/package.json`**

```json
{
  "name": "@exgraph/api",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "build": "nest build",
    "dev": "nest start --watch",
    "start": "node dist/main.js",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev",
    "prisma:deploy": "prisma migrate deploy",
    "test": "vitest run",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "lint": "echo \"no lint\""
  },
  "dependencies": {
    "@exgraph/shared": "workspace:*",
    "@nestjs/common": "^10.3.0",
    "@nestjs/core": "^10.3.0",
    "@nestjs/platform-express": "^10.3.0",
    "@prisma/client": "^5.18.0",
    "reflect-metadata": "^0.2.0",
    "rxjs": "^7.8.1",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@nestjs/cli": "^10.3.0",
    "@nestjs/testing": "^10.3.0",
    "@types/node": "^20.12.0",
    "@types/supertest": "^6.0.2",
    "prisma": "^5.18.0",
    "supertest": "^7.0.0",
    "ts-node": "^10.9.2",
    "typescript": "^5.4.5",
    "vitest": "^2.0.0"
  }
}
```

- [ ] **Step 2: Write `tsconfig.json` and `tsconfig.build.json`**

`apps/api/tsconfig.json`:

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "ES2022",
    "moduleResolution": "node",
    "esModuleInterop": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "strict": true,
    "skipLibCheck": true,
    "outDir": "./dist",
    "baseUrl": "./",
    "incremental": true
  },
  "include": ["src/**/*", "test/**/*"]
}
```

`apps/api/tsconfig.build.json`:

```json
{
  "extends": "./tsconfig.json",
  "exclude": ["node_modules", "test", "dist", "**/*.spec.ts"]
}
```

- [ ] **Step 3: Write `nest-cli.json`**

```json
{
  "$schema": "https://json.schemastore.org/nest-cli",
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "tsConfigPath": "tsconfig.build.json"
  }
}
```

- [ ] **Step 4: Write `prisma/schema.prisma` (minimal, just to validate Prisma is wired)**

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model HealthPing {
  id        Int      @id @default(autoincrement())
  createdAt DateTime @default(now())
}
```

- [ ] **Step 5: Write Prisma service module**

`apps/api/src/prisma/prisma.service.ts`:

```ts
import { Injectable, OnModuleDestroy, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() { await this.$connect(); }
  async onModuleDestroy() { await this.$disconnect(); }
}
```

`apps/api/src/prisma/prisma.module.ts`:

```ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service.js';

@Global()
@Module({ providers: [PrismaService], exports: [PrismaService] })
export class PrismaModule {}
```

- [ ] **Step 6: Write the failing e2e test FIRST**

`apps/api/test/health.e2e.spec.ts`:

```ts
import { Test } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import request from 'supertest';
import { afterAll, beforeAll, describe, expect, it, vi } from 'vitest';
import { AppModule } from '../src/app.module.js';
import { McpProbe } from '../src/health/mcp-probe.js';

describe('GET /health', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({ imports: [AppModule] })
      .overrideProvider(McpProbe)
      .useValue({ ping: vi.fn().mockResolvedValue(true) })
      .compile();
    app = moduleRef.createNestApplication();
    await app.init();
  });

  afterAll(async () => { await app.close(); });

  it('returns ok for all three components', async () => {
    const res = await request(app.getHttpServer()).get('/health').expect(200);
    expect(res.body.api).toBe('ok');
    expect(res.body.db).toBe('ok');
    expect(res.body.mcp).toBe('ok');
    expect(typeof res.body.checkedAt).toBe('string');
  });
});
```

`apps/api/vitest.config.ts`:

```ts
import { defineConfig } from 'vitest/config';
export default defineConfig({
  test: {
    environment: 'node',
    setupFiles: [],
    testTimeout: 20_000,
  },
});
```

- [ ] **Step 7: Run e2e to verify it fails**

Set DATABASE_URL to point at local docker postgres (see Task 6 to start it) or skip DB part for now by setting it to an unused valid URL — the test will fail at module load because `AppModule` and `McpProbe` don't exist yet.

Run: `pnpm --filter @exgraph/api test`
Expected: FAIL — cannot find `../src/app.module.js` or `../src/health/mcp-probe.js`.

- [ ] **Step 8: Implement the health controller + service**

`apps/api/src/health/mcp-probe.ts`:

```ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class McpProbe {
  async ping(): Promise<boolean> {
    const host = process.env.MCP_HOST ?? 'localhost';
    const port = Number(process.env.MCP_PORT ?? 8080);
    return new Promise((resolve) => {
      import('node:net').then(({ createConnection }) => {
        const socket = createConnection({ host, port, timeout: 1500 }, () => {
          socket.end();
          resolve(true);
        });
        socket.on('error', () => resolve(false));
        socket.on('timeout', () => { socket.destroy(); resolve(false); });
      });
    });
  }
}
```

`apps/api/src/health/health.service.ts`:

```ts
import { Injectable } from '@nestjs/common';
import { HealthStatus } from '@exgraph/shared';
import { PrismaService } from '../prisma/prisma.service.js';
import { McpProbe } from './mcp-probe.js';

@Injectable()
export class HealthService {
  constructor(private readonly prisma: PrismaService, private readonly mcp: McpProbe) {}

  async check(): Promise<HealthStatus> {
    const [dbOk, mcpOk] = await Promise.all([this.pingDb(), this.mcp.ping()]);
    return {
      api: 'ok',
      db: dbOk ? 'ok' : 'down',
      mcp: mcpOk ? 'ok' : 'down',
      checkedAt: new Date().toISOString(),
    };
  }

  private async pingDb(): Promise<boolean> {
    try {
      await this.prisma.$queryRaw`SELECT 1`;
      return true;
    } catch {
      return false;
    }
  }
}
```

`apps/api/src/health/health.controller.ts`:

```ts
import { Controller, Get } from '@nestjs/common';
import { HealthService } from './health.service.js';

@Controller('health')
export class HealthController {
  constructor(private readonly health: HealthService) {}

  @Get()
  check() {
    return this.health.check();
  }
}
```

`apps/api/src/health/health.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { HealthController } from './health.controller.js';
import { HealthService } from './health.service.js';
import { McpProbe } from './mcp-probe.js';

@Module({ controllers: [HealthController], providers: [HealthService, McpProbe] })
export class HealthModule {}
```

- [ ] **Step 9: Wire `app.module.ts` and `main.ts`**

`apps/api/src/app.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { PrismaModule } from './prisma/prisma.module.js';
import { HealthModule } from './health/health.module.js';

@Module({ imports: [PrismaModule, HealthModule] })
export class AppModule {}
```

`apps/api/src/main.ts`:

```ts
import 'reflect-metadata';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module.js';

async function bootstrap() {
  const app = await NestFactory.create(AppModule, { cors: true });
  const port = Number(process.env.API_PORT ?? 3001);
  await app.listen(port);
  // eslint-disable-next-line no-console
  console.log(`api listening on :${port}`);
}
bootstrap();
```

- [ ] **Step 10: Generate Prisma client and run the e2e**

Start Postgres locally via the compose file from Task 6 (or pre-existing docker pg). Then:

```
pnpm --filter @exgraph/api exec prisma generate
pnpm --filter @exgraph/api exec prisma migrate dev --name init
pnpm --filter @exgraph/api test
```

Expected: e2e PASS — body has `api=ok`, `db=ok`, `mcp=ok` (mcp is mocked in the test).

- [ ] **Step 11: Commit**

```bash
git add apps/api pnpm-lock.yaml
git commit -m "feat(api): NestJS scaffold + Prisma + GET /health"
```

---

### Task 4: Copy infra modules from dp-pack (logger, exception filter, zod pipe)

**Files:**
- Create: `apps/api/src/common/logger.ts`
- Create: `apps/api/src/common/exception-filter.ts`
- Create: `apps/api/src/common/zod.pipe.ts`
- Modify: `apps/api/src/main.ts` to register filter + log

- [ ] **Step 1: Copy `logger.ts` verbatim from `../../dp-pack/backend/src/common/logger.ts`**

Read source, paste into `apps/api/src/common/logger.ts`. Adjust any project-specific import paths to relative `./*`.

- [ ] **Step 2: Copy `exception-filter.ts` verbatim from `../../dp-pack/backend/src/common/exception-filter.ts`**

Same — paste, fix imports.

- [ ] **Step 3: Copy `zod.pipe.ts` verbatim from `../../dp-pack/backend/src/common/zod.pipe.ts`**

Same.

- [ ] **Step 4: Register in `main.ts`**

```ts
import 'reflect-metadata';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module.js';
import { AllExceptionsFilter } from './common/exception-filter.js';
import { appLogger } from './common/logger.js';

async function bootstrap() {
  const app = await NestFactory.create(AppModule, { cors: true, logger: appLogger });
  app.useGlobalFilters(new AllExceptionsFilter());
  const port = Number(process.env.API_PORT ?? 3001);
  await app.listen(port);
  appLogger.log(`api listening on :${port}`);
}
bootstrap();
```

- [ ] **Step 5: Run existing tests to confirm no regression**

Run: `pnpm --filter @exgraph/api test`
Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add apps/api/src
git commit -m "chore(api): copy logger/exception-filter/zod-pipe from dp-pack"
```

---

### Task 5: Next.js scaffold + health page

**Files:**
- Create: `apps/web/package.json`
- Create: `apps/web/tsconfig.json`
- Create: `apps/web/next.config.mjs`
- Create: `apps/web/tailwind.config.ts`
- Create: `apps/web/postcss.config.js`
- Create: `apps/web/components.json`
- Create: `apps/web/src/app/layout.tsx`
- Create: `apps/web/src/app/page.tsx`
- Create: `apps/web/src/app/globals.css`
- Create: `apps/web/src/app/api/health/route.ts`
- Create: `apps/web/src/components/health-badge.tsx`
- Create: `apps/web/src/components/ui/badge.tsx`
- Create: `apps/web/src/lib/cn.ts`
- Create: `apps/web/playwright.config.ts`
- Create: `apps/web/tests/health.spec.ts`

- [ ] **Step 1: Write `apps/web/package.json`**

```json
{
  "name": "@exgraph/web",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev -p 3000",
    "build": "next build",
    "start": "next start -p 3000",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "test": "playwright test"
  },
  "dependencies": {
    "@exgraph/shared": "workspace:*",
    "clsx": "^2.1.0",
    "next": "15.0.0",
    "react": "19.0.0",
    "react-dom": "19.0.0",
    "tailwind-merge": "^2.5.0",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@playwright/test": "^1.46.0",
    "@types/node": "^20.12.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "tailwindcss": "^3.4.0",
    "typescript": "^5.4.5"
  }
}
```

- [ ] **Step 2: Write `tsconfig.json`, `next.config.mjs`, Tailwind configs**

`apps/web/tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": false,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["next-env.d.ts", "src/**/*", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

`apps/web/next.config.mjs`:

```js
const nextConfig = {
  reactStrictMode: true,
  transpilePackages: ['@exgraph/shared'],
};
export default nextConfig;
```

`apps/web/tailwind.config.ts`:

```ts
import type { Config } from 'tailwindcss';
const config: Config = {
  content: ['./src/**/*.{ts,tsx}'],
  theme: { extend: {} },
  plugins: [],
};
export default config;
```

`apps/web/postcss.config.js`:

```js
module.exports = { plugins: { tailwindcss: {}, autoprefixer: {} } };
```

`apps/web/components.json`:

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "src/app/globals.css",
    "baseColor": "slate",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/cn"
  }
}
```

- [ ] **Step 3: Write app shell + global CSS**

`apps/web/src/app/globals.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

`apps/web/src/app/layout.tsx`:

```tsx
import './globals.css';
export const metadata = { title: 'exgraph-web' };
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body className="min-h-screen bg-slate-50 text-slate-900">{children}</body>
    </html>
  );
}
```

`apps/web/src/lib/cn.ts`:

```ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';
export function cn(...inputs: ClassValue[]) { return twMerge(clsx(inputs)); }
```

`apps/web/src/components/ui/badge.tsx`:

```tsx
import { cn } from '@/lib/cn';
export function Badge({ variant = 'ok', children }: { variant?: 'ok' | 'down'; children: React.ReactNode }) {
  return (
    <span className={cn('inline-block rounded-full px-3 py-1 text-sm font-medium',
      variant === 'ok' ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800')}>
      {children}
    </span>
  );
}
```

- [ ] **Step 4: Implement health proxy route**

`apps/web/src/app/api/health/route.ts`:

```ts
import { NextResponse } from 'next/server';
import { HealthStatus } from '@exgraph/shared';

const API_BASE = process.env.API_INTERNAL_URL ?? 'http://localhost:3001';

export async function GET() {
  try {
    const r = await fetch(`${API_BASE}/health`, { cache: 'no-store' });
    const json = await r.json();
    const parsed = HealthStatus.parse(json);
    return NextResponse.json(parsed);
  } catch {
    return NextResponse.json(
      { api: 'down', db: 'down', mcp: 'down', checkedAt: new Date().toISOString() },
      { status: 200 },
    );
  }
}
```

- [ ] **Step 5: Implement health badge component and dashboard page**

`apps/web/src/components/health-badge.tsx`:

```tsx
'use client';
import { useEffect, useState } from 'react';
import { Badge } from './ui/badge';
import type { HealthStatus } from '@exgraph/shared';

export function HealthBadges() {
  const [status, setStatus] = useState<HealthStatus | null>(null);

  useEffect(() => {
    const tick = () => fetch('/api/health').then((r) => r.json()).then(setStatus).catch(() => {});
    tick();
    const id = setInterval(tick, 5000);
    return () => clearInterval(id);
  }, []);

  if (!status) return <p>loading…</p>;
  return (
    <div className="flex gap-3" data-testid="health-badges">
      <Badge variant={status.api === 'ok' ? 'ok' : 'down'}>API {status.api}</Badge>
      <Badge variant={status.db === 'ok' ? 'ok' : 'down'}>DB {status.db}</Badge>
      <Badge variant={status.mcp === 'ok' ? 'ok' : 'down'}>MCP {status.mcp}</Badge>
    </div>
  );
}
```

`apps/web/src/app/page.tsx`:

```tsx
import { HealthBadges } from '@/components/health-badge';
export default function Home() {
  return (
    <main className="mx-auto max-w-3xl p-8 space-y-6">
      <h1 className="text-2xl font-semibold">exgraph-web</h1>
      <HealthBadges />
    </main>
  );
}
```

- [ ] **Step 6: Write the failing Playwright test FIRST**

`apps/web/playwright.config.ts`:

```ts
import { defineConfig } from '@playwright/test';
export default defineConfig({
  testDir: './tests',
  timeout: 30_000,
  use: { baseURL: 'http://localhost:3000' },
  webServer: {
    command: 'pnpm dev',
    port: 3000,
    reuseExistingServer: true,
    timeout: 60_000,
  },
});
```

`apps/web/tests/health.spec.ts`:

```ts
import { expect, test } from '@playwright/test';

test('renders three health badges', async ({ page }) => {
  await page.goto('/');
  await expect(page.getByTestId('health-badges')).toBeVisible();
  await expect(page.getByText(/^API /)).toBeVisible();
  await expect(page.getByText(/^DB /)).toBeVisible();
  await expect(page.getByText(/^MCP /)).toBeVisible();
});
```

- [ ] **Step 7: Run test with the full stack up (postgres + mcp + api running locally)**

Start postgres+redis+neo4j+mcp via the compose file from Task 6, then `pnpm --filter @exgraph/api dev` in one shell, then:

```
pnpm --filter @exgraph/web exec playwright install --with-deps chromium
pnpm --filter @exgraph/web test
```

Expected: PASS — 1/1 with all three badges showing `ok`.

- [ ] **Step 8: Commit**

```bash
git add apps/web pnpm-lock.yaml
git commit -m "feat(web): Next.js 15 dashboard with health badges + Playwright smoke"
```

---

### Task 6: docker-compose with all six services

**Files:**
- Create: `docker-compose.yml`
- Create: `infra/mcp/Dockerfile`
- Create: `infra/mcp/server.js`
- Create: `infra/neo4j/init.cypher`
- Create: `apps/api/Dockerfile`
- Create: `apps/web/Dockerfile`

- [ ] **Step 1: Copy MCP + Neo4j artifacts from `expert_graph_beta`**

Read `../../expert_graph_beta/docker-compose.yml` and `../../expert_graph_beta/server/index.js`. Copy the `mcp` and `neo4j` service definitions and their `Dockerfile` / `server.js` into `infra/mcp/`. Copy any `init.cypher` seed into `infra/neo4j/`. Do not modify the MCP server code.

- [ ] **Step 2: Write `docker-compose.yml`**

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports: ["5432:5432"]
    volumes: ["pg_data:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

  neo4j:
    image: neo4j:5.20-community
    environment:
      NEO4J_AUTH: ${NEO4J_USER}/${NEO4J_PASSWORD}
    ports: ["7474:7474", "7687:7687"]
    volumes: ["neo4j_data:/data"]
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O - http://localhost:7474 || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 12

  mcp:
    build: ./infra/mcp
    environment:
      NEO4J_URI: bolt://neo4j:7687
      NEO4J_USER: ${NEO4J_USER}
      NEO4J_PASSWORD: ${NEO4J_PASSWORD}
      PORT: 8080
    ports: ["8080:8080"]
    depends_on:
      neo4j: { condition: service_healthy }

  api:
    build:
      context: .
      dockerfile: apps/api/Dockerfile
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
      REDIS_URL: redis://redis:6379
      MCP_HOST: mcp
      MCP_PORT: 8080
      API_PORT: 3001
    ports: ["3001:3001"]
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
      mcp: { condition: service_started }

  web:
    build:
      context: .
      dockerfile: apps/web/Dockerfile
    environment:
      API_INTERNAL_URL: http://api:3001
    ports: ["3000:3000"]
    depends_on: [api]

volumes:
  pg_data:
  neo4j_data:
```

- [ ] **Step 3: Write `apps/api/Dockerfile`**

```dockerfile
FROM node:20-alpine AS base
RUN corepack enable
WORKDIR /repo

FROM base AS deps
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml turbo.json ./
COPY apps/api/package.json apps/api/
COPY packages/shared/package.json packages/shared/
RUN pnpm install --frozen-lockfile

FROM base AS build
COPY --from=deps /repo/node_modules ./node_modules
COPY --from=deps /repo/apps/api/node_modules ./apps/api/node_modules
COPY --from=deps /repo/packages/shared/node_modules ./packages/shared/node_modules
COPY . .
RUN pnpm --filter @exgraph/api exec prisma generate
RUN pnpm --filter @exgraph/api build

FROM base AS runtime
ENV NODE_ENV=production
COPY --from=build /repo .
WORKDIR /repo/apps/api
CMD ["node", "dist/main.js"]
```

- [ ] **Step 4: Write `apps/web/Dockerfile`**

```dockerfile
FROM node:20-alpine AS base
RUN corepack enable
WORKDIR /repo

FROM base AS deps
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml turbo.json ./
COPY apps/web/package.json apps/web/
COPY packages/shared/package.json packages/shared/
RUN pnpm install --frozen-lockfile

FROM base AS build
COPY --from=deps /repo/node_modules ./node_modules
COPY --from=deps /repo/apps/web/node_modules ./apps/web/node_modules
COPY --from=deps /repo/packages/shared/node_modules ./packages/shared/node_modules
COPY . .
RUN pnpm --filter @exgraph/web build

FROM base AS runtime
ENV NODE_ENV=production
COPY --from=build /repo .
WORKDIR /repo/apps/web
CMD ["pnpm", "start"]
```

- [ ] **Step 5: Bring up the stack**

```
cp .env.example .env
docker compose up -d --build
docker compose ps
```

Expected: all six services `running`/`healthy` within ~60s.

- [ ] **Step 6: Run migrations inside the api container**

```
docker compose exec api pnpm exec prisma migrate deploy
```

Expected: applies the `init` migration created in Task 3.

- [ ] **Step 7: End-to-end manual verification**

Open `http://localhost:3000` in a browser. Expect three green badges: `API ok / DB ok / MCP ok`.

If MCP shows `down`: check `docker compose logs mcp` — confirm the MCP server is listening on `:8080` and Neo4j is healthy.

- [ ] **Step 8: Commit**

```bash
git add docker-compose.yml infra apps/api/Dockerfile apps/web/Dockerfile
git commit -m "feat(infra): docker-compose with postgres/redis/neo4j/mcp/api/web"
```

---

### Task 7: CI workflow

**Files:**
- Create: `.github/workflows/ci.yml`

- [ ] **Step 1: Write `.github/workflows/ci.yml`**

```yaml
name: ci
on:
  push: { branches: [main] }
  pull_request: {}

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: exgraph
          POSTGRES_PASSWORD: exgraph
          POSTGRES_DB: exgraph
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U exgraph"
          --health-interval 5s --health-timeout 3s --health-retries 10
    env:
      DATABASE_URL: postgresql://exgraph:exgraph@localhost:5432/exgraph
      MCP_HOST: localhost
      MCP_PORT: 8080
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm --filter @exgraph/api exec prisma generate
      - run: pnpm --filter @exgraph/api exec prisma migrate deploy
      - run: pnpm typecheck
      - run: pnpm --filter @exgraph/shared test
      - run: pnpm --filter @exgraph/api test
```

(Playwright e2e runs locally in slice 0; CI-side e2e lands in slice 9.)

- [ ] **Step 2: Push and verify CI green**

```
git add .github/workflows/ci.yml
git commit -m "ci: typecheck + shared + api tests on pg service"
git push
```

Expected: GitHub Actions runs end-to-end, all green.

---

## Demo (acceptance criteria for slice 0)

1. Fresh clone → `pnpm install` → `cp .env.example .env` → `docker compose up -d --build` → `docker compose exec api pnpm exec prisma migrate deploy`.
2. Open `http://localhost:3000` — three green badges.
3. `pnpm --filter @exgraph/shared test` — passes.
4. `pnpm --filter @exgraph/api test` — passes (e2e with mocked MCP).
5. `pnpm --filter @exgraph/web test` — Playwright passes.
6. CI green on `main`.

When all six are true: tag `slice-0-skeleton`, open a PR with the slice 0 changes summarized, merge, and invoke `superpowers:writing-plans` with the Slice 1 outline from the roadmap doc as the spec input.

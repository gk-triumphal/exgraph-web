# exgraph-web Slice 9 — Hardening (Roles, Rate Limits, Backup/Restore, E2E Suite)

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** Production-readiness pass. RBAC w/ three roles, abuse caps, scheduled Postgres + Neo4j backups w/ documented restore, full Playwright suite green in CI, container hardening, security headers, error budgets.

**Architecture:** Role check via Nest `@Roles()` decorator + `RolesGuard`. Rate limit via `@nestjs/throttler` + Redis store. Backups: cron job inside compose (`bullmq` repeat) snapshots `pg_dump` + `neo4j-admin database dump` to `/var/exgraph/backups/<yyyy-mm-dd>/`. Restore = documented manual procedure with verification script. Playwright suite expanded to cover all slice demos.

**Tech additions:** `@nestjs/throttler`, `helmet`, `compression`, `@playwright/test` (already in), `cron-parser`.

---

## File map

**Create — backend:**
- `apps/api/src/auth/roles.decorator.ts`
- `apps/api/src/auth/roles.guard.ts`
- `apps/api/src/auth/roles.guard.spec.ts`
- `apps/api/src/common/throttler.module.ts`
- `apps/api/src/common/security.bootstrap.ts`
- `apps/api/src/backup/backup.module.ts`
- `apps/api/src/backup/backup.service.ts`
- `apps/api/src/backup/backup.service.spec.ts`
- `apps/api/src/backup/backup.controller.ts`
- `infra/backup/run-backup.sh`
- `infra/backup/Dockerfile`
- `infra/backup/restore.md`
- `scripts/verify-restore.ts`

**Create — frontend:**
- `apps/web/src/components/admin/UserAdminTable.tsx`
- `apps/web/src/app/admin/users/page.tsx`
- `apps/web/tests/rbac.spec.ts`
- `apps/web/tests/full-flow.spec.ts`

**Modify:**
- `apps/api/src/main.ts` — `helmet()`, `compression()`, throttler global, body size limit
- All controllers — annotate `@Roles('admin')` on mutating endpoints; `dev` allowed for run/send; `viewer` read-only
- `docker-compose.yml` — add `backup` service (compose profile `prod`)
- `.github/workflows/ci.yml` — run Playwright headless against compose stack
- `apps/api/prisma/schema.prisma` — `User.role` already in slice 4 (admin|dev|viewer)

---

## Tasks

### Task 1: Roles guard + decorator

`roles.decorator.ts`:

```ts
import { Reflector } from '@nestjs/core';
export const Roles = Reflector.createDecorator<string[]>();
```

`roles.guard.ts`:

```ts
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  canActivate(ctx: ExecutionContext): boolean {
    const required = this.reflector.getAllAndOverride<string[]>(Roles, [ctx.getHandler(), ctx.getClass()]);
    if (!required?.length) return true;                               // no role gate → allow (still passes JwtGuard)
    const req = ctx.switchToHttp().getRequest();
    return required.includes(req.user?.role);
  }
}
```

Apply globally in `main.ts`:

```ts
app.useGlobalGuards(new JwtGuard(jwtSvc), new RolesGuard(new Reflector()));
```

Annotate endpoints (examples):

```ts
@Roles(['admin','dev']) @Post('dags')                     // submit DAG
@Roles(['admin'])       @Patch('agents/:id')              // edit agents
@Roles(['admin'])       @Delete('agents/:id')             // delete agents
@Roles(['admin','dev','viewer']) @Get('sessions')         // read sessions
```

- [ ] **Spec:** with stubbed `Reflector`, viewer hitting `@Roles(['admin'])` → false; admin → true. Commit.

---

### Task 2: Throttler + security headers

`common/throttler.module.ts`:

```ts
@Module({
  imports: [ThrottlerModule.forRootAsync({
    useFactory: () => ({
      throttlers: [
        { name: 'default',     ttl: 60_000, limit: 120 },                    // 120 req/min/IP
        { name: 'sensitive',   ttl: 60_000, limit: 10 },                     // login, password reset
        { name: 'run-goal',    ttl: 60_000, limit: 20 },                     // /run flows
      ],
      storage: new ThrottlerStorageRedisService(process.env.REDIS_URL),
    }),
  })],
})
export class AppThrottlerModule {}
```

Annotate `@Throttle({ sensitive: { limit: 10, ttl: 60000 } })` on `AuthController.login`. `@Throttle({ 'run-goal': { limit: 20, ttl: 60000 } })` on `POST /dags` and the chat `/run` shortcut handler.

`security.bootstrap.ts`:

```ts
export function applySecurityBootstrap(app: INestApplication) {
  app.use(helmet({ contentSecurityPolicy: { directives: { 'default-src': ["'self'"], 'connect-src': ["'self'", 'ws:', 'wss:'] } } }));
  app.use(compression());
  app.use(express.json({ limit: '1mb' }));                                 // small payloads only
}
```

`main.ts` calls `applySecurityBootstrap(app)`.

- [ ] **Spec:** hit `POST /auth/login` 11 times rapidly → 11th returns 429. Commit.

---

### Task 3: Backup service

`backup/backup.service.ts`:

```ts
@Injectable()
export class BackupService {
  constructor(private logger: PinoLogger) {}
  async runOnce(): Promise<{ pg: string; neo4j: string }> {
    const stamp = new Date().toISOString().slice(0,10);
    const dir = `/var/exgraph/backups/${stamp}`;
    await fsp.mkdir(dir, { recursive: true });
    const pgFile = `${dir}/postgres.dump`;
    const neoFile = `${dir}/neo4j.dump`;
    await exec(`pg_dump --format=custom --file=${pgFile} ${process.env.DATABASE_URL}`);
    await exec(`docker compose exec -T neo4j neo4j-admin database dump neo4j --to-path=/backups`);    // assumes neo4j mounts /backups
    await fsp.copyFile('/neo4j-backups/neo4j.dump', neoFile);
    this.logger.info({ pgFile, neoFile }, 'backup complete');
    return { pg: pgFile, neoFile: neoFile } as any;
  }
}
```

`backup.controller.ts`:

```ts
@Controller('admin/backup')
@UseGuards(JwtGuard, RolesGuard)
@Roles(['admin'])
export class BackupController {
  constructor(private svc: BackupService) {}
  @Post('run')   trigger() { return this.svc.runOnce(); }
  @Get()         list()    { return listBackupDirs('/var/exgraph/backups'); }
}
```

`infra/backup/run-backup.sh` — same pg_dump + neo4j-admin commands wrapped so it can run inside the dedicated `backup` compose service on a cron schedule (daily 02:00).

`docker-compose.yml` additions (profile `prod`):

```yaml
  backup:
    profiles: [prod]
    build: ./infra/backup
    environment:
      DATABASE_URL: postgresql://...
      CRON: "0 2 * * *"
    volumes:
      - ./backups:/var/exgraph/backups
      - neo4j_backups:/neo4j-backups
    depends_on: [postgres, neo4j]
```

`infra/backup/restore.md` documents:
1. Stop api+web.
2. `pg_restore -d $DATABASE_URL --clean --if-exists <pg.dump>`.
3. `neo4j-admin database load neo4j --from-path=/neo4j-backups --overwrite-destination`.
4. Restart neo4j, then api, then web.
5. Run `pnpm tsx scripts/verify-restore.ts` (counts sessions, agents, components vs expected).

`scripts/verify-restore.ts` — tiny CLI: connects to pg + neo4j, prints counts + 5 most-recent sessions; exits non-zero if any count is 0.

- [ ] **Spec:** unit test `BackupService` w/ stubbed `exec` — asserts the right commands invoked. Commit.

---

### Task 4: Admin users UI

- [ ] Backend: `UsersController` adds `GET /admin/users`, `POST /admin/users` (`{email, password, role}` — server bcrypt-hashes), `PATCH /admin/users/:id`, `DELETE /admin/users/:id`. All `@Roles(['admin'])`.
- [ ] Frontend `admin/users/page.tsx` — `UserAdminTable` w/ inline role select + invite-by-email modal. Visible only when `session.role === 'admin'`.
- [ ] Playwright `rbac.spec.ts`: log in as `viewer`, assert `/admin/users` redirects to 403; as `admin`, assert table renders + create-user happy path.

Commit.

---

### Task 5: Playwright full-flow suite

Single big spec `full-flow.spec.ts` exercising all slice demos end-to-end against running compose:

1. Login (admin).
2. New session.
3. Send "list components" → tool-call card → assistant reply (slice 1).
4. POST fixture DAG via api helper, open jobs → all green (slice 2).
5. `/run save a component called Smoke` → planner+coder+critic complete (slice 3).
6. `/agents` → change planner model → re-run → ledger shows new model (slice 4).
7. Upload `plan-fixture.md` → run → all checkboxes flip (slice 5).
8. Edit a file in mounted `WATCH_ROOT` → graph updates (slice 6).
9. Open `/traces/<id>` → scrub to mid → partial state (slice 7).
10. `/run build and review login` → ≥2 agent tabs (slice 8).

Runs nightly in CI against the compose stack.

Update `.github/workflows/ci.yml` to add a `e2e` job that:
- `docker compose up -d --build`
- waits for `/health` ok
- `pnpm --filter @exgraph/web exec playwright test full-flow.spec.ts`

Commit.

---

### Task 6: Container hardening + non-root + healthchecks

- [ ] All Dockerfiles: `USER node`, drop root.
- [ ] Compose: each service gets `healthcheck`; api waits for db + redis + mcp healthy.
- [ ] Pin all `node:20-alpine` and image digests via `image: node:20-alpine@sha256:...`.
- [ ] `apps/api/src/main.ts`: enable graceful shutdown (`app.enableShutdownHooks()`) so SIGTERM closes Prisma + WS rooms cleanly.

Commit.

---

### Task 7: Error budgets + alert hooks (stretch)

- [ ] `apps/api/src/observability/budget.service.ts` — every 5 min reads slice-7 trace rows, computes 1h rolling failure %; if > threshold (`ERROR_BUDGET_PCT`, default 5%) publishes to `alerts.budget`.
- [ ] `alerts.budget` consumer logs at `warn` and POSTs to `ALERT_WEBHOOK_URL` env if set (Slack/Discord-compatible JSON).
- [ ] Spec for budget math (windowing + percent). Commit.

---

## Demo (slice 9 acceptance — v1.1 done)

1. Cold compose `up -d --build --profile prod`.
2. `/admin/users` (as admin) → invite a `dev` and a `viewer` user.
3. Log in as `viewer`: chat read-only, no mutate buttons.
4. Log in as `dev`: can `/run` but cannot edit agents.
5. Hammer `/auth/login` w/ bad credentials 11 times → 429 returned.
6. Trigger backup via `POST /admin/backup/run` → file appears under `backups/<today>/`.
7. Stop compose, run restore per `restore.md`, run `verify-restore.ts` → exits 0.
8. CI `e2e` job green on PR.
9. Tag `v1.1.0`. **v1.1 ship.**

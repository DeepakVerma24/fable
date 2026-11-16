# Backend test verification

Executed during 14–15 November 2026, with completed fresh runs on 15 November, against local commit `6fc8990e2023c10993e26ec83c5e1b6964b685c8`. No application-source change was used to pass a check. This file reports current local execution separately from previously completed CI.

## Environment and safeguards

Windows PowerShell, Node **22.23.4**, pnpm **10.33.4**, installed workspace dependencies, native **PostgreSQL 18.6**. Node 20 was the machine default in earlier work, so the existing cached Node 22 binary and pnpm launcher were used explicitly and added to PATH for scripts. No dependency install or version update was required.

C: initially had 2,430,668,800 bytes free on 14 November. It had 1,904,525,312 bytes on continuation and sufficient space for the bounded fixtures and backend compilation. The new cluster was created under GetTempPath() as `fable-backend-audit-20261114` and used loopback port **55448**. It had no previous application data. Initialization used a local test-only role and local trust authentication. The server listened on 127.0.0.1. Tests inherited no production connection, Redis or telemetry destinations.

PostgreSQL reported fsync, synchronous_commit and full_page_writes **on**. Shared buffers were 32 MB, maximum connections 60 and maximum WAL size 128 MB. Its initial session timezone was Asia/Calcutta. The timezone finding below requires explicit qualification even though all existing financial tests passed.

Dedicated databases were `financial_audit_20261115`, `fable_casino_audit_20261115`, `backend_probe_20261115` and `legacy_auth_probe_20261115`. The hardening suite created and cleaned additional uniquely named fixture databases and roles inside this cluster. Existing user fixture databases and any shared application data were outside these connections.

## Commands and exits

Commands used the installed pnpm launcher with Node 22. For readability, the following equivalent command names omit the absolute cached launcher path. All five package filters were supplied explicitly.

```powershell
pnpm --filter @fable/domain --filter @fable/observability --filter @fable/database --filter @fable/api --filter @fable/worker run build
pnpm --filter @fable/domain --filter @fable/observability --filter @fable/database --filter @fable/api --filter @fable/worker run lint
pnpm --filter @fable/domain --filter @fable/observability --filter @fable/database --filter @fable/api --filter @fable/worker run typecheck
pnpm db:migrate
pnpm --filter @fable/domain --filter @fable/observability --filter @fable/database --filter @fable/api --filter @fable/worker run test --hookTimeout 60000 --maxWorkers=2
pnpm test:financial:api
pnpm test:casino:recovery
```

- **Backend builds — exit 0.** Domain, observability, Prisma/database, Nest API and worker compiled successfully. Prisma Client generation was 7.10.1.
- **Backend ESLint — exit 0.** All five filtered packages completed.
- **Backend TypeScript — exit 0.** All five filtered packages completed, including database client generation.
- **Migration deploy — exit 0.** DATABASE_URL and DIRECT_DATABASE_URL were set only to the new casino audit database. All five migrations applied.
- **Backend test command — exit 0.** **89 passed, 0 failed, 1 skipped**. Domain **25**, observability **3**, database **45**, API **14 passed / 1 skipped**, worker **2**.
- **Financial API harness — exit 0.** Both printed scenario groups passed across two API processes, covering shared PostgreSQL overspend prevention, concurrent replay, changed payload conflicts, ambiguous legacy retries and uncertain response handling. The harness does not publish an individual assertion count, so none is invented.
- **Casino recovery harness — exit 0.** **5 scenarios passed** across four API processes over the harness lifecycle. Shared login/player isolation, stable namespace and replay passed. Killing an API inside an open Mines transaction rolled back both revision and command. A replacement process recovered active/completed rounds and a discarded committed response. Competing revisions, duplicate finish, exact historical replay and terminal rejection passed, and wallet history stayed unchanged. All completed games survived replacement of every API.

The domain/database/API/worker results include the current sports, casino, authentication, input-validation, rate-limit and authorization assertions. The database's 45 include **37 financial PG regressions**, **5 casino PG tests**, **1 missing-configuration test** and **2 static migration tests**. These counts are part of the 89, not additional totals.

The skipped API test is the optional Testcontainers gate. Its implementation explicitly requires an absent optional package and a Docker daemon. Native PostgreSQL tests did execute. API player tests deliberately use in-memory setup, and API Originals tests use their configured test engine. The independent process harnesses provide database-backed HTTP evidence beyond those adapter tests.

Vite emitted warnings that TypeScript CommonJS test configs will need changes for a future native config-loader default. Current assertions and command exits were successful. The initial commands issued before the interruption did not retain recoverable results, so all claimed build/lint/typecheck/test outcomes above come from the completed continuation runs.

## Migration verification

Prisma `_prisma_migrations` returned each of the following with finished_at set and rolled_back_at unset in the dedicated casino DB:

1. `20261101120000_init`
2. `20261101183000_player_auth`
3. `20261103020000_financial_integrity`
4. `20261103140000_financial_hardening`
5. `20261105200000_casino_sessions`

Financial test fixtures apply their initial four migrations directly from SQL, so that test flow has different bookkeeping. A fresh successful deploy does not validate every historical population. The populated-user probe below independently failed as expected. Schema drift against any deployed/shared database was not checked. [Migration sources](../../packages/database/prisma/migrations)

## Additional diagnostic reproductions

These are ad hoc controlled probes run through Node stdin against the fresh diagnostic databases. No application source or existing financial history was changed. Temporary fault-injection triggers were confined to this new diagnostic database.

1. **Populated legacy authentication migration — reproduced.** Apply init, insert one original-shape user, then apply player_auth. SET NOT NULL failed with SQLSTATE **23502**. The script asserted this expected error. This confirms an existing-data compatibility defect.
2. **Expired-session deletion — reproduced.** Create an explicitly expired synthetic session at year 2000. Hold its row lock in a third connection, then call the existing PrismaPlayerStore.findSession from two independent Prisma clients. Observe **two blocked deletes** in pg_stat_activity, release the lock, await both promises. One returned null and one rejected with Prisma **P2025**. This demonstrates the source SELECT→single-record DELETE race.
3. **Interrupted registration — reproduced, recovery verified.** A temporary trigger rejected ledger.journal_posted during AuthService.register. The call failed with **one user, zero journals and zero sessions** for that synthetic email. Removing the fault and logging in later created exactly **one opening-grant journal**. This confirms recoverability through login and the incomplete signup transaction boundary.
4. **Non-UTC timestamp compatibility — reproduced.** With the initial Asia/Calcutta session, writing expiry `2026-01-02T03:04:05.000Z` through native pg produced the same value in native reads but `2026-01-02T08:34:05.000Z` in Prisma. Writing the same input through Prisma stored `2026-01-01T21:34:05.000Z` according to native pg while Prisma returned the original input. The inverse transformations mask storage drift within a Prisma-only round trip.
5. **UTC control — two directions passed.** Use a diagnostic Prisma connection with `options=-c timezone=UTC`, retaining the same database. Both native-write/Prisma-read and Prisma-write/native-read produced the exact fixed instant. This scoped connection control does not modify the application's configured connection factory.

**Diagnostic failures preserved.** The first combined probe exited **1** after reproducing the migration error because its `waits >= 2` assertion failed. A second expiry attempt exited **1** because both requests returned an unexpired session instead of reaching deletion. The original fixture used PostgreSQL now−1 hour, which Prisma interpreted 5½ hours later. A direct clock comparison showed application and PostgreSQL wall clocks agreed within approximately 0.1 s. The offset was the cross-driver/session behavior. The final probe used a fixed past instant and observed both waiting delete statements before releasing the lock, then passed the expected assertions. These two diagnostic failures are distinct from the 89-test suite result.

## Bounded HTTP checks on fresh build

A temporary Nest/Fastify process served only loopback with database/Redis destinations unset, using freshly built backend modules. Node fetch and the server shared one process. Each public endpoint had five warmups, followed by 100 sequential requests, timing through full body consumption.

- `GET /sports/events` — 100/100 HTTP 200. p50 **2.65 ms**, p95 **5.17 ms**, p99 **7.59 ms**, **328.18 requests/s** observed, 21,580-byte response. Combined process CPU over the short loop was **112.57% of one core**, including threads, and endpoint-end RSS **141.35 MiB**.
- `GET /sports/events/crk-ivory-t20` — 100/100 HTTP 200. p50 **2.08 ms**, p95 **5.65 ms**, p99 **11.31 ms**, **350.76 requests/s**, 4,380-byte response, combined process CPU **82.43% of one core**, endpoint-end RSS **138.80 MiB**.
- Unauthenticated `GET /wallet`, `GET /casino/demo/session` and `GET /demo/bets` each returned **401**.
- Illustrative absent `POST /payments/deposits` and `POST /withdrawals` each returned **404**. Route inventory confirms the payment families are absent. These responses do not implement a release-sealed payment 403 policy.

Nearest-rank percentiles use successful requests. This sample measures in-memory fixture routes, Node runtime and loopback HTTP. It excludes Next, ingress, TLS, PostgreSQL financial work, external feeds and load concurrency. No cold-cache distribution, production capacity, real-money latency or p99 service objective is established.

## PostgreSQL query-plan inspection

Two actual store query shapes were EXPLAINed without ANALYZE in a read-only transaction on the casino fixture after tests. That fixture then had **12 users, 5 ledger journals and 15 rounds**. This is a tiny correctness dataset.

- Owned bet list used a **Bitmap Index Scan on demo_bets_pkey**, Bitmap Heap Scan and a separate **Sort on record→createdAt**. The application query has no limit.
- Owned casino history used **Index Scan on casino_demo_player_history**, separate **Sort on active status, created_at and id**, then **Limit**.

These are estimated plans under fixture statistics. No buffers, execution-time cost or production selectivity was measured. Global ledger hydration was confirmed from source. No locking contention benchmark or PgBouncer/failover timing was performed.

## Unavailable, omitted or unimplemented verification

- Next.js/Storybook builds, frontend typecheck and Playwright were outside this backend-only execution. Frontend source was inspected for contracts. Earlier successful browser/build reports and hosted CI do not count as current local execution.
- Real Redis/BullMQ broker integration, Socket.IO scale-out, Docker container topology, Terraform provisioning, PITR restore, HA failover and production role verification remain unexecuted.
- Payment/custody/KYC/AML/MFA/RG/operator/email/livestream lifecycle tests cannot validate absent implementations. No live provider call or money activation was attempted.
- A full current registry advisory scan was not executed. Earlier automatic approval review rejected sending the repository dependency inventory to the external npm registry. Three individual public advisories were rechecked against the installed lockfile. That review cannot assert a complete current vulnerability count.
- Remote CI run **11**, **42660310373**, returned completed/success for this SHA when queried during this audit. It is an independently recorded hosted run, not a test invoked by this audit. [Existing Actions evidence](https://github.com/DeepakVerma24/fable/actions/runs/42660310373)

## Final artifact and workspace checks — 16 November 2026

All nine requested documents exist. The CSV parses as **363 rows, 15 columns and 363 unique nonempty IDs**. The eight Markdown reports' **198 local file links** resolve; referenced source line numbers are within file bounds. Report formatting was normalized with the installed Prettier executable. A separate read-only review cross-checked financial mathematics, retry limits, transaction boundaries and test totals; its report corrections were incorporated.

Final Git inspection shows no tracked or staged source changes and only the nine requested files untracked under docs/audits. The generated pnpm cache was verified to contain only its new 8 KB index and empty directories, then removed. The isolated cluster's pg_ctl reports no server running, and no listener remains on audit port 55448. The audit did not stop an existing application database. No additional backend test execution is claimed for the final documentation pass on 16 November.

# Backend audit executive summary

**Finalized 16 November 2026 · tests completed 15 November 2026 · current local source `6fc8990e2023c10993e26ec83c5e1b6964b685c8` · production real-money verdict NO-GO.**

FABLE has a tested simulated accounting core, demo singles and four durable nonfinancial casino games. The intended production backend still lacks most account-security, operator, regulated financial, provider and recovery workflows. This audit freshly ran the existing backend tests against isolated PostgreSQL, reproduced additional account/session defects and created the nine requested documents. No numerical completion percentage is asserted.

## A. Repository verified

- Working directory and Git root are `C:/Users/hp/Documents/ChatGPT/fable`.
- Current local branch is `codex/phase-7-financial-integrity`, HEAD `6fc8990e2023c10993e26ec83c5e1b6964b685c8`.
- Origin fetch and push URLs are `https://github.com/DeepakVerma24/fable.git`.
- The ordinary working tree and index were clean at the start. The only intended tracked deliverables are the nine audit documents. Generated compilation/test files are excluded build artifacts.
- The sole local branch is the current feature branch. Cached and live remote refs expose `main` at `8d393f991531d97a113198a17449457535bd5ecb` and the feature branch at HEAD. The feature branch contains five commits beyond main.
- No other integration branch was found. PR #1 remains open and unmerged. Its narrative describes an older financial review revision, so it does not establish current completeness by itself. [Pull request](https://github.com/DeepakVerma24/fable/pull/1)
- The complete locally reachable history contains nine commits, from initialization through the foundation/player work, financial hardening, casino persistence and audit. No accessible latest Cursor Cloud commit/reference was supplied or found. A missing-commit list therefore cannot be established. The current source lacks the claimed MFA, staff, payments/custody and responsible-gambling modules. This proves current absence, while the location or existence of historical private work remains unverified.

## B. Actual architecture

Next.js calls a NestJS/Fastify modular monolith through /backend. Shared domain logic uses PostgreSQL through Prisma for users/sessions, immutable financial journals and durable bets. Nonfinancial casino commands use a native pg pool and versioned JSON state. Development fallbacks provide in-memory identity/ledger/bets. Redis/BullMQ and Socket.IO exist as a ping worker and ping gateway. There is no outbox or business realtime pipeline.

The inventory identifies each service's directory, entry point, dependency and tables, with an actual-flow Mermaid diagram. The API inventory covers **33 decorated HTTP operations**, **one Socket.IO ping handler** and framework Swagger surfaces. [Complete inventory](backend-complete-inventory.md) · [API and frontend contract inventory](backend-api-inventory.md)

## C. Functionality supported by current evidence

The following narrowly scoped simulated properties have implementation, persistence and meaningful current tests:

- Immutable balanced journals, per-entry checks, sealing, nonnegative wallet enforcement, player-key replay, atomic journal/bet/audit changes, rollback and tested concurrent spending protection.
- PostgreSQL-backed single-bet placement with captured terms and deterministic demo settlement.
- Server-authoritative Dice, Mines, Plinko and Limbo practice rounds, private Mines state, durable commands, owner isolation, duplicate protection and recovery across replacement API processes.
- Registration, login, logout, display-name editing, scrypt, CSRF and session guards have implemented routes and tests. Their complete account-security lifecycle is **PARTIAL** due to missing recovery/MFA/verification features and reproduced failure paths.

Complete production modules cannot be inferred from these bounded successes. Financial-core matrix entries marked COMPLETE + DEMO ONLY refer exclusively to the tested simulated invariant.

## D. Missing functionality

No meaningful backend implementation was found for email verification/password recovery/change, player or staff MFA, device/bulk-session control, named staff/RBAC, self-exclusion/cooling-off/cumulative limits, KYC/AML/cases, fiat payments, crypto custody, live odds ingestion, official sports results, exposure/risk controls, financial casino rounds, provider launches/callbacks, persistent notification/email delivery, transactional outbox, business queues, private realtime subscriptions, independent reconciliation or provisioned production HA/restore.

The matrix contains **363 feature rows**, uniquely identified, with statuses, severity, business/security effects, source/test evidence, dependencies, complexity, recommended stage and action. Rows cover overlapping technical and product concerns and should not be counted as equal completion units. [Missing and partial features](backend-missing-functionality.md) · [Gap matrix CSV](backend-gap-matrix.csv)

## E. Partial and broken behavior

**Reproduced locally**

- Player-auth migration fails on an occupied original users table with **23502**.
- Two expired-session lookups can yield one normal rejection and one Prisma **P2025** failure.
- Interrupted registration can leave **one user, zero grants and zero sessions**. Later login recovered one grant in the diagnostic.
- In the tested Asia/Calcutta database session, native pg and Prisma disagreed by **5½ hours** on a fixed timestamptz. A Prisma-only round trip masked the storage offset. Explicit UTC on the diagnostic Prisma connection corrected both directions.

**Source-confirmed gaps**

- Wallet/history GETs attempt grants and load the entire ledger. Placement/refund also enumerate global journals.
- Shared browser cache keys and pending-slip display can expose stale private data after an account change. Frontend behavior was reported through contracts and left intact.
- Process-local rate limits and broadly trusted proxy headers weaken a replicated/public deployment.
- The checked-in standalone container rewrite defaults to web-container loopback and does not use the supplied runtime frontend API variable.
- Operational betting transitions have no staff route, scheduler or recovery case handling.
- Favorites are process-local plus browser storage. Notifications are static UI.

These are prioritized P1 defects and functionality gaps. The P0 matrix entry represents the missing future real-money eligibility/release boundary with money mode currently disabled. It does not allege a demonstrated active-money bypass.

## F. Real-money readiness

**Ledger** has a simulated-only domain and SQL contract. FBU is the only routed wallet currency. USD/EUR/BTC spelling fits generic three-character simulated validation without creating a currency product. USDT does not fit the current three-character representation. There is no real-money account namespace, scale/network registry, funding, withdrawal, FX or freezing product.

**Sportsbook** records fixture odds and terms, reserves FBU and settles a deterministic outcome. Official feeds/results, live accepted-price binding, exposure and correction controls are absent.

**Casino** practice outcomes settle neither FBU nor real currency. They return separate reference points and never call the financial ledger. There is no seed commitment/reveal or independently certified fairness implementation.

**Payments/custody/compliance** have no end-to-end product. Current flags and SQL reject real journals, and absent payment paths are 404 rather than an implemented conditional 403 release gate. [Financial integrity audit](financial-integrity-audit.md)

## G. External integration status

**No production-connected or sandbox-connected financial, custody, odds, casino, KYC/AML or email provider was verified.** The game adapter is MOCK/FIXTURE. FABLE Preview/Originals are local catalog labels. Conditional OTLP/Sentry exporters and local PostgreSQL/Redis clients provide connection infrastructure, with operational telemetry delivery unverified.

Each future integration requires internal state machines and separately verified vendor access. Three previously identified public dependency advisories were checked individually. A complete fresh dependency-inventory scan remains unverified after an earlier automatic approval rejection of registry inventory transmission. [External integration evidence](external-integrations-audit.md)

## H. Highest-priority actions

1. Fix the reproduced account/session/UTC compatibility and populated-user upgrade paths, preserving exactly-once opening grants.
2. Establish named operator permissions/MFA and immutable security audit before exposing internal financial transitions.
3. Implement eligibility, restrictions, account/currency identity, holds and independent reconciliation under the authoritative financial transaction.
4. Complete versioned quote/result and casino financial lifecycles before integrating external funds or feeds.
5. Build transactionally published delivery and qualified production deployment/recovery.

Dedicated throughput tuning follows functionality and correctness. Removing global reads can be part of fixing the wallet read contract, but no performance objective supersedes strong financial consistency.

## I. Tests executed

- Backend build, ESLint and TypeScript checks **passed** for five packages.
- Backend suites **89 passed, 0 failed, 1 optional Testcontainers test skipped**.
- Database suite **45 passed**, including **37 real-PG financial regressions** and **5 real-PG casino tests**, counted within the 89.
- All **5 migrations** freshly applied and migration rows showed completion.
- Two-process financial API harness **passed** both reported scenario groups.
- Casino process harness **passed 5 recovery scenarios** across four processes.
- The diagnostic probes reproduced the defects above. Two initial expiry-probe attempts failed their harness assumptions because of the discovered timestamp offset. Corrected fixture evidence is retained in the verification report.
- Bounded warm public reads each returned 100/100 success. Event-list p95 was **5.17 ms**, cricket detail p95 **5.65 ms**, using loopback and in-memory fixtures. No production capacity inference follows.
- Current frontend builds/browser tests, live Redis, packaged container, PG failover/PITR and vendor lifecycles were not executed in this backend audit.

[Exact commands, counts and limitations](backend-test-verification.md)

## J. Dependency-ordered roadmap

S1 covers recoverable accounts and sessions. S2 adds staff/MFA/permissions. S3 introduces eligibility and the operational financial model. S4 completes single-bet event/result workflows. S5 specifies financial casino lifecycle and reviewed mathematics. S6 adds fiat, S7 selected custody networks, and S8 transactional notifications/realtime with a minimal delivery subset introduced when first needed. S9 addresses remaining product scope. S10 qualifies production release and then representative load.

Internal implementation, vendor procurement, compliance/licensing decisions and production verification are separate dependency tracks with explicit acceptance criteria. [Backend completion roadmap](backend-completion-roadmap.md)

## K. Exact next engineering task

**Make player onboarding and session recovery durably consistent across PostgreSQL clients and API processes.**

Acceptance requires safe concurrent expiry, exact UTC cross-driver round trips, same-account recovery after signup failure, one grant per owner across retries, compatible treatment of uninitialized legacy accounts, a populated-user migration plan, truthful private status contracts and all existing financial/casino regressions passing. Add deterministic PG tests for the newly reproduced failures. The complete scope and API/data decisions appear at the end of the roadmap.

## Final verdicts

1. **Demo backend functionality — functional core, PARTIAL product.** Demonstrated through current suites and process harnesses, with account/migration/timestamp defects and operational gaps.
2. **Real-money backend functionality — NO-GO, MISSING end to end.**
3. **Financial correctness verification — PASS for the tested PostgreSQL simulated invariants.** Production financial product, failure domains and timestamp compatibility still require work.
4. **Security and compliance readiness — NO-GO.** Core guards exist, complete security lifecycle and regulated controls do not.
5. **External provider readiness — NO-GO.** Game mock and exporter/client scaffolding only.
6. **Production deployment readiness — NO-GO.** Packaged routing, durable operational services, HA/PITR, policy and release evidence are incomplete.

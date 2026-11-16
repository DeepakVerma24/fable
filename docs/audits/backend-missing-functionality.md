# Missing, partial, broken and unverified backend functionality

Audit finalized on 16 November 2026, with source inspection and tests on 14–15 November, against `6fc8990e2023c10993e26ec83c5e1b6964b685c8`. The local source defines the available product. The matrix contains 363 feature rows with stable IDs and 15 fields, including recommended action. This is an inventory, with overlapping technical and product capabilities. Row counts are unsuitable for a completion percentage. [Machine-readable matrix](backend-gap-matrix.csv) · [Implemented routes and contracts](backend-api-inventory.md) · [Fresh execution results](backend-test-verification.md)

P0 denotes a critical release prerequisite. The single real-money eligibility entry is a future launch blocker, with current money operations disabled. P1 entries describe essential missing capabilities or confirmed failure paths. P2 identifies limited demo products and lower-priority completeness. EXTERNAL BLOCKED supplements an internal implementation status where a vendor or legal decision is needed. Absent services cannot be validated by testing unrelated generic interfaces.

## Confirmed failure paths and scope

- **Legacy user upgrade, P1.** Apply the init migration, insert one synthetic user with the original required columns, then apply player_auth. The new display_name and password_hash columns remain NULL and SET NOT NULL fails with SQLSTATE 23502. A fresh empty install succeeds. The isolated reproduction and required preflight are recorded in the financial review. Preserve migration checksums and use an explicit account recovery/backfill plan.
- **Session expiry, P1.** PrismaPlayerStore.findSession first reads an expired session, then deletes its unique ID. Concurrent readers can both observe the row. The second delete can fail after the first commits. The diagnostic log distinguishes evidence from the first timing-barrier failure. Use an expiry-filtered lookup and idempotent cleanup, with a deterministic concurrent test.
- **Interrupted onboarding, P1.** AuthService.register inserts a user, attempts the FBU grant, then opens a session in separate units of work. A grant failure can leave a registered account without a session. A later login retries the grant. Make recovery visible and durable without creating another grant.
- **Private-client contract, P1.** The wallet hook and some history consumers omit owner identity from cache keys. The pending slip renders another saved player's stake and selection before checking ownership. The server prevents submitting that request as another player. The source-confirmed display risk requires separate frontend authorization to remediate. API ownership and cache headers should be explicit. A pending retry that receives a terminal 4xx can remain marked uncertain.
- **Container route contract, P1.** Next builds /backend using API_URL with loopback default. Compose supplies NEXT_PUBLIC_API_URL at runtime. A separately networked web container reaches its own loopback. Fix the build/runtime route contract and test from an external browser through the packaged web service.
- **Process-local fallbacks, P1 deployment boundary.** Development memory identity, ledger and betting stores are deliberate alternatives. MemoryBetStore serializes one process and cannot roll back several ledger posts as a PostgreSQL transaction. Favorites remain local even with database identity. Production requires durable configuration, explicit startup validation and tested multi-instance behavior.
- **Unbounded financial reads, P1 correctness-preserving API work.** Wallet summary/history attempt a grant and hydrate the global ledger. Placement and refund also enumerate global journals. This grows cross-player data work and serializable conflicts. Introduce owner/key-scoped queries without weakening journal constraints or reading committed balances from a lagging replica.
- **Live-price acceptance, P1 before a feed.** The demo server records quoted odds and terms, but accepts no expected price/version/expiry. Its board is static. Before replacing fixtures with a changing feed, bind the accepted quote to reservation on the authoritative transaction.
- **Account security and operations, P1.** Rate buckets are per process, forwarded addresses/scheme are trusted broadly, session tokens are directly usable at rest, and no staff permissions/MFA/security-event lifecycle exists. Source review found no active financial operator endpoint guarded only by a shared secret. The necessary operator endpoint families are absent.

Source evidence for these statements appears in [API inventory](backend-api-inventory.md), [financial integrity](financial-integrity-audit.md), and the per-feature matrix. No backend application defect was repaired in this task.

## Feature-by-feature coverage

Each subsection enumerates the requested capabilities individually in the CSV. A shared explanation applies to all listed features unless the API inventory provides a narrower implemented subset.

### Authentication — PARTIAL, P1

- Player registration
- Login
- Logout
- Session creation
- Session expiration
- Current-session revocation
- Profile display-name editing

Existing evidence is POST /auth/register,/login,/logout; GET /auth/me; PATCH /auth/profile. users/sessions when configured. AuthGuard and SessionCsrfGuard on owned operations. Registration inserts user, grants FBU and saves session separately.

Missing work is Onboarding partial-failure contract, safe concurrent expiry cleanup, complete account lifecycle and security events.

Source references are `apps/api/src/auth/auth.service.ts AuthService; apps/api/src/auth/auth.controller.ts AuthController; packages/database/src/prisma-player-store.ts PrismaPlayerStore`. Test evidence is apps/api/test/player.e2e.test.ts; scripts/financial-api-integration.mjs; backend-test-verification.md diagnostic probes

Recommended work is Make onboarding durably recoverable and expiry idempotent. Preserve one grant per owner. Planned dependency stage is S1 identity and onboarding.

### Authentication controls — PARTIAL, P1

- Password hashing
- Generic login failure
- Session token generation
- CSRF protection

Existing evidence is Salted scrypt, timing-safe comparison, independent random session and CSRF tokens. Anonymous cookie/header and signed-in session/header validation. Persistence in users/sessions.

Missing work is Password-change/reset lifecycle, concurrency-limited KDF, comprehensive security audit and deployed negative tests.

Source references are `apps/api/src/auth/password.ts hashPassword/verifyPassword; apps/api/src/auth/guards.ts; apps/api/src/auth/auth.service.ts`. Test evidence is apps/api/src/auth/password.test.ts; apps/api/test/player.e2e.test.ts

Recommended work is Retain existing primitives, test boundary failures and add lifecycle controls. Planned dependency stage is S1 identity and onboarding.

### Account lifecycle — MISSING, P1

- Email verification
- Password reset
- Recovery token expiry
- Password change
- Email change
- Account closure
- Account restrictions
- Dormant account policy
- Account reactivation
- Player retention policy
- Data export
- Data deletion workflow
- Device metadata
- Device/session listing
- Bulk session revocation
- Suspicious login monitoring
- Authentication audit records

Existing evidence is No route, service, token/device/case table or authorization workflow for these capabilities. Multiple session rows per user alone provide no device management.

Missing work is Implement each lifecycle and event contract, policy and durable transitions. Applicable retention/deletion decisions require policy review.

Source references are `apps/api/src/auth/auth.controller.ts; packages/database/prisma/schema.prisma User/Session; apps/api/src/player/player.module.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Add scoped server APIs, expiring single-use token records, audit and meaningful replay/concurrency tests. Planned dependency stage is S1 identity and onboarding.

### Player and staff MFA — MISSING, P1

- TOTP enrollment
- TOTP confirmation
- Recovery codes
- Recovery code rotation
- MFA removal
- MFA lockouts
- Session step-up
- Sensitive-action reauthentication
- MFA secret encryption
- MFA replay protection

Existing evidence is No MFA service, route, encrypted-secret/recovery-code storage or permission checks.

Missing work is Enrollment confirmation, protected secrets, rate/replay limits, recovery and step-up.

Source references are `apps/api/src/auth; packages/database/prisma/schema.prisma User/Session`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Add MFA with explicit challenge purpose, expiry, one-time usage and security audit. Planned dependency stage is S2 privileged identity.

### Authentication perimeter — PARTIAL, P1

- Distributed rate limiting
- Account lockout policy
- Trusted proxy boundary
- Production secure-cookie enforcement

Existing evidence is Process Map throttles login by email, registration by forwarded address and casino by player. All proxies trusted. Cookies use request or forwarded scheme.

Missing work is Shared bounded budget, tested failure mode, trusted ingress and TLS-only production policy.

Source references are `apps/api/src/http/rate-limit.ts assertWithinRate; apps/api/src/main.ts; apps/api/src/auth/auth.controller.ts clientAddress; apps/api/src/http/cookies.ts requestIsSecure`. Test evidence is apps/api/src/http/rate-limit.test.ts; no two-replica quota test

Recommended work is Constrain trusted hops, limit by IP and account, evict buckets, add cross-process tests. Planned dependency stage is S1 identity and onboarding.

### Currency support — DEMO ONLY, P2

- FBU simulated currency

Existing evidence is FBU wallet/hold grants and bets, string integer minor units. No cash redemption.

Missing work is Real currencies, funded liabilities and external settlement are absent.

Source references are `packages/domain/src/wallet/demo-wallet.ts DEMO_CURRENCY; packages/domain/src/sportsbook`. Test evidence is packages/domain/src/ledger/ledger.test.ts; financial.postgres.test.ts

Recommended work is Retain clear denomination and prohibit conversion to real funds. Planned dependency stage is S3 financial product model.

### Currency support — MISSING, P1

- USD
- EUR
- BTC
- USDT
- Currency scales and precision registry
- FX rates and currency conversion
- Demo versus real account namespaces

Existing evidence is Only FBU is routed. USD/EUR/BTC are syntactically 3-letter simulated journal values, without a product. USDT fails 3-character validation/storage. There is no real ledger namespace.

Missing work is Asset/network/scale model, funded real accounts, FX valuation and explicit demo isolation. No public currency selection or conversion route.

Source references are `packages/domain/src/ledger/validate.ts CURRENCY_PATTERN; packages/database/prisma/schema.prisma LedgerAccount; packages/domain/src/wallet/demo-wallet.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Design additive denominations and accounting policy without treating ticker acceptance as currency support. Planned dependency stage is S3 financial product model.

### Wallet operations — DEMO ONLY + PARTIAL, P1

- Wallet creation
- Available balance
- Reserved balance
- Financial transaction history
- Bet reservation
- Bet settlement
- Bet cancellation
- Bet refund

Existing evidence is GET /wallet and /wallet/transactions; POST /demo/bets. Idempotent grant and wallet/hold accounts, transactions/entries, durable bet JSON. Internal transition permits settlement/cancellation/refund.

Missing work is GET grants, global journal reads, unbounded bet history, no authorized internal-transition API, spent-win refund needs explicit exception policy.

Source references are `apps/api/src/wallet/wallet.service.ts WalletService; packages/domain/src/wallet/demo-wallet.ts; packages/domain/src/sportsbook/bet-operations.ts`. Test evidence is financial.postgres.test.ts; hardening.postgres.test.ts; demo-bet.test.ts

Recommended work is Make read contracts pure and owned, add authorized recoverable lifecycle APIs and reconciliation. Planned dependency stage is S3 financial product model.

### Wallet product lifecycle — MISSING, P1

- Pending balance
- Frozen balance
- Withdrawal hold
- Withdrawal release
- Deposit credit
- Chargebacks
- Wallet freeze
- Wallet unfreeze
- Administrative adjustment API
- Maximum account exposure
- Operational reversals
- Independent reconciliation

Existing evidence is Generic simulated journal kinds and internal bet reversals exist, but no named product lifecycle, API, approval or reconciliation job.

Missing work is Durable operation state, postings, permissions, external reference linkage and exception handling for each feature.

Source references are `packages/domain/src/ledger/types.ts; packages/database/prisma/schema.prisma; apps/api/src/player/player.module.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Specify each state transition and journal, retain idempotency and add dual-control operations. Planned dependency stage is S3 financial product model.

### Real-money release control — MISSING, P0

- Authoritative eligibility and real-money release decision

Existing evidence is realMoney=false and simulated=true are fixed, and SQL rejects false simulated flags. No real-money routes exist.

Missing work is Before adding money, build an explicit auditable release/eligibility boundary for product, currency, jurisdiction, compliance, restrictions and user permissions.

Source references are `apps/api/src/config/env.ts loadEnv; packages/domain/src/ledger/validate.ts; init migration simulated constraint`. Test evidence is env.test.ts; ledger.test.ts demonstrate disabled mode. No live-money gate tests.

Recommended work is Keep current hard denial. Future activation requires independently verified eligibility and financial gates. Planned dependency stage is C policy gates then S3/S4 implementations.

### Fiat payments — MISSING, P1

- Payment provider registry
- Deposit intents
- Deposit lifecycle
- Payment references
- Signed payment callbacks
- Payment confirmation
- Deposit reconciliation
- Failed deposits
- Payment reversals
- Payment chargebacks
- Bank withdrawal requests
- Withdrawal authorization
- Payout submission
- Payout confirmation
- Unknown payout handling
- Duplicate payout protection

Existing evidence is No payment controller, intent/transfer/callback table or executable provider. GameProvider is mock game data.

Missing work is Implement internal payment/payout state machines, authenticated event inbox, posting linkage, approvals, unknown outcomes and reconciliation.

Source references are `apps/api/src/player/player.module.ts; packages/database/prisma/schema.prisma; packages/domain/src/providers/provider.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Implement internally testable workflows before connecting a named sandbox PSP. Planned dependency stage is S6 provider integration.

### Fiat provider connection — MISSING + EXTERNAL BLOCKED, P1

- Production payment provider connection
- Sandbox payment provider connection

Existing evidence is No verified PSP name, credential configuration, transport or webhook exists.

Missing work is Provider selection, contract, sandbox account, callback signature specification and certification.

Source references are `packages/domain/src/providers/provider.ts; .env.example`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Secure vendor access and connect against the completed internal lifecycle. Planned dependency stage is B vendor access then S6.

### Crypto custody — MISSING, P1

- Custody architecture
- Custody provider interface
- Supported networks
- Deposit address allocation
- Address ownership mapping
- Blockchain observations
- Required confirmations
- Finality policies
- Chain reorganizations
- Transaction hash uniqueness
- Network fees
- Withdrawal broadcast lifecycle
- Custody reconciliation
- Private key security boundary
- Hot/cold custody policy

Existing evidence is No chain/network/address/transaction/custody models, key manager, signer, broadcast or confirmation worker. No privileged key material inspected.

Missing work is Network-aware event identity, confirmation/finality states, reorg compensation, signing boundary, unknown broadcast recovery and reconciliation.

Source references are `packages/database/prisma/schema.prisma; packages/domain/src/providers/provider.ts; apps/api/src/player/player.module.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Define custodial responsibilities and additive durable lifecycle before any network interaction. Planned dependency stage is S7 custody integration if selected.

### Sports coverage — DEMO ONLY, P2

- Football
- Cricket
- Basketball
- Tennis
- Competition and fixture navigation
- Pre-match events
- Simulated in-play
- Event identifiers
- Event schedule display
- Market and selection display

Existing evidence is GET /sports and event routes return fixture arrays. Match data includes market statuses and cricket scorecards. No event tables.

Missing work is Persistent managed events and authoritative schedule/phase updates.

Source references are `packages/domain/src/catalog/sports.ts DEMO_EVENTS/DEMO_SPORTS; catalog/cricket.ts; apps/api/src/sports/sports.controller.ts`. Test evidence is catalog/sports.test.ts; apps/api/test/player.e2e.test.ts

Recommended work is Reuse response contracts and introduce versioned event/market storage. Planned dependency stage is S4 sportsbook lifecycle.

### Sports event management — MISSING, P1

- Esports
- Additional sports
- Event status transitions
- Market creation
- Market suspension workflow
- Market reopening
- Result recording
- Official settlement
- Provider event mapping
- Provider market mapping
- Odds normalization
- Odds versioning
- Stale-odds detection
- Feed-disconnect handling
- Odds synchronization
- Outage suspension
- Live odds ingestion
- Realtime odds delivery

Existing evidence is Only static catalog reads and ping gateway. There is no feed adapter, management route or market/result persistence.

Missing work is Durable event/market/result models, source identity, freshness, sequencing, acceptance and settlement finality.

Source references are `apps/api/src/sports/sports.controller.ts; packages/domain/src/catalog/sports.ts; apps/api/src/platform/platform.gateway.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Build versioned synthetic event pipeline first, then validate a licensed feed. Planned dependency stage is S4 sportsbook lifecycle then B feed.

### Single betting — DEMO ONLY + PARTIAL, P1

- Single placement
- Stake validation
- Minimum stake
- Maximum stake
- Fixture odds validation
- Suspended selection rejection
- Placement idempotency
- Wallet reservation and immediate demo settlement
- Bet history and receipt
- Accepted terms persistence

Existing evidence is POST /demo/bets validates 1–500 FBU stake, uses fixture terms, stores owner/key fingerprint, mutable record and immutable placement_record including original odds. Auth+CSRF, serializable commit.

Missing work is Live quote version/expiry agreement, risk approval, current-price policy, pagination and asynchronous result lifecycle.

Source references are `apps/api/src/sports/bet.controller.ts; packages/domain/src/sportsbook/bet-operations.ts; packages/database/src/prisma-bet-store.ts`. Test evidence is demo-bet.test.ts; player.e2e.test.ts; financial.postgres.test.ts; financial-api-integration.mjs

Recommended work is Preserve owner-key replay and atomically bind accepted terms to reservation. Planned dependency stage is S4 sportsbook lifecycle.

### Betting product controls — MISSING, P1

- Accumulators
- Maximum payout policy
- Cash-out
- Partial cash-out
- Resettlement
- Voiding policy
- Official result corrections
- Player exposure
- Operator exposure
- Liability limits
- Risk controls

Existing evidence is Public single route and internal settled/cancelled/refunded transitions only. No exposure tables, risk service or cash-out/accumulator APIs.

Missing work is Define product math, correction policies, durable approvals, exposure reservations and compensations.

Source references are `packages/domain/src/sportsbook/bet-operations.ts; packages/domain/src/sportsbook/demo-bet.ts; apps/api/src/sports/bet.controller.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Prioritize required single-bet risk/result lifecycle before optional cash-out and accumulators. Planned dependency stage is S4 sportsbook lifecycle plus scoped later products.

### Casino Originals — DEMO ONLY, P2

- Dice
- Mines
- Plinko
- Limbo
- Server-authoritative outcomes
- Secure simulation randomness
- Game configuration validation
- Round creation
- Round advancement
- Active Mines recovery
- Command idempotency
- Terminal enforcement
- Owned game history

Existing evidence is Five /casino/demo routes. Crypto randomInt, practice points only, versioned private/public state, player/key commands and row/transaction locks. One active Mines board.

Missing work is Financial lifecycle and product permissions are absent by design. History limited to 50, retention and operational tooling unspecified.

Source references are `packages/domain/src/casino/originals.ts OriginalRules; packages/database/src/postgres-original-sessions.ts; apps/api/src/casino/originals.controller.ts`. Test evidence is originals.test.ts; originals.postgres.test.ts; originals.e2e.test.ts; casino-api-recovery.mjs

Recommended work is Keep practice outcomes separate and preserve all replay/hidden-state tests. Planned dependency stage is Preserve simulation; S5 financial casino design.

### Casino fairness and configuration — MISSING, P1

- Configurable house edge
- Certified RTP mathematics
- Provably fair implementation
- Client seeds
- Server seed commitment
- Server seed rotation
- Server seed revelation
- Independent fairness verification

Existing evidence is Fixed published practice rules with secure draws, no commit/reveal protocol, seed storage or certification. Plinko return math differs from 99% formulas.

Missing work is Versioned independently reviewed game math and, if promised, a complete seed/verification protocol.

Source references are `packages/domain/src/casino/originals.ts ORIGINAL_GAMES and PLINKO_MULTIPLIERS`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Document exact discrete math and commission independent review ahead of wagered games. Planned dependency stage is S5 casino financial lifecycle; C certification.

### Casino financial lifecycle — MISSING, P1

- Casino stake reservation
- Casino monetary settlement
- Casino monetary cancellation
- Casino wallet locking
- Casino responsible-gambling checks
- Casino maximum payout policy
- Casino administrative limits
- Casino financial worker recovery

Existing evidence is Unused CasinoBoundary provides simulated posting helper. Routed Originals never call it and return financial:false.

Missing work is Explicit separate financial round state machine with stake/outcome/settlement linkage, locked eligibility and replay.

Source references are `packages/domain/src/casino/casino.ts CasinoBoundary; packages/domain/src/casino/originals.ts; apps/api/src/casino/originals.controller.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Design an opt-in financial integration with atomic owned journals and no conversion of historic practice points. Planned dependency stage is S5 casino financial lifecycle.

### Third-party casino — MISSING, P1

- Casino provider registry
- Game catalog ingestion
- Provider launch sessions
- Provider authentication
- Signed casino callbacks
- Bet callbacks
- Win callbacks
- Refund callbacks
- Rollback callbacks
- Provider transaction deduplication
- Provider session reconciliation
- Provider outage recovery

Existing evidence is Fixture catalog and local MockGameProvider.fetchRound only, with mode mock. No callback or launch session API.

Missing work is Provider adapter lifecycle and durable owner/session/event mapping with authenticated idempotent inbox.

Source references are `packages/domain/src/providers/provider.ts GameProvider/MockGameProvider; packages/domain/src/catalog/games.ts; apps/api/src/catalog/catalog.controller.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Connect a sandbox only after callback and reconciliation contracts exist. Planned dependency stage is B vendor access and S5/S6 integration.

### Responsible gambling — MISSING, P1

- Self-exclusion
- Cooling-off
- Daily loss limits
- Weekly loss limits
- Monthly loss limits
- Deposit limits
- Session duration limits
- Limit tightening
- Limit loosening delay
- Account restrictions
- Game restrictions
- Sportsbook restrictions
- Account closure policy
- Restriction history
- Jurisdiction-specific policies
- Concurrent limit enforcement
- Cross-session restriction enforcement

Existing evidence is Demo stake min/max and simulation disclosures exist. No player restriction or cumulative limit records/services/guards.

Missing work is Durable effective-dated policy and eligibility decisions locked with reservations, contribution semantics for corrections and reversals.

Source references are `packages/database/prisma/schema.prisma; packages/domain/src/sportsbook/bet-operations.ts; apps/api/src/casino/originals.controller.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Define windows and tightening/loosening rules and prove concurrent enforcement on the primary. Planned dependency stage is S3 eligibility and financial model.

### KYC and jurisdiction — MISSING, P1

- Identity verification lifecycle
- Age verification
- Document metadata
- Secure document storage
- Verification provider interfaces
- Verification webhooks
- Manual staff review
- Rejection and appeal
- Verification expiry
- Geolocation controls
- Jurisdiction restrictions
- VPN/proxy boundaries
- Restricted-account handling
- Compliance audit history

Existing evidence is No KYC, document, case or eligibility record, no routes or vendor adapter.

Missing work is Internal review lifecycle and secure evidence handling plus authoritative operation permissions.

Source references are `packages/database/prisma/schema.prisma User; apps/api/src/player/player.module.ts; apps/api/src/auth/auth.controller.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Build a durable decision model and verify evidence provenance before gating any money operation. Planned dependency stage is S3 eligibility and C compliance.

### AML and financial crime — MISSING, P1

- Sanctions screening
- PEP screening
- Transaction monitoring
- Source-of-funds review
- Suspicious activity cases
- Compliance decision enforcement on deposit/wager/withdrawal

Existing evidence is No screening, cases, investigations, rule evaluations or money route eligibility.

Missing work is Configurable policies, evidence provenance, restricted review, holds and audited escalation.

Source references are `packages/database/prisma/schema.prisma; apps/api/src/player/player.module.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Determine applicable requirements then enforce decisions at each authoritative operation. Planned dependency stage is C compliance and S3/S6.

### Operator backend — MISSING, P1

- Individual staff accounts
- Staff authentication
- Staff MFA
- RBAC
- Permission checks
- Staff sessions
- Player search
- Player management
- Account restriction administration
- KYC reviews
- AML reviews
- Withdrawal approvals
- Dual-control approvals
- Deposit/withdrawal monitoring
- Sportsbook management
- Casino management
- Game limit management
- Exposure monitoring
- Risk dashboard APIs
- Financial reports
- Disputes
- Support cases
- Provider monitoring
- Staff activity tracking

Existing evidence is No routed operator API or staff permission model. Foundation console and client note are development UI only. No shared-secret admin endpoint found.

Missing work is Named staff identities, least privilege, object checks, durable audited cases and dual controls.

Source references are `apps/api/src/player/player.module.ts; packages/database/prisma/schema.prisma; apps/web/src/components/foundation-console.tsx`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Build staff permissions before exposing internal financial transitions. Planned dependency stage is S2 privileged identity then feature-specific operations.

### Audit evidence — PARTIAL, P1

- Financial audit rows
- Audit-chain integrity verification
- Authentication/staff audit coverage
- External tamper-evident retention

Existing evidence is Append-only ledger and bet audit rows commit with operations. No hash chain/verifier, remote immutable archive or all-domain activity audit.

Missing work is Extend redacted event coverage and verify retention/access/chain if required. Runtime role ownership still a deployment concern.

Source references are `packages/database/prisma/schema.prisma AuditLog; packages/database/src/prisma-ledger-store.ts; prisma-bet-store.ts`. Test evidence is ledger.test.ts; financial.postgres.test.ts; hardening.postgres.test.ts

Recommended work is Retain atomic money audits and implement governed evidence export and integrity checks. Planned dependency stage is S2 privileged identity and D release.

### Notifications and communication — MISSING, P1

- In-app notifications
- Persistent notifications
- Unread count
- Mark read
- Mark all read
- Notification preferences
- Security notifications
- Payment notifications
- Betting notifications
- Verification emails
- Password-reset emails
- SMTP integration
- Delivery workers
- Delivery retry
- Delivery dead-letter processing
- Delivery status
- Notification templates
- WebSocket notifications

Existing evidence is Three static frontend notices only. No backend notification/delivery route, table or email adapter.

Missing work is Durable receipt/preferences and transactional publication with idempotent provider delivery and bounce/failure state.

Source references are `apps/web/src/components/shell/notifications.tsx; apps/worker/src/processor.ts; packages/database/prisma/schema.prisma`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Track queued, submitted and delivered separately and provide retry/redrive observability. Planned dependency stage is S1 message prerequisites and S8 delivery.

### Realtime — PARTIAL, P2

- Socket.IO gateway

Existing evidence is Unauthenticated ping -> pong echo with reflective CORS.

Missing work is Business subscriptions, authorized private rooms and operational resource controls.

Source references are `apps/api/src/platform/platform.gateway.ts PlatformGateway`. Test evidence is apps/api/test/health.e2e.test.ts has HTTP coverage; no full socket stream regression

Recommended work is Keep socket delivery outside financial authority and scope topics. Planned dependency stage is S8 durable delivery.

### Realtime delivery — MISSING, P1

- Socket authentication
- Subscription authorization
- Market updates
- Wallet revisions
- Casino events
- Notification events
- Redis pub/sub adapter
- Cross-instance fan-out
- Reconnect recovery
- Duplicate event suppression
- Event ordering
- Revision tracking
- Unauthorized subscription checks
- Connection limits
- Backpressure

Existing evidence is No implemented events beyond ping, no distributed adapter or sequence store.

Missing work is Bounded authorized channels, snapshots/deltas, gap recovery and slow consumer policy.

Source references are `apps/api/src/platform/platform.gateway.ts; packages/database/src/redis.ts`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Prove reconnect convergence and isolation before scaling live delivery. Planned dependency stage is S8 durable delivery.

### Workers — PARTIAL, P2

- BullMQ broker connection
- Graceful worker shutdown

Existing evidence is Optional broker worker, logs failed jobs and closes worker/client on signals. Idle when Redis missing.

Missing work is Redis integration, bounded shutdown timeout and fail/restart operational tests.

Source references are `apps/worker/src/main.ts main; packages/database/src/redis.ts`. Test evidence is apps/worker/src/processor.test.ts tests processor only

Recommended work is Add real broker tests with event ownership and observable failure. Planned dependency stage is S8 durable delivery.

### Background workflows — MISSING, P1

- PostgreSQL outbox
- Settlement jobs
- Retry/backoff policy
- Dead-letter workflows
- Worker job idempotency
- Business crash recovery
- Duplicate execution suppression
- Redis outage recovery
- Queue priorities
- Reconciliation jobs
- Payment jobs
- Email jobs
- Scheduled maintenance

Existing evidence is Only platform.ping permitted. Wallet/balance/ledger.mutate names explicitly rejected. No publisher/outbox/job records.

Missing work is Atomic outbox and at-least-once-safe consumers, durable ownership, retries, limits and redrive.

Source references are `apps/worker/src/processor.ts handleJob; apps/worker/src/main.ts; packages/database/prisma/schema.prisma`. Test evidence is No feature-specific implementation/test found in registered modules or schema. Existing tests cover demo core only.

Recommended work is Implement after transaction lifecycles and verify every crash boundary. Planned dependency stage is S8 durable delivery.

### Persistence and schema — PARTIAL, P1

- Migration ordering
- Constraints and foreign keys
- Unique operation keys
- Casino versioned JSON state
- Migration verification

Existing evidence is Five ordered migrations, relational core plus constrained casino JSON. Fresh chain works. Legacy auth migration lacks populated-user backfill.

Missing work is Upgrade/runbook for legacy users, drift and deployment role verification.

Source references are `packages/database/prisma/schema.prisma; packages/database/prisma/migrations`. Test evidence is migration-safety.test.ts; hardening.postgres.test.ts; originals.postgres.test.ts; current diagnostic migration probe

Recommended work is Add safe compatibility procedure and rehearsal, preserve applied migration checksums. Planned dependency stage is S1 compatibility then D release.

### Persistence operations — PARTIAL / MISSING / UNVERIFIED, P1

- Indexes and bounded queries
- Data retention
- Read models
- Backup/PITR
- Restore drills
- Replica lag policy
- Schema drift monitoring
- Production role separation

Indexes/read models and role separation are PARTIAL: primary indexes and constraint tests exist, while wallet/bets globally or unboundedly read and production role provisioning remains unverified. Data retention is MISSING. Backup/PITR, restore drills, replica-lag policy and schema-drift monitoring are MISSING in repository implementation and UNVERIFIED in any external deployment. No archive/retention/backup/replication provisioning exists in the repo. The matrix records these distinctions per feature.

Missing work is Owner paging and production data lifecycle, role and recovery checks.

Source references are `packages/database/prisma/schema.prisma; prisma-ledger-store.ts listPosted; prisma-bet-store.ts list; infra/terraform/modules/platform/main.tf`. Test evidence is Current database tests cover constraints, not high-volume plans or HA restore

Recommended work is Test restore and least privilege; avoid replica reads for authoritative balances. Planned dependency stage is D release; query tuning after functionality.

### Deployment — BROKEN, P1

- Standalone frontend-to-API routing

Existing evidence is Build rewrite reads API_URL; runtime Compose supplies NEXT_PUBLIC_API_URL. Default is web-container loopback.

Missing work is Correct routing contract and production-like container integration test.

Source references are `apps/web/next.config.ts apiOrigin; docker-compose.yml web.environment`. Test evidence is No container-topology smoke present

Recommended work is Verify /backend through separately networked containers, cookies and failure envelope. Planned dependency stage is D release.

### Infrastructure and reliability — PARTIAL, P1

- Connection pool budget
- API latency metrics
- Worker throughput metrics
- Load shedding
- Distributed tracing
- Alerts
- Readiness
- Container hardening
- CI/CD release controls
- Secret management
- HA
- Backup and disaster recovery
- Deployment rollback
- Incident response

Existing evidence is Independent pools, health/default metrics, optional OTel/Sentry, multi-stage builds and CI. Terraform is resource-free. Readiness skips absent dependencies.

Missing work is Per-route latency/waits, bounded pools, configured telemetry, private hardened topology, actual recovery/release controls.

Source references are `packages/database/src/prisma.ts; apps/api/src/health/health.controller.ts; packages/observability/src; .github/workflows/ci.yml; infra/terraform/modules/platform/main.tf; Dockerfiles`. Test evidence is observability.test.ts; health.e2e.test.ts; existing CI. No load/failover/container validation.

Recommended work is Implement measurable release gates and rehearse recovery on the intended deployment. Planned dependency stage is D release engineering.

### Security review — PARTIAL + UNVERIFIED, P1

- Object-level authorization
- SQL injection defenses
- Input validation
- CSRF and CORS review
- Session fixation/hijacking review
- Sensitive logging
- Webhook authentication
- Dependency advisory freshness

Existing evidence is Inspected routes use owner checks, parameters and validation; no active webhook exists. Tokens raw in session storage. Logs redact selected headers. Three advisory records checked separately.

Missing work is Security regression/fuzz review, deployed ingress/session controls and approved complete dependency scan.

Source references are `auth/guards.ts; auth/password.ts; configure-http.ts; http/zod-validation.pipe.ts; packages/database/src; pnpm-lock.yaml`. Test evidence is player.e2e.test.ts; zod-validation.pipe.test.ts; individual dependency reachability review

Recommended work is Test actual exposed boundaries, fix confirmed defects and document reachable advisory decisions. Planned dependency stage is S1/S2 plus D release.

### Frontend contracts — BROKEN + PARTIAL, P1

- Identity-scoped private response cache
- Pending bet owner privacy
- Logout failure contract
- Non-JSON upstream error contract
- Durable terminal operation lookup

Existing evidence is Browser uses ownerless wallet/history keys, displays pending before owner test, parses JSON before status and retains uncertain retries. Server submission owner checks exist.

Missing work is Backend no-store/private and operation status contracts plus separately authorized client remediation.

Source references are `apps/web/src/components/shell/use-session.ts; apps/web/src/components/bet-slip.tsx; apps/web/src/lib/api-client.ts; apps/web/src/lib/bet-placement.ts`. Test evidence is No targeted cross-account cache/HTML error regression found; source evidence in backend-api-inventory.md

Recommended work is Define backend contracts now; add explicit browser isolation and uncertain-result tests in a later authorized change. Planned dependency stage is S1 contracts; frontend changes separately authorized.

### Discovery persistence — PARTIAL + DEMO ONLY, P2

- Favorites
- Recently played
- Catalog/provider collections
- Promotions

Existing evidence is Favorites Map plus client storage, browser-local recently played, authored catalog/promotions. No promotion redemption or provider feed.

Missing work is Persistent preferences, synchronized history and explicit promotion lifecycle if enabled.

Source references are `apps/api/src/favorites/favorites.service.ts; packages/domain/src/catalog; apps/api/src/promotions`. Test evidence is player.e2e.test.ts; no replica persistence test

Recommended work is Persist preferences with ownership and distinguish preview labels from executable providers. Planned dependency stage is S9 product completion.

## Reproduced timestamp compatibility defect

TIME-001 is BROKEN/P1 in the non-UTC audit database session. Native pg and Prisma disagreed by 5½ hours on a fixed absolute expiry. A Prisma-only round trip masked the storage offset. Explicit UTC on the probe connection corrected both directions. Require cross-driver and default-timestamp tests and a deployment timezone contract. Detailed values and scope appear in [financial integrity](financial-integrity-audit.md#reproduced-database-session-timezone-defect).

## Verification limits

The requested feature families have no payment, custody, KYC/AML, MFA, responsible-gambling, staff, email or business realtime tests because their implementations are absent. Current backend suites exercise implemented simulation and infrastructure foundations. Passing those suites gives no vendor integration or regulated-product readiness claim. Actual financial invariants are tested against real PostgreSQL and separate API processes as detailed in the verification report.

Current SQL runtime role provisioning, PostgreSQL failover, restore, Redis broker operation and packaged container routing were not exercised. Dependency review checked three public advisories and the lockfile, with no complete fresh inventory scan. The prior full registry scan was rejected by automatic approval review because it would transmit repository dependency metadata. That action was not retried during this audit.

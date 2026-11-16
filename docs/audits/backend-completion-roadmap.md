# Backend completion roadmap

Based on the 15 November 2026 code and execution audit at `6fc8990`. The modular monolith, immutable ledger, durable demo betting and nonfinancial Originals should be reused. The nine audit documents describe a tested simulation foundation with substantial missing product services. This roadmap completes backend functionality before a dedicated performance programme. [Gap matrix](backend-gap-matrix.csv) · [Financial review](financial-integrity-audit.md)

## Dependency order and work ownership

**A. Internally implementable work** comprises S1, S2, the internal contracts in S3–S7, S8 and scoped S9. Each can use deterministic controlled providers in tests while retaining accurate demo/sandbox labels.

**B. Provider-dependent work** comprises PSP, custodian, licensed odds/game feeds, identity/screening services and operational email. Procurement, credentials, signed callback specifications, settlement statements, rate limits, failure semantics and sandbox access are external prerequisites. No such provider is connected today. Vendor choice must not be fabricated from preview labels.

**C. Compliance/licensing work** runs as a decision track from the start. Determine intended countries, products, operator/custodian responsibilities, licensing, applicable age and identity evidence, exclusion and limit policies, financial-crime review, data retention, reporting, independently reviewed game mathematics and testing approvals. Those decisions define eligibility and release requirements. A completed internal case workflow alone does not constitute verified identity or licensing.

**D. Production verification/release engineering** proceeds alongside features and culminates in S10. It includes deployment topology, restricted database roles, UTC/session compatibility, backups, failover, signed/reproducible artifacts, operational ownership and explicit acceptance of residual risk. Scale tests follow a functionally complete candidate.

## S1 — Recoverable account lifecycle and session correctness

- **Goal and exact scope.** Make interrupted signup recoverable, expiry idempotent across processes, session timestamps consistent and account security events durable. Implement verified email and password-recovery lifecycle with single-use, purpose-bound, expiring tokens, explicit password/email change and revocation semantics. Distinguish mailbox delivery from queue acceptance.
- **Reuse and services.** Reuse AuthService, AuthController, PrismaPlayerStore, existing scrypt helpers, session/CSRF guards and the idempotent DemoWallet grant. Define authoritative initialization state rather than issuing credits during read APIs. Expose no arbitrary account/balance writer.
- **Database work.** Add durable onboarding/token/security-event records and appropriate expiry/owner indexes. Review a populated-init migration compatibility runbook before altering existing required columns. Store protected token digests. Enforce a documented UTC connection contract across Prisma/native pg and test externally populated timestamps.
- **APIs.** Define retry/status for account initialization, email confirmation, reset request/consume, password/email change and owned session listing/revoke. Keep messages generic where account enumeration is a concern. Use CSRF and step-up for sensitive authenticated operations.
- **External dependencies.** Internal token and event logic is testable independently. Deliverable email requires a selected provider and a durable delivery record. Legal retention/deletion decisions gate account deletion policy.
- **Financial invariants.** Exactly one FBU opening grant per owner, no grant from a wallet/history GET, no money status inferred from session creation and no discarded uncertain write identity.
- **Required tests.** Force failure before/after user creation, grant and session insertion. Retry from two API instances and verify one expected posting set. Race expired lookups and bulk revocation, test timestamp round trips between both adapters with UTC and non-UTC server settings, and reject reused/expired/wrong-purpose recovery tokens. Assert security events and truthful failure responses.
- **Acceptance and deliverables.** All existing financial/casino regressions pass. A lost signup response has a documented same-account recovery path. Expired sessions produce an authentication rejection, never an internal missing-row error. Token lifetimes agree across SQL and application readers. Deliver migrations, versioned API contracts, unit/PG/process tests and an operator recovery note.

## S2 — Individual operators, MFA and accountable actions

- **Goal/scope.** Implement individual staff identity, MFA/step-up, role and permission checks, session control and read-only player/case lookup. Extend the existing player account model only where responsibilities are explicit. Add immutable staff/security audit coverage before privileged mutations.
- **Reuse/services.** Authentication primitives, AuthGuard design, Zod validation and audit persistence. Add staff services and permission guards. The unused developer console supplies no backend authorization.
- **Database/APIs.** Staff identities, role grants, encrypted MFA enrollment state, hashed recovery codes, challenge/replay records, permissions and cases. New staff enrollment/challenge/session/role and scoped player-search APIs. Every permission and object scope must be server-enforced.
- **Dependencies.** Identity foundation, key management, access owner and approval policy. Compliance case structures will use these identities.
- **Financial invariants.** Staff cannot directly edit financial history. Administrative correction and payout approval require distinct permissions and explicit dual control where selected.
- **Tests and exit.** Negative role/object tests across operators, MFA recovery/rotation/removal/lockout, one-time challenge and revocation concurrency, immutable evidence and secret redaction. Deliver access matrix, reviewed role grants and tests before exposing internal financial transitions.

## S3 — Authoritative eligibility and operational wallet product

- **Goal/scope.** Implement account restrictions, self-exclusion/cooling-off, limits and effective-dated changes, wallet freeze/holds, currency/account identity, authoritative operation status, bounded history and independent reconciliation. Define real-money account isolation before considering external funding.
- **Reuse/services.** Reuse Ledger/PrismaLedgerStore, account fences, deferred constraints, scoped idempotency and current FBU line builders. Add eligibility, operation and reconciliation services with explicit policies.
- **Database/APIs.** Add asset/network/scale and ledger-account namespace policy, restrictions, limit windows/contributions, operation/hold records, reconciliation watermarks/cases. Add owner balance/history/detail and operation-status APIs plus authorized policy/correction workflows. Migrate query contracts compatibly with accounts whose user_id is currently unset.
- **Dependencies.** S1/S2 and jurisdiction-specific policy decisions. Deposit limits become operative when payment lifecycle exists. Loss limits require agreed treatment of voids, refunds and corrected results.
- **Financial invariants.** Eligibility/limit checks lock and commit with reservation. Committed balances remain primary-derived. One operation maps to one intended posting set. No FX rate/scale inferred from a three-letter ticker. FBU and practice points never fund real accounts.
- **Tests and exit.** Two-process races across sessions and unique keys, restriction changes during acceptance, tightening/loosening delay, limit rollovers and compensation. Compare scoped queries to full immutable replay. Reconcile accepted/terminal states and orphan exceptions. Deliver contracts, policies, migrations, real-PG regressions and independent reconciliation evidence.

## S4 — Complete single-bet event and result lifecycle

- **Goal/scope.** Persist events, competitions, markets, source mappings, versions, suspension and official results. Bind accepted quote/price/version/expiry and exposure policy to reservation. Implement authorized acceptance, cancellation, voiding, settlement, resettlement/corrections and held-bet recovery.
- **Reuse/services.** Current four-sport response contracts, cricket domain types, stake/payout helpers, DemoBetOperations and PrismaBetStore. Keep immutable placement replay and scoped ledger keys. Replace static quotation only after a durable source is defined.
- **Database/APIs.** Event/market/quote/result versions, bet-leg terms, exposure decisions and correction identities. Add read models and operator/source ingestion, operation lookup and result-processing contracts. Add typed timestamps/cursors for existing histories.
- **Dependencies.** S2/S3 plus feed/result policy. A deterministic provider simulator can exercise ordering and outage handling before vendor access. Real feed wiring is track B.
- **Financial invariants.** No accepted stale/suspended quote, no duplicate official settlement, no untracked negative compensation. A correction records a new version and journal/case. A changed request never reuses a prior placement identity silently.
- **Tests and exit.** Out-of-order, duplicate and stale feeds/results, price mismatch, outage suspension, rejected risk/exposure, concurrent result/cancel, lost commit acknowledgements and replay after restart. Exit when a complete single-bet flow reconciles to official input under all failure cases. Accumulators and cash-out require separate scoped follow-on policy/math reviews.

## S5 — Financial casino lifecycle and reviewed game contracts

- **Goal/scope.** Define a separate wagered-round lifecycle for any future funded Originals and third-party provider sessions. Review each game's discrete mathematics and limits. Preserve current nonfinancial rooms and recovery.
- **Reuse/services.** OriginalRules, durable command/revision store and public/private state separation can inform the new lifecycle. The unused CasinoBoundary is only a journal submission helper. Reuse financial idempotency and guards after an explicit accounting design.
- **Database/APIs.** Financial round intent, asset, stake, reservation/result/settlement references, cancellation policy and operator controls. Version game configuration and any promised seed commitment/rotation/revelation scheme. Add authenticated launch and provider-event APIs with private session mappings.
- **Dependencies.** S2/S3, certified/reviewed game requirements, maximum exposure, approved provider specifications and track C decisions.
- **Financial invariants.** Outcomes remain server-authoritative. Reserve and settle atomically or use a durable recoverable state machine. No retroactive conversion of past practice scores. Every command/revision can be replayed without another debit.
- **Tests and exit.** Exact math/bounds tests, locked limits, forced failures at every transition, concurrent callbacks/actions, duplicate win/refund/rollback, provider outage and reconciliation. Any fairness claim requires an independently reproducible verifier and review. Deliver design, APIs, migrations and evidence prior to real wagering.

## S6 — Fiat funding and payout lifecycle

- **Goal/scope.** Implement deposit intent/status/reference, verified callbacks, confirmations, reversals/chargebacks, withdrawal request/hold/approval/submission/confirmation and unknown payout handling.
- **Reuse/services.** Immutable ledger, eligibility, operator permissions, idempotency and outbox foundation. Add payment state machine and provider-specific transport adapters.
- **Database/APIs.** Provider/config identity, payment/payout operations, callback inbox with uniqueness, external references, approvals and reconciliation records. Owner deposit/withdrawal/status routes and narrowly scoped provider callback endpoints.
- **Dependencies.** S2/S3, track C approvals, PSP contract/sandbox and statement format. S8 delivery primitives must exist before a workflow depends on asynchronous dispatch.
- **Financial invariants.** A verified external confirmation credits once. A timeout retains unknown status and original provider key. Payout is never resubmitted as a fresh transfer solely because an acknowledgement is missing. Reversal uses compensating journals and controlled exceptions.
- **Tests and exit.** Signature/expiry/replay negatives, out-of-order/duplicate callbacks, sandbox lifecycle, crash before/after send, duplicate approval, reconciliation mismatch and redrive. Deliver provider evidence, settlement reconciliation and operational runbooks. No production connection is implied by the internal simulator.

## S7 — Crypto custody, only for selected networks

- **Goal/scope.** Address ownership, chain observations, confirmations/finality, reorg handling, fee and asset scales, withdrawal authorization/broadcast/confirmation and custody reconciliation.
- **Reuse/services.** Payment operation identity, journal and restriction primitives. Add custody/chain services behind a defined key-security boundary.
- **Database/APIs.** Network+asset identity, allocated addresses, observations keyed by network/transaction/output or log identity, confirmation checkpoints, replacement/broadcast identifiers and fees. Owned address/status APIs and validated custodian callbacks.
- **Dependencies.** Custody responsibility and licensing decisions, selected provider/network access, key management and signing policy. Network semantics must be explicit.
- **Financial invariants.** Credit only at the approved confirmation/finality state, represent reorg reversals and block duplicate credit. A broadcast timeout remains unknown until reconciled. Signing keys must never enter browser or ordinary API persistence.
- **Tests and exit.** Controlled network/testnet or approved sandbox observations, reorg/duplicate/log-index cases, fee changes, nonce/UTXO and unknown broadcast recovery as applicable, custodian statement matching and separation of duties. Deliver network-specific evidence and incident/restore procedures.

## S8 — Transactional delivery, notifications and realtime

- **Goal/scope.** Atomic outbox, inbox/consumer deduplication, retries, DLQ/redrive, durable notifications/preferences/read state, email delivery tracking and authenticated versioned socket subscriptions.
- **Reuse/services.** BullMQ process, Redis factories, PlatformGateway scaffold, existing metrics/logging. Producers write outbox rows in the same DB transaction as business events. Consumers own idempotent effects.
- **Database/APIs.** Outbox/inbox, processing leases/checkpoints, delivery attempts/receipts, notification/read/preferences and snapshot sequence storage. Owned notification/read APIs and subscription contracts. Distinguish queued, sent, delivered and bounced.
- **Dependencies.** Stable event identities from S1–S7 and selected messaging vendors. Build a minimal subset when an earlier sprint first needs it.
- **Financial invariants.** A duplicated job cannot duplicate a ledger effect. Redis never becomes the balance authority. Private wallet updates point to a committed revision and primary status.
- **Tests and exit.** Real Redis worker restart, crash around publish/ack, poison messages, retry bounds, redrive, cross-instance sockets, unauthorized topics, slow consumers and reconnect gaps. Deliver traceable receipt state, fan-out tests and backlog runbooks.

## S9 — Remaining scoped player and operator functionality

- **Goal/scope.** Durable favorites/recent history, retention/export tooling, support/dispute cases and reporting. Add accumulators/cash-out or additional sports only after product-specific acceptance policy and math are approved.
- **Reuse/services.** Current catalog and player APIs, session ownership, staff cases and journal-derived read models.
- **Database/APIs.** Owned preferences/history, governed reporting snapshots and case evidence. Optional products need dedicated durable operation models.
- **Dependencies/invariants.** Stable core lifecycles and retention policy. Reporting reconciles to a journal watermark and cannot change posted history.
- **Tests/exit.** Restart/replica preference consistency, owner isolation, retention exceptions, report reconciliation and signed-off product rules. Deliver only accepted product scope.

## S10 — Production qualification and controlled release

- **Goal/scope.** Package and verify web/API networking, transaction pooling, TLS/perimeter, least-privilege secrets/roles, migrations, HA/PITR, observability/alerts, rollback, incident ownership and final provider/licensing evidence.
- **Reuse/services.** Existing Linux/Windows CI, PG regression and process harnesses, Dockerfiles and telemetry foundations. Terraform currently provides no actual infrastructure.
- **Database/APIs.** Deployment configuration, backup/archive ownership, migration preflight/roll-forward strategy and accurate readiness. No product API rewrite is required.
- **Dependencies.** Functionally complete agreed scope, external evidence and approved policy controls.
- **Financial invariants.** Zero unaccounted acknowledged effects, same-key unknown-response recovery, no eligibility bypass during failover and no direct financial-history repairs.
- **Tests/exit.** Real pooler timezone/prepared statement tests, HA promotion/fencing, timed restore with independent reconciliation, packaged browser route and CSP/secret checks, complete dependency/image review and canary rollback. Then execute representative load/soak with separate socket/RPS/TPS budgets. Publish exact candidate, dataset, environment, error/latency distributions and signed release decision. No target throughput is claimed by this audit.

## Single immediate implementation task

**Make onboarding and session recovery durably correct across PostgreSQL clients and API instances.** This is S1's first bounded work item, ahead of broad feature expansion.

1. Add a deterministic regression for two reads of an expired session. Both requests must reject authentication safely and cleanup must be idempotent.
2. Define and enforce UTC timestamps for both Prisma and native pg. Round-trip fixed instants, defaults and expiry across both drivers and a non-UTC server without offset. Never depend on the operating system's timezone as a security boundary.
3. Define persisted onboarding progress or an atomic grant/session unit of work. On injected database failure or a discarded response, retry must recover the existing player and exactly one opening grant. Avoid a mandatory new account and duplicate credit.
4. Keep wallet/history reads free of grant side effects only after the legacy uninitialized-account path is covered. Add explicit private response caching and owner-qualified operation status contracts.
5. Add a populated-user migration preflight and recoverable identity backfill plan, preserving all existing applied SQL checksums and financial history.
6. Pass current lint/typecheck/build, 89 passing backend tests, two-process finance and five casino recovery scenarios, then the new targeted failure tests against real PostgreSQL. Deliver only authorized backend and contract work, with any frontend implementation separately scoped.

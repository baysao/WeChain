# WeChain

*   **Author:** AN PHÚ WeChain team (drafted via /egm-draft from concepts_brief.md + PLANNING.md v2)
*   **Status:** Draft
*   **Date:** 2026-11-11

--------------------------------------------------------------------------------

## Overview

WeChain is a private blockchain Layer 1 for the AN PHÚ holding ecosystem, built
on a private Stellar network (stellar-core). It gives five business blocks —
An Phú VIFC (WeRWA Platform, ROVELA, Keiretsu Capital, Sapien Fund), An Phú
Holding (VNeRM, IP Platform, Data Center, Energy), An Phú Media (livestream and
donations), AICap (robot manufacturing and Robot Shop), and Deti (green finance,
agri-food traceability) — one shared transaction infrastructure where today
each block runs its own isolated systems with no common source of truth.

The design delivers: a central token (WEC) issued natively on the network; a
two-plane API gateway that ecosystem apps call instead of touching the ledger;
asset tokenization (IP, energy certificates, RWA); hash-anchored traceability
for agri-food supply chains; and external verifiability through periodic
hash anchoring on BSC. The trust architecture was stress-tested through a
six-lens review: the design keeps the chain but adds hard validator-distribution
gates before any consumer value moves, and states plainly what the ledger does
and does not protect against.

## The Problem

The AN PHÚ ecosystem has no shared transaction layer. Each block solves
payments, asset records, and audit trails separately: WeRWA, donations, Robot
Shop, and green finance each maintain their own balances; Deti's traceability
records live in mutable databases no partner can independently verify; the
IP Platform and energy certificates have no place to be issued and tracked
on a neutral record. Building on a public chain was rejected because the
consortium needs a closed validator set of trusted partners, full control over
asset issuance, and near-zero transaction fees. Building nothing keeps the
reconciliation and trust gaps.

The chosen solution is a private Stellar network operated initially by Holco
(the operating unit), with hard gates that decentralize validators before
consumer-facing value goes live. Consumers never interact with the chain
directly — ecosystem apps do, through the gateway.

## Goals

*   One settlement layer for all five blocks, with a central token (WEC) usable
    inside the ecosystem at near-zero transaction cost.
*   Asset tokenization on-chain: IP licenses, energy certificates, and RWA
    instruments issued with pinned authorization flags per asset class.
*   Hash-anchored, append-only traceability for Deti's agri-food supply chain,
    with corrections recorded as new events (never edits).
*   External verifiability: periodic hash anchoring on BSC from phase 2, so
    partners and outsiders can verify record integrity without network access.
*   Trust-architecture gates met before consumer launch: ≥2 validators
    operated by legal entities outside Holco, validators across ≥2 failure
    domains, and written legal sign-off of the WEC consumer model.
*   Full five-block coverage across the phase plan (WeRWA and Robot Shop in
    phase 2, Deti traceability in phase 3, IP/energy/RWA and Donate/Media in
    phase 4).

## Non-Goals

*   No public trading or listing of WEC on any exchange.
*   No fiat on/off-ramp (VND conversion) within this design.
*   No cross-chain operation beyond periodic BSC hash anchoring.
*   No outside participation in consensus until the validator-distribution
    gate admits legal entities by agreement.
*   No user-to-user WEC transfers for consumers until the legal gate approves
    that specific flow (the points-safe fallback profile is non-transferable).
*   No protection against the network operator: the ledger defends against app
    teams and outsiders, not against Holco (stated, not hidden).

## Open Questions

*   **Holco legal identity**: what entity is Holco, its relation to the
    holding, its team — required to fill the Actor Map before phase 1.
*   **WEC monetary policy values**: supply cap, mint approval flow, initial
    distribution, VND backing — policy document is a phase-1 prerequisite,
    separate from the legal question.
*   **Legal frame**: reward points (non-transferable) versus a licensed
    digital-asset model under Law 71/2025/QH15 — decided in writing before
    phase 2.
*   **Gateway language**: Node versus Go — decided after the two-plane
    deployment-unit boundaries are fixed, before phase 1 sprint 1.
*   **Explorer candidate**: which open-source explorer runs against a private
    Horizon (StellarExpert is commercial, not OSS) — verified in /paul:discover.
*   **Cross-app identity**: one custodial wallet per human across all apps, or
    per-app wallets — decided before phase 1; affects KYC dedup and balances.
*   **Backup node quorum role**: inside or outside the quorum set, and exact
    threshold weights — output of /paul:discover (blocking input to phase 1).
*   **Chain-halt degraded mode**: how WeRWA payments and Deti flows behave when
    quorum is lost (correlated 2-node loss is the realistic scenario) — policy
    decided before phase 1 production.

## Technical Plan (Architecture)

### Components

| Component | Role | Notes |
|---|---|---|
| stellar-core ×5 (+1 standby) | Consensus nodes of the private network | Closed quorum; validators spread across ≥2 cloud accounts/regions from phase 1; distribution gate adds ≥2 validators operated by entities outside Holco before phase 2 |
| Horizon | Ledger REST API | Private deployment; the only ledger read/write path the gateway uses |
| History archive backend | Node catch-up and DR | S3-compatible storage; required in every environment; wipe-and-rejoin drill is a phase-1 test |
| Gateway Plane A (ledger proxy) | Stateless payments/trace passthrough | Holds no PII and no keys; horizontally scalable; HA multi-instance |
| Gateway Plane B (custody/identity) | KYC store + custodial wallet keys + escrow holds | Isolated network zone; separate deploy cadence and credentials; KMS-backed signing |
| Gateway DB | App/user/escrow state | Postgres; KYC data lives here, never on the ledger |
| KMS / Vault | Issuer and admin key custody | Multi-sig thresholds on all admin accounts; HSM migration at phase 5b |
| BSC anchoring job | External verifiability | Publishes ledger block hashes to BSC on an hourly/daily cadence from phase 2 |
| Admin console + explorer | Holding operations UI | Explorer self-hosted (OSS candidate verified against private Horizon); console follows the SAP-adapted design system |

### Data Flow

```mermaid
flowchart LR
    Apps["Ecosystem apps<br/>(WeRWA, Shop, Donate, Deti)"] -->|JWT + idempotency key| A["Gateway Plane A<br/>ledger proxy"]
    A -->|REST| H["Horizon API"]
    A -->|hold ops| B["Gateway Plane B<br/>custody/identity"]
    B -->|sign via| K["KMS / Vault"]
    B -->|escrow hold / KYC| DB[("Gateway DB")]
    A -->|tx| L["Stellar network<br/>5 validators"]
    L -->|archive| AR[("History archives")]
    L -.->|block hash| ANC["BSC anchoring job"]
    ANC -->|hash tx| BSC[("BSC public chain")]
    L -->|events| WH["Webhook dispatcher<br/>HMAC-signed"]
    WH -->|callbacks| Apps
```

### Ledger Mechanics

- **WEC** is a native asset issued by the holding issuer account; transfer,
  trustline, and freeze operations need no contract. Authorization flags
  (AUTH_REQUIRED / AUTH_REVOCABLE / AUTH_CLAWBACK / AUTH_IMMUTABLE) are pinned
  per asset class before genesis — they are a one-way door.
- **Memo grammar v1**: one 28-byte memo field, versioned (type tag + version
  byte + reference), namespaced per app. Settlement and trace both use it;
  the grammar is a cross-app contract fixed before any integration.
- **Traceability records**: the chain stores only a hash of the canonical
  payload; the payload lives in a named off-chain store (owner, schema,
  retention defined in phase 3). Corrections are append-only events.
- **Escrow**: phases 1–2 use custody-plane holds with multi-sig release
  (off-chain); Soroban escrow arrives in phase 4 behind an external contract
  audit.

### Deployment Environments

- **Local**: Docker Compose — 3-node network, Horizon, archive backend, both
  gateway planes, gateway DB, dev KMS, monitoring, seed data.
- **Staging**: 5-node network with the production quorum shape on cloud;
  kept production-like permanently; Soroban contracts pass staging checks
  before merge (not public Testnet).
- **Production**: 5 validators + 1 standby across ≥2 cloud accounts/regions;
  moves to the holding Data Center via rolling migration at phase 5a (new
  nodes join as synced replicas, quorum shifts gradually, cloud nodes retire
  one by one with a warm rollback window); HSM + GitLab CI at phase 5b.

### Enforced Boundaries

- Apps authenticate with per-app JWTs (JWKS verification, rotation, revocation
  SLA); member backends use mTLS + API key; admin endpoints require mTLS plus
  on-chain multi-sig.
- KYC and personal data never reach the ledger; memos carry hashes and codes
  only, enforced by gateway validation on /trace and /payments writes.
- Consumer value does not move before the two phase-2 gates (legal sign-off;
  validator distribution) are passed in writing.
## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| **Hyperledger Besu + QBFT** | Fits the permissioned requirement, but every token and asset rule becomes a Solidity contract the internal team must write, audit, and maintain — exactly the audit burden the native-issuance choice avoids. Rejected during ideation on chain-vs-chain criteria. |
| **Cosmos SDK appchain** | Designed for public networks with staking; a permissioned deployment fights the framework. Contracts are Go, not Solidity — no advantage over Stellar, more unfamiliar machinery. Rejected during ideation. |
| **Geth fork / private Polygon-style chain** | Fast to start, but no vendor support for private-network operations; every bug is self-inflicted. Rejected during ideation. |
| **Postgres + hash-chained append-only audit table** | The baseline all six review lenses demanded be compared and the plan never had. Honest assessment: it delivers the same trust model as the current design at a fraction of the cost, because one operator runs every validator. Kept as the designated fallback: if /paul:discover shows private Stellar operations exceed its go/no-go threshold, the gateway lands on this path and the chain is revisited when external validators exist. Not chosen as primary because the ecosystem is committed to the chain path with gates, and the gateway design makes this swap cheap (apps never touch the ledger). |
| **Immutable-ledger database (immudb class)** | Middle option between Postgres and a chain: cryptographically verifiable append-only history without consensus operations. Rejected as primary — it still has no multi-party validator story, no native asset issuance, and no ecosystem tooling; it gains little over the Postgres fallback while adding an unfamiliar storage engine. |
| **Private-chain-as-a-service / tokenization platform** | Vendors (BaaS platforms, Tokeny-class) would cover the phase-4 RWA scope and remove the specialist-operations burden. Rejected: recurring vendor fees at consumer-payment volumes, data leaves the holding's infrastructure, and the consortium's control requirement (closed validator set, issuance authority) cannot be expressed in their models. |
| **Public Stellar + anchor** | Public fees are already negligible, so the fee rationale does not hold; the custodial gateway keeps consumers off-chain anyway. Rejected: no closed validator set, transaction graph fully public, and issuance control shared with the public network — the consortium's non-negotiable requirements. |

## Detailed Implementation

Code lives in `apps/wechain/` after `/seed launch` graduates this design and
initializes PAUL there. Paths below are relative to that app root. The
implementation list is unified across phases; each file states its phase and
rationale. Decisions still owned by the user (gateway language, custody
account model) are marked **[OWNER]** — they gate the files that depend on
them and are resolved in `/paul:discover` or chat before the dependent files
are written. No code in this document; schemas and interfaces only.

### Phase 0 — Specification package (blocking inputs, no code)

| File | Rationale |
|---|---|
| `docs/projects/wechain/PLANNING.md` (update) | Fill Actor Map legal entities (Holco identity, VNeRM, Ap Dramas), WEC monetary policy values (cap, mint flow, initial distribution), issuance flags per asset class — every genesis-level decision lives here before any infra file |
| `docs/projects/wechain/wechain.md` (new) | This design document, finalized (Step 6 of drafting) |
| `infra/network/quorum-spec.md` | Output of /paul:discover: quorum-set shape, threshold weights, backup-node role, go/no-go verdict — blocks all phase-1 network files |
| `infra/network/genesis-config.yaml` | Genesis template: protocol version, WEC issuer account, initial distribution, fee config — wrong genesis on production is a chain restart |
| `infra/network/passphrase-policy.md` | Per-environment network passphrases (dev/staging/prod) — safety-critical, named artifact |
| `docs/projects/wechain/custody-design.md` **[OWNER: custody account model]** | Custodial wallet system design: key derivation, sequence-number management under concurrent signing, base-reserve funding (sponsorship vs funded), hot-float cap, compromise cascade — the extinction-event component gets a real document with a named owner |

### Phase 1 — Network + WEC + Gateway (internal-only)

| File | Rationale |
|---|---|
| `infra/docker-compose.dev.yml` | Local environment: 3 stellar-core nodes (per-node ports), Horizon, archive backend, both gateway planes, gateway DB, dev KMS, monitoring, seed data — one command up |
| `infra/stellar-core/node-{1,2,3}.toml` (+ production template ×5) | Node configs bound to the quorum spec; staging runs the production 5-node shape |
| `infra/horizon/horizon.env` | Private Horizon pointed at the archive backend and core network |
| `infra/archive/` (bucket layout + integrity-check script spec) | History archives are the unbootable-without-it component; integrity check is a phase-1 test |
| `k8s/` (K3s manifests: validator StatefulSet, Horizon, Plane A Deployment ≥3 replicas, Plane B Deployment in isolated namespace, monitoring stack) | Production/staging orchestration; Plane A stateless and scaled out, Plane B in its own namespace with separate service account |
| `gateway-plane-a/` (service skeleton **[OWNER: language]**): `routes/payments` (POST + `GET /payments/{id}` + `GET /payments?ref=`), `routes/trace`, `middleware/idempotency`, `middleware/jwks`, `errors/taxonomy` | The most important endpoint gets its read paths and idempotency contract first; error taxonomy maps Stellar transaction outcomes to gateway codes |
| `gateway-plane-b/` (service skeleton): `users/kyc-flow`, `wallets/key-derivation`, `wallets/sequence-manager`, `wallets/reserve-funder`, `escrow/hold-service`, `kms/signing-client` | Custody plane implements the custody-design doc; sequence management is the classic Stellar custodial failure mode |
| `gateway-db/migrations/001_users_kyc.sql`, `002_wallets.sql`, `003_escrow_holds.sql`, `004_webhooks.sql`, `005_idempotency_keys.sql` | Schema before service code; KYC fields defined with encryption-at-rest and retention columns per Decree 13/2023 obligations |
| `webhooks/dispatcher` + `webhooks/signing` | Subscription CRUD, HMAC-signed payloads, bounded retry, dead-letter store, queryable delivery log — the real reliability contract with apps |
| `memo-grammar/spec.md` + `encode` + `decode` + conformance test | Versioned 28-byte grammar (type tag + version byte + reference, namespaced per app) fixed before WeRWA and Deti both claim the field |
| `admin-cli/` (`member`, `account`, `issuance`) | Minimal ops core in phase 1 (production readiness) — holding must operate accounts before the console exists |
| `monitoring/` (prometheus rules, grafana dashboards, numeric block-lag alert threshold, correlation-ID log pipeline) | Quality gate "quorum health liên tục" needs numbers, not adjectives; correlation-ID ties app intent → gateway request → Stellar tx hash → webhook delivery |
| `tests/harness/` (synthetic tx client, quorum-loss drill, wipe-and-rejoin drill, Plane B failover drill) | Phase-1 acceptance decoupled from WeRWA; drills are the testable criteria |

### Phase 2 — WeRWA live + Robot Shop + Explorer + Anchoring

| File | Rationale |
|---|---|
| `integrations/werwa/` (client SDK; sandbox stub promoted to production config) | Phase-1 stub becomes the real integration; webhook consumption guide |
| `integrations/robot-shop/` (client SDK) | Second consumer app on the same payment contract — proves the API generalizes |
| `console/` (admin web app per SAP-adapted design system: members, assets, issuance, validator health views) | Full console replaces the CLI as primary ops surface |
| `explorer/` (deploy config for the verified OSS candidate + access policy + data-visibility policy) | Explorer is record visibility only; access policy required because tx history + KYC can deanonymize |
| `anchoring/` (BSC anchoring job: hash publication, cadence config, verification doc) | Phase-2 entry requirement — external verifiability is what makes the transparency claim real |
| `tests/load/` (burst profile: livestream donation spike, throughput targets) | Load gate for phase 2; burst shape drives gateway and Horizon sizing |

### Phase 3 — Traceability (trace stage 1)

| File | Rationale |
|---|---|
| `trace/payload-store/` (service + schema: lot records, events, certificates, retention) | The named off-chain store the ledger hashes point to — owner and retention defined, not assumed |
| `trace/canonicalization` | Deterministic canonical encoding → the hash written on-chain is reproducible by any verifier |
| `trace/corrections` | Append-only correction/void events; immutability with a correction model |
| `integrations/deti/` (mTLS client SDK + batch-write adapter) | Deti backends write hashes via the member path; offline queue + sync behavior |

### Phase 4 — Tokenization + Donate/Media + eKYC

| File | Rationale |
|---|---|
| `soroban/contracts/escrow/` (+ test suite + audit package) | Donation escrow moves on-chain only behind the external audit gate |
| `soroban/contracts/vesting/` + `soroban/contracts/trace-validation/` | Phase-4 mechanics; trace-validation must read hash-era records (stage-1 compatibility decided now) |
| `assets/` (issuance flows per asset class: IP, energy certificates, RWA; holder-rights notice templates) | Pinned flags + holder-facing documentation of freeze/revoke consequences |
| `integrations/donate/` + `integrations/media/` (donation flow on audited escrow) | Fifth block onboarded; livestream burst profile already load-tested in phase 2 |
| `integrations/ekyc/` (Viettel/VNPT/FPT provider adapter) | Replaces minimal SĐT+CCCD KYC |

### Phase 5a/5b — DC migration + HSM + CI

| File | Rationale |
|---|---|
| `infra/dc/` (provisioning + rolling-migration runbook: synced replicas → quorum shift → retire, warm rollback window) | Migration is a procedure, not a move |
| `infra/hsm/` (key migration procedure, rehearsed on staging accounts first) | Threshold lockout is the failure mode; rehearsal is mandatory |
| `.gitlab-ci.yml` (port of the staging-check gate) | CI moves with the infrastructure |
| `runbooks/` (genesis, rejoin, upgrade voting, archive recovery, chain-halt degraded mode, key-compromise cascade) | The ops layer the plan committed to; each runbook rehearsed as a phase exit criterion |

### Sequencing gates (hard stops, from the design)

1. `/paul:discover` outputs → `infra/network/quorum-spec.md` blocks phase 1.
2. Custody-design doc with named owner blocks `gateway-plane-b/`.
3. Memo grammar v1 conformance test blocks WeRWA and Deti integrations.
4. Legal sign-off + validator-distribution gate block phase 2 entry.
5. External contract audit blocks the phase-4 donation flow.


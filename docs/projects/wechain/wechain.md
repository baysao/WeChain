# WeChain

*   **Author:** AN PHÚ WeChain team (drafted via /egm-draft from concepts_brief.md + PLANNING.md v2)
*   **Status:** Proposed
*   **Date:** 2026-11-11
*   **Revision:** v4 — 2026-11-11. /paul:discover (deep, DISCOVERY.md) applied: WEC corrected to issued credit asset, quorum threshold 4/5, custody model RESOLVED (pooled + muxed, owner decision), gateway reuse adopted (Anchor Platform + wallet-backend + SDP), gate-0 = 2-week ops spike with measured verdict.

--------------------------------------------------------------------------------

## Overview

WeChain is a private blockchain Layer 1 for the AN PHÚ holding ecosystem, built
on a private Stellar network (stellar-core). It gives five business blocks —
An Phú VIFC (WeRWA Platform, ROVELA, Keiretsu Capital, Sapien Fund), An Phú
Holding (VNeRM, IP Platform, Data Center, Energy), An Phú Media (livestream and
donations), AICap (robot manufacturing and Robot Shop), and Deti (green finance,
agri-food traceability) — one shared transaction infrastructure where today
each block runs its own isolated systems with no common source of truth.

The design delivers: a central token WEC issued as a credit asset by the holding issuer account (trustline-based — XLM stays the protocol-native asset for fees/reserves); a
two-plane API gateway that ecosystem apps call instead of touching the ledger;
asset tokenization (IP, energy certificates, RWA); hash-anchored traceability
for agri-food supply chains; and external verifiability through BSC hash
anchoring from phase 2. The design keeps the chain behind hard
validator-distribution gates before any consumer value moves, states plainly
what the ledger does and does not protect against, and records the chain-first
choice as a strategic commitment with an automatic fallback (see Alternatives
Considered). Provenance of the trust-architecture critique: `concepts_brief.md`
(six-lens review, 2026-11-11).

## The Problem

The AN PHÚ ecosystem has no shared transaction layer. Each block solves
payments, asset records, and audit trails separately: WeRWA, donations, Robot
Shop, and green finance each maintain their own balances; Deti's traceability
records live in mutable databases no partner can independently verify; the
IP Platform and energy certificates have no shared record for issuance and
tracking that binds app teams and outsiders to what was actually recorded.
Building on a public chain was rejected because the consortium needs a closed
validator set of trusted partners and full control over asset issuance.
Building nothing keeps the reconciliation and trust gaps.

Consumers never interact with the chain directly — ecosystem apps do, through
the gateway.

## Glossary

| Term | Meaning |
|---|---|
| Holco | The operating unit appointed by the holding to run the validator nodes and gateway operations; its legal identity, relation to the Holding, and team are pending — see Open Questions and the Actor Map in PLANNING.md |
| WEC | The ecosystem's central token — an ISSUED credit asset (ALPHANUM4/12) on the private Stellar network; XLM remains the protocol-native asset used for fees and reserves. Every WEC holder needs a trustline to the issuer |
| Muxed account | CAP-27 multiplexed account (`M...` strkey): one pooled ledger account carrying 64-bit per-user IDs — the routing mechanism for pooled custody |
| Channel accounts | Pool of funded accounts used as sequence slots so concurrent submissions do not collide (SDF-documented pattern) |
| Soroban | Stellar's smart-contract platform (Rust); used only for phase-4+ logic |
| BSC | BNB Smart Chain — the public chain used solely for periodic hash anchoring |
| RWA | Real-world assets (tokenized instruments issued in phase 4) |
| VIFC | Vietnam International Financial Centre — the financial centre where the An Phú companies are incorporated |
| /paul:discover | The structured research task that produces the quorum spec, archive strategy, fee/reserve economics, and custodial account model before phase 1 |
| Actor Map | The legal-entity-to-role table in PLANNING.md (validator operators, issuer, gateway operator, app owners, members) |
| Points-safe profile | WEC flows permitted without legal sign-off: non-transferable between end users, redemption only via holding-operated flows, no VND buy-in; consumer→merchant payment deferred to the legal gate |

## Goals

*   One settlement layer for all five blocks with a central token (WEC). **Custody model RESOLVED (owner decision 2026-11-11): pooled + muxed** — the gateway DB is the source of truth for consumer balances; the chain records hot-account netting transfers, escrow holds, partner settlement, and trace hashes. Consortium partners settle per-user on-ledger (non-custodial). Fee ceiling: small nonzero base fee validated on staging (fee/reserve values are network-upgrade parameters).
*   Asset tokenization on-chain: IP licenses, energy certificates, and RWA
    instruments issued with authorization flags pinned per asset class at the
    time each asset class goes live (see Ledger Mechanics).
*   Hash-anchored, append-only traceability for Deti's agri-food supply chain,
    with corrections recorded as new events (never edits).
*   Tamper-evidence and timeline commitment: periodic hash anchoring on BSC
    from phase 2 (cadence: single value to be fixed at phase-2 entry), so
    partners can detect any silent rewrite of anchored history without access
    to the private network. The partner verification procedure is defined in
    `trace-canonicalization-spec.md`.
*   Trust-architecture gate met before consumer launch: the three-condition
    validator-distribution gate (see Enforced Boundaries) plus written legal
    sign-off of the WEC consumer model.
*   Full five-block coverage across the phase plan (WeRWA and Robot Shop in
    phase 2, Deti traceability in phase 3, IP/energy/RWA and Donate/Media in
    phase 4).

## Non-Goals

*   No public trading or listing of WEC on any exchange.
*   No fiat on/off-ramp (VND conversion) within this design. "VND backing" in
    the monetary-policy open question means internal redemption accounting,
    not redeemability.
*   No cross-chain operation beyond periodic BSC hash anchoring.
*   No outside participation in consensus until the validator-distribution
    gate admits legal entities by agreement.
*   No user-to-user WEC transfers for consumers while the points-safe profile
    is in force (defined in the Glossary); transferability requires written
    legal sign-off of that specific flow.
*   No protection, before the distribution gate passes, against the network
    operator — the ledger defends against app teams and outsiders, not against
    Holco. Post-gate, the residual centralized powers are issuance authority
    and KMS administration (see Risks & Mitigations).

## Risks & Mitigations

| Risk | Blast radius | Mitigation | Owner |
|---|---|---|---|
| Single-operator trust window (pre-gate) | Entire ledger — operator can rewrite history, halt consensus, mint assets | Three-condition distribution gate as hard phase-2 entry; strategic-commitment fallback fires on gate failure at the named deadline; BSC anchoring provides tamper-evidence against silent rewrites from phase 2 | Governance role (see Governance) |
| Chain halt (correlated 2-node loss — the realistic scenario) | All five blocks' settlement stops simultaneously | Degraded-mode requirement: per-app behavior table (WeRWA off-chain settlement + reconcile, Deti offline mode) defined as a named phase-1 artifact, not an open question; quorum topology marked provisional pending /paul:discover | Node operator |
| Issuer-key loss | All assets unrecoverable | Key ceremony + encrypted shard escrow (≥2 custodians) — `key-ceremony.md` phase-0 artifact; quarterly recovery drills | Security engineer |
| KMS compromise | Consumer funds + issuance + admin simultaneously (single compromise domain) | Key-domain split: issuer/admin structural keys vs custody hot keys, distinct compromise cascades; float cap as custody blast-radius ceiling | Security engineer |
| Custody breach cascade (Plane B) | All consumer custodial funds | Hot-float cap + cold rebalance; per-app key isolation; compromise cascade runbook in phase 1 | Custody owner (named in custody-design.md) |
| Archive loss | Network unbootable; standby useless | S3-compatible archives in every environment; integrity checks; wipe-and-rejoin drill as phase-1 test | Node operator |
| Scalability ceiling | Gateway throughput, Horizon sizing, base-reserve cost at consumer scale | Numeric targets from /paul:discover (owner: gateway lead + node operator, deadline: phase-1 entry); load-test gates phases 1–2 | Gateway lead |

## Open Questions

*   **Holco legal identity**: what entity is Holco, its relation to the
    holding, its team — required to fill the Actor Map before phase 1.
*   **WEC monetary policy values**: supply cap, mint approval flow, initial
    distribution, internal redemption accounting — policy document is a
    phase-1 prerequisite, separate from the legal question.
*   **Legal frame**: reward points (points-safe profile) versus a licensed
    digital-asset model under Law 71/2025/QH15 — decided in writing before
    phase 2; determines the transferable-flow flag set.
*   **Gateway language**: Node versus Go — decided before phase 1 sprint 1.
*   **Cross-app identity**: one custodial wallet per human across all apps, or
    per-app wallets — decided before phase 1; affects KYC dedup, balances,
    and migrations 001–002.
*   ~~Backup node quorum role~~ — ANSWERED (DISCOVERY.md §2): standby is a full validating member (6-node quorum, threshold 5/6); 5-node subset runs 4/5. Quorum config byte-identical on all nodes.

*   ~~Numeric thresholds~~ — GROUNDED (DISCOVERY.md §4/§7): block-lag alert 10s warn / 60s page; archive checkpoint alert ~11 min; RTO rejoin minutes-to-an-hour; default ceiling ~200 ops/s — validated throughput = supercluster loadgen pass. `basereserve=0` safety UNCERTAIN — staging-validates small nonzero values first.
*   **Fallback trigger deadline**: the calendar date at which a failed
    distribution gate activates the DB-first fallback — owner decision
    (proposed: phase-2 entry review).
*   **Candidate external validator operators**: legal entities to approach
    for the ≥2 outside-Holco validator slots — owner/legal team input.
*   **Explorer candidate**: open-source explorer candidates verified against
    a private Horizon (standalone explorer deferred until the distribution
    gate passes — record-visibility view lives in the console until then).
*   ~~Gateway reuse survey~~ — ANSWERED (DISCOVERY.md §6): Plane B 50–65% liftable from Anchor Platform (SEP-10/12) + wallet-backend + SDP; Plane A 80–90% from SDKs + channel accounts. Custom: key custody, escrow state machine, pooled ledger, anchoring.

## Technical Plan (Architecture)

### Components

| Component | Role | Notes |
|---|---|---|
| stellar-core ×5 (+1 standby, full member) | Consensus nodes of the private network | Closed quorum **threshold 4/5 (5-node) / 5/6 (6-node with standby)** per DISCOVERY.md §2 — FAILURE_SAFETY default; quorum config byte-identical on all nodes; ≥2 cloud accounts/regions; distribution gate adds ≥2 validators operated by outside entities before phase 2 |
| Horizon | Ledger REST API | The only ledger submission and read path; Plane B signing produces envelopes that Plane A submits via Horizon |
| History archive backend | Node catch-up and DR | S3-compatible storage; required in every environment; wipe-and-rejoin drill is a phase-1 test |
| Gateway Plane A (ledger proxy) | Stateless payments/trace passthrough + transaction submission | Holds no PII and no keys; horizontally scalable; HA multi-instance |
| Gateway Plane B (custody/identity) | KYC store + custodial wallet keys + escrow holds + signing | Isolated network zone (NetworkPolicy/egress-enforced, not namespace-only); separate deploy cadence and credentials; KMS-backed signing; failover with RTO/RPO (values pending /paul:discover) |
| Gateway DB | App/user/escrow state | Postgres; KYC data lives here, never on the ledger |
| KMS / Vault (split key domains) | Key custody, isolated per domain | Domain 1: issuer/admin structural keys. Domain 2: custody hot keys. Distinct compromise cascades; multi-sig thresholds on all admin accounts; HSM migration at phase 5b |
| Trace Payload Store | Off-chain store for traceability payloads (the on-chain record is a hash) | Named component with durability, retention, and ownership requirements — `trace/payload-store/` phase 3; the hash makes tampering detectable, this store makes payloads available |
| BSC anchoring job | External tamper-evidence | Publishes ledger block hashes to BSC on a fixed cadence from phase 2; carries a public-chain gas dependency (anchoring fee cost, hourly-vs-daily trade-off); anchor signing key custody defined in `key-ceremony.md` |
| Webhook dispatcher | Signed event delivery to apps | HMAC-signed payloads, bounded retry, dead-letter store, queryable delivery log |
| Admin console | Holding operations UI | Includes the record-visibility view (explorer merged until the distribution gate passes; standalone explorer is a post-gate decision); follows the SAP-adapted design system |

### Data Flow

```mermaid
flowchart LR
    Apps["Ecosystem apps<br/>(WeRWA, Shop, Donate, Deti)"] -->|JWT + idempotency key| A["Gateway Plane A<br/>ledger proxy"]
    A -->|REST| H["Horizon API"]
    A -->|hold ops| B["Gateway Plane B<br/>custody/identity"]
    B -->|"signed envelopes"| A
    B -->|sign via| K["KMS / Vault<br/>(split key domains)"]
    B -->|escrow hold / KYC| DB[("Gateway DB")]
    A -->|"submit via Horizon"| H
    H --> L["Stellar network<br/>5 validators"]
    L -->|archive| AR[("History archives")]
    L -.->|block hash| ANC["BSC anchoring job"]
    ANC -->|hash tx| BSC[("BSC public chain")]
    L -->|events| WH["Webhook dispatcher<br/>HMAC-signed"]
    WH -->|callbacks| Apps
```

Single submission path: every transaction reaches the ledger through Horizon;
Plane B never talks to stellar-core.

### Governance

Quorum-set changes and issuer-account structural changes require 2-of-N
sign-off where N includes at least one outside validator operator once the
distribution gate passes. Fallback-trigger evaluation is owned by a named
governance role outside Holco's operations boundary. The memo-grammar
namespace registry is owned by the holding's coordination role. The full
post-gate trust boundary and issuance co-signer plan live in
`trust-architecture.md` (phase-0 artifact).

### Ledger Mechanics

- **WEC is an issued credit asset** (DISCOVERY.md §1 — XLM is hardcoded native and cannot be substituted): ALPHANUM4/12 + issuer; every holder needs a trustline (+1 base reserve) and XLM for fees; the private net's genesis root account (100B XLM, publicly known seed) is swept at genesis into a multi-sig distribution account. Issuing account holds no WEC and is separated from the distribution account. Authorization flags (REQUIRED/REVOCABLE/CLAWBACK) govern the issued asset and are pinned per asset class at that class's go-live: the points-safe profile pins at genesis; the transferable-model flag set pins at the legal-gate decision. AUTH flags are a one-way door — no pin happens without the decision that determines its values; AUTH_IMMUTABLE only when policy is final.
- **Memo grammar v1**: one 28-byte memo field, versioned (type tag + version
  byte + reference), namespaced per app via the registry owned by the
  holding's coordination role. Settlement and trace both use it; the grammar
  is a cross-app contract fixed before any integration.
- **Traceability records**: the chain stores only a hash of the canonical
  payload; the payload lives in the Trace Payload Store (owner, schema,
  retention defined in phase 3). Corrections are append-only events.
- **Escrow**: phases 1–2 use custody-plane holds with multi-sig release
  (off-chain); Soroban escrow arrives in phase 4 behind an external contract
  audit.

### Custody Model (RESOLVED — owner decision 2026-11-11, per DISCOVERY.md §5)

**Pooled custody + muxed-account routing** for the consumer plane (SDF's stated custodial norm; scales flat to 100k+; hot-account sequence contention managed via channel-account pools and serialized submission; clawback trivial). **Account-per-user for consortium partners** (non-custodial plane). Consumer escrow holds live as gateway-DB entries + hot-account operations (on-chain evidence via netting transfers); preserve clean muxed-ID mappings from day one — pooled-to-per-user migration is the heavier direction. CAP-33 Sponsored Reserves available if per-user onboarding is ever needed. Consequence recorded: the gateway DB is the consumer-balance source of truth; the chain records netting, partner settlement, escrow holds, and trace hashes.

### Enforced Boundaries

Caller authentication is assigned per integrating system:

| Caller | Auth class | Why |
|---|---|---|
| WeRWA, Robot Shop, Donate/Media apps (consumer-facing) | Per-app JWT (JWKS verification, rotation, revocation SLA) | They act on behalf of consumers |
| Deti backends (consortium member) | mTLS + API key (both) | Trusted member infrastructure, batch writes |
| Future consortium members | mTLS + API key; non-custodial partners additionally submit pre-signed envelopes via the gateway (exception to the apps-never-touch-the-ledger invariant, documented) | Member infrastructure criterion: operated by a consortium legal entity, not a consumer app |

Admin endpoints (`/assets`, `/members`, `/validators`) require mTLS plus
on-chain multi-sig. KYC and personal data never reach the ledger; memos carry
hashes and codes only, enforced by gateway validation on /trace and /payments
writes. Consumer value does not move before the two phase-2 gates (legal
sign-off; the three-condition validator-distribution gate) are passed in
writing.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| **Hyperledger Besu + QBFT** | Fits the permissioned requirement, but every token and asset rule becomes a Solidity contract the internal team must write, audit, and maintain — exactly the audit burden the native-issuance choice avoids. Rejected during ideation on chain-vs-chain criteria. |
| **Cosmos SDK appchain** | Designed for public networks with staking; a permissioned deployment fights the framework. Contracts are Go, not Solidity — no advantage over Stellar, more unfamiliar machinery. Rejected during ideation. |
| **Geth fork / private Polygon-style chain** | Fast to start, but no vendor support for private-network operations; every bug is self-inflicted. Rejected during ideation. |
| **Postgres + hash-chained append-only audit table** | **Strategic commitment (owner decision 2026-11-11)**: the ecosystem chooses the chain path deliberately at known trust/cost parity with this fallback through phase 2 — the review confirmed a hash-chained Postgres table delivers the same trust model at a fraction of the cost under the one-operator model, and this is recorded as a board-level choice, not an engineering rejection. Enforceable exit: if the validator-distribution gate has not passed by its named deadline, the DB-first path activates automatically for consumer value while the chain continues as internal audit infrastructure. The gateway design keeps the swap cheap. |
| **Immutable-ledger database (immudb class)** | Middle option between Postgres and a chain: verifiable append-only history without consensus operations. Rejected as primary — it still has no multi-party validator story, no native asset issuance, and no ecosystem tooling; it gains little over the Postgres fallback while adding an unfamiliar storage engine. |
| **Private-chain-as-a-service / tokenization platform** | Vendors (BaaS platforms, Tokeny-class) would cover the phase-4 RWA scope and remove the specialist-operations burden. Rejected: recurring vendor fees at consumer-payment volumes, data leaves the holding's infrastructure, and the consortium's control requirement (closed validator set, issuance authority) cannot be expressed in their models. |
| **Public Stellar + anchor** | Public fees are already negligible, so fees do not distinguish the options. Rejected: no closed validator set, transaction graph fully public, and issuance control shared with the public network — the consortium's non-negotiable requirements. |

## Detailed Implementation

Code lives in `apps/wechain/` after `/seed launch` graduates this design and
initializes PAUL there. **Path bases: doc rows (`docs/...`) are repo-root-
relative; all other rows are app-root-relative.** The implementation list is
unified across phases; each row states its phase and rationale. Every
file states what gates it (owner decision or /paul:discover output). No
application code in this document; schemas and interfaces live in the named
phase-0 artifacts.

### Phase 0 — Specification package (blocking inputs; no application code — configuration artifacts included)

| File | Gates | Rationale |
|---|---|---|
| `docs/projects/wechain/PLANNING.md` (update) | — | Fill Actor Map legal entities (Holco identity, VNeRM, Ap Dramas), WEC monetary policy values (cap, mint flow, initial distribution, internal redemption accounting), issuance flags per asset class |
| `docs/projects/wechain/wechain.md` (finalize in place) | — | This design document is the single source of truth; no copy |
| `docs/projects/wechain/trust-architecture.md` (new) | Blocks phase 2 entry | Three-condition gate definition, gate-failure branch + deadline date, post-gate trust boundary, issuance co-signer plan, residual-power compensating controls |
| `docs/projects/wechain/member-lifecycle.md` (new) | Blocks `006_members.sql`, admin-cli member module | Member join/suspend/exit procedure: accounts, assets, validator slot, escrow pending |
| `docs/projects/wechain/wec-permitted-flows.md` (new) | Blocks `routes/payments` | Normative WEC flow statement: points-safe profile flows, banned flows, conversion rules |
| `docs/projects/wechain/payment-contract.md` (new) | Blocks `routes/payments`, migration 005 | Request/response shapes, status model (pending/submitted/failed/timeout), error taxonomy (Stellar outcome → gateway code mapping), idempotency semantics (key format, replay window, replay response) |
| `docs/projects/wechain/identity-federation.md` (new) **[OWNER: cross-app identity]** | Blocks migrations 001–002, `wallets/key-derivation` | One-wallet-per-human vs per-app; JWKS federation spec |
| `docs/projects/wechain/custody-design.md` (new) | Blocks `gateway-plane-b/` AND migrations 002–003 | **Custody model resolved (pooled + muxed)**: hot-account key derivation, channel-account pool + serialized sequence management, muxed-ID mapping discipline, hot-float cap, compromise cascade; pooled-ledger and escrow DB schemas |
| `docs/projects/wechain/key-ceremony.md` (new) | Blocks production keys | Issuer key ceremony, encrypted shard escrow (≥2 custodians), BSC anchor-key custody, quarterly recovery drills |
| `infra/network/quorum-spec.md` (new) | Blocks all phase-1 network files | **Grounded by DISCOVERY.md §2**: 6-node quorum threshold 5/6 (standby full member), byte-identical config invariant, archive-per-node layout, genesis bootstrap sequence |
| `infra/network/genesis-config.yaml` (new) | Blocks network bring-up | Genesis template: passphrase, 100B-XLM root **swept at genesis into the multi-sig distribution account** (root seed is public), WEC issuer + distribution accounts, fee/reserve config upgrades — incorrect genesis requires a full chain restart |
| `infra/network/passphrase-policy.md` (new) | Blocks node configs | Per-environment network passphrases — safety-critical named artifact |
| `docs/projects/wechain/kyc-flow-spec.md` (new) **[OWNER: KYC verify flow]** | Blocks `users/kyc-flow` | Phase-1 minimal KYC verification method (OTP vs manual), storage, retention, legal basis — SEP-12 data model reusable from Anchor Platform |
| `docs/projects/wechain/ops-spike-results.md` (new) | **Gate 0 — blocks phase-1 build** | 2-week ops spike verdict: 6-node staging net + supercluster loadgen pass + halt-recovery/archive-restore/upgrade-window rehearsals + measured hours vs 10–15 h/week expectation (DISCOVERY.md go/no-go) |

### Phase 1 — Network + WEC + Gateway (internal-only)

| File | Gates | Rationale |
|---|---|---|
| `infra/docker-compose.dev.yml` (new) | quorum-spec | Local: 3 stellar-core nodes (per-node ports), Horizon, **Soroban RPC**, archive backend, both gateway planes, gateway DB, dev KMS, monitoring (alerting + log backend), seed data |
| `infra/stellar-core/node-{1,2,3}.toml` (new) + production template ×5 + standby template (×6 total) **[OWNER: backup-node quorum role]** | quorum-spec, passphrase-policy | Node configs bound to the quorum spec; staging runs the production 5-node shape |
| `infra/horizon/horizon.env` (new) | quorum-spec | Private Horizon pointed at the archive backend and core network |
| `infra/archive/bucket-layout.md` + `infra/archive/integrity-check` (new) | — | History archives are the unbootable-without-it component; integrity check is a phase-1 test |
| `k8s/` (new): validator StatefulSet, Horizon, Plane A Deployment ≥3 replicas, Plane B Deployment in isolated namespace **with NetworkPolicy/egress files**, monitoring stack (alerting config + log backend) | quorum-spec | Production/staging orchestration; Plane A stateless and scaled out; Plane B network-zone isolation at the boundary the architecture states |
| `.github/workflows/ci.yml` + per-service Dockerfiles + build manifests (new) | — | CI from phase 1 (quality gates run each phase); GitLab port stays phase 5b |
| `gateway-plane-a/` (new) **[OWNER: language]**: `routes/payments`, `routes/trace`, `routes/users-proxy`, `admin-routes/` (assets, members, validators), `middleware/idempotency`, `middleware/jwks`, `errors/taxonomy` | payment-contract, identity-federation, wec-permitted-flows | Every PLANNING.md route group gets an owning plane and file; the most important endpoint gets read paths and idempotency first; admin endpoints live in Plane A (auth via mTLS + on-chain multi-sig) |
| `gateway-plane-b/` (new) **[OWNER: language]**, modules gated per custody-design: `users/kyc-flow` **[OWNER: KYC verify flow]**, `wallets/key-derivation` **[OWNER: cross-app identity]**, `wallets/sequence-manager`, `wallets/reserve-funder`, `escrow/hold-service`, `kms/signing-client` **[OWNER: KMS product]** | custody-design, identity-federation, kyc-flow-spec | Custody plane implements the custody-design doc; sequence management is the classic Stellar custodial failure mode |
| `gateway-db/migrations/001_users_kyc.sql` … `007_assets.sql` (new): 001 users/kyc **[gated: identity-federation]**, 002 wallets **[gated: custody-design]**, 003 escrow_holds **[gated: custody-design]**, 004 webhooks, 005 idempotency_keys **[gated: payment-contract]**, 006 members **[gated: member-lifecycle]**, 007 assets | per-row gates | Schema content lives in the named artifacts — the migration files implement them |
| `webhooks/dispatcher` + `webhooks/signing` (new) **[OWNER: language]** | payment-contract | Subscription CRUD, HMAC-signed payloads, bounded retry, dead-letter store, delivery log |
| `memo-grammar/spec.md` + registry + `encode`/`decode` + conformance test (new) **[OWNER: language]** | — | Versioned 28-byte grammar; namespace registry owned by the holding's coordination role |
| `admin-cli/` (`member`, `account`, `issuance`) (new) | member-lifecycle | Minimal ops core in phase 1 — holding must operate accounts before the console exists |
| Reuse components (new): **Anchor Platform** (SEP-10 auth/JWT, SEP-12 KYC API), **stellar/wallet-backend** (reconciliation indexer), **SDP** bulk-payout patterns, channel-account pool service | DISCOVERY.md §6 | ~50–65% of Plane B and ~80–90% of Plane A liftable; AP/SDP are Apache-2.0 and actively maintained (private-Horizon runtime is config-supported but untested — integration time budgeted); custom remains: key custody, escrow state machine, pooled internal ledger, anchoring |
| `monitoring/` (new): prometheus rules, grafana dashboards, numeric block-lag alert (value pending /paul:discover, owner: node operator, deadline: phase-1 entry), correlation-ID log pipeline, alerting + log backend | — | Quorum-health quality gate needs numbers; correlation-ID ties app intent → gateway request → Stellar tx hash → webhook delivery |
| `runbooks/` phase-1 set (new): chain-halt degraded mode (per-app policy table), key-compromise cascade, genesis, rejoin, archive recovery, upgrade voting | trust-architecture, custody-design | Runbooks are needed when the drills run, not in phase 5 |
| `tests/harness/` (new): synthetic tx client, quorum-loss drill (pass: network halts and recovers per degraded-mode policy), wipe-and-rejoin drill (pass: node rejoins from archive ≤ RTO target), Plane B failover drill (pass: RTO/RPO targets) | degraded-mode policy, quorum-spec | Phase-1 acceptance decoupled from WeRWA; every drill has a pass threshold (values: /paul:discover with owner+deadline) |
| `tests/load/` phase 1 (new) | — | Load gate is scheduled for phases 1 and 2 |
| `integrations/werwa/` sandbox stub (new) | payment-contract | WeRWA integration stub — sandbox-only, consumer flows blocked by the phase-2 gates |

### Phase 2 — WeRWA live + Robot Shop + Anchoring + Console

| File | Gates | Rationale |
|---|---|---|
| `integrations/werwa/` (update: stub → production config) | legal sign-off artifact + distribution gate artifact | Phase-1 stub becomes the real integration |
| `integrations/robot-shop/` (new) | — | Second consumer app on the same payment contract |
| `console/` (new): admin web app per design system **+ `console/design-system/` (copied tokens + ecosystem diagram)** + record-visibility view | — | Console replaces the CLI as primary ops surface; explorer merged here until the distribution gate passes |
| `anchoring/` (new): BSC anchoring job, cadence fixed at phase-2 entry, anchor-key custody per key-ceremony.md, verification doc | trust-architecture | Phase-2 entry requirement — tamper-evidence with external timeline commitment |
| `tests/load/` (update: livestream burst profile) | — | Burst shape drives gateway and Horizon sizing |
| Gate artifacts (new): `docs/projects/wechain/legal-signoff.md`, `validator-operator-register.md` | — | A gate you cannot point to is a gate that was never passed |

### Phase 3 — Traceability (trace stage 1)

| File | Gates | Rationale |
|---|---|---|
| `trace/payload-store/` (new): service + schema (lot records, events, certificates, retention, ownership) + conformance test | — | The named off-chain store the ledger hashes point to; test added per readiness finding |
| `trace/canonicalization` (new) + spec test | trace-canonicalization-spec | Deterministic encoding — any verifier reproduces the on-chain hash |
| `trace/corrections` (new) + correction-model test | — | Append-only correction/void events |
| `integrations/deti/` (new): mTLS client SDK + batch-write adapter | memo-grammar conformance | Deti writes hashes via the member path; offline queue + sync |

### Phase 4 — Tokenization + Donate/Media + eKYC

| File | Gates | Rationale |
|---|---|---|
| `soroban/contracts/escrow/` (+ tests + audit package) (new) | External contract audit | Donation escrow moves on-chain only behind the audit gate |
| `soroban/contracts/vesting/` + `trace-validation/` (new) | — | Must read hash-era records (stage-1 compatibility decided now) |
| `assets/` issuance flows per asset class + holder-rights notice templates (new) | PLANNING.md issuance-flag decisions | Pinned flags + holder-facing documentation of freeze/revoke consequences |
| `integrations/donate/` + `integrations/media/` (new) | External audit passed | Fifth block onboarded |
| `integrations/ekyc/` provider adapter (new) — provider choice (Viettel/VNPT/FPT) is a dependency note | — | Replaces minimal SĐT+CCCD KYC |

### Phase 5a/5b — DC migration + HSM + CI

| File | Phase | Gates | Rationale |
|---|---|---|---|
| `infra/dc/` (provisioning + rolling-migration runbook with warm rollback window, N days fixed at 5a planning) | 5a | trust-architecture standing constraint | Migration is a procedure; **standing constraint: ≥2 failure domains persist after 5a** — external validators retain independent operation or the distribution gate is re-evaluated; warm cloud standby retained |
| `infra/hsm/` (key migration procedure, rehearsed on staging first) | 5b | — | Threshold lockout is the failure mode; rehearsal mandatory |
| `.gitlab-ci.yml` (port of the GitHub Actions gate) | 5b | — | CI moves with the infrastructure |
| `runbooks/` DC-migration + HSM runbooks (new) | 5a/5b | — | The phase-1 runbook set already exists; these are the migration-era additions |

### Sequencing gates (complete list)

0. **2-week ops spike (gate 0, measured)** — `ops-spike-results.md` verdict: rehearsals sustained without escalation → proceed; fail → DB-first path activates for consumer value; see Alternatives Considered (strategic-commitment fallback).
1. `/paul:discover` outputs → quorum-spec blocks all phase-1 network files.
2. Every Phase 0 artifact blocks its dependent files per the per-row Gates column (custody-design → Plane B + migrations 002–003; payment-contract → routes/payments + migration 005; identity-federation → migrations 001–002 + key-derivation; wec-permitted-flows → routes/payments; member-lifecycle → 006_members + admin-cli; kyc-flow-spec → kyc-flow; key-ceremony → production keys; trust-architecture → phase-2 entry).
3. Chain-halt degraded-mode policy (phase-0/1 artifact) blocks phase-1 production cutover.
4. **Phase-2 entry**: legal sign-off artifact (`legal-signoff.md`) + three-condition distribution gate (`validator-operator-register.md` + keys on partner infrastructure + multi-party quorum-change sign-off) — failure at the named deadline activates the DB-first fallback automatically.
5. External contract audit blocks the phase-4 donation flow.

---

*Last updated: 2026-11-11 (v3 — /egm-review auto-accept fixes applied)*

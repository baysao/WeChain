# WeChain

> Private blockchain Layer 1 for the AN PHÚ holding ecosystem — shared settlement and asset-tokenization layer built on a private Stellar network.

**Status:** Graduated (2026-11-11) — brief re-synthesized from PLANNING.md v2 + design doc v3; supersedes the planning-stage contract previously at this path.
**Type:** Application
**Build location:** `apps/wechain/` (own git repo) · **PAUL input file:** `apps/wechain/wechain.md` (design doc v3)
**Skill Loadout:** PAUL (managed build), AEGIS (security audit after each large phase), external Soroban contract audit (phase-4 escrow), ui-ux-pro-max (console UI), /paul:discover (blocking pre-phase-1 research)
**Quality Gates:** test coverage 80%, AEGIS security scan, external contract audit (phase 4), quorum health (numeric thresholds), DR/restore drills quarterly, legal sign-off + three-condition validator-distribution gate (phase-2 entry), load tests (phases 1–2), WCAG AA (frontend)
**Sources:** plan `docs/projects/wechain/PLANNING.md` (v2) · design doc `docs/projects/wechain/wechain.md` (v3, single source of truth for architecture)

---

## Overview

WeChain gives five business blocks of the AN PHÚ ecosystem (An Phú VIFC/WeRWA, An Phú Holding, An Phú Media, AICap, Deti) one shared transaction infrastructure: a private Stellar network (closed quorum, 5 validators), a central token WEC issued natively, a two-plane API gateway apps call instead of touching the ledger, on-chain asset tokenization (IP, energy certificates, RWA), and hash-anchored traceability for agri-food supply chains with BSC tamper-evidence from phase 2.

The chain-first choice is recorded as a **strategic commitment** (owner decision 2026-11-11) at known trust/cost parity with a Postgres hash-chain fallback through phase 2 — with an automatic DB-first fallback if the validator-distribution gate fails at its deadline. Pre-gate, the ledger defends against app teams and outsiders, not against the operator; post-gate residual centralized powers (issuance, KMS administration) are named with compensating controls.

## Stack

| Layer | Choice |
|---|---|
| Ledger | Stellar private network (stellar-core), closed quorum threshold 4/5 (standby = full member, 6-node set 5/6), validators across ≥2 cloud accounts/regions, quorum config byte-identical |
| Token | WEC — issued credit asset (XLM stays protocol-native; trustlines per holder), holding issuer account separated from distribution account; AUTH flags pinned per class at go-live |
| Smart contracts | Soroban (Rust) — phase 4+ only (escrow behind external audit, vesting, trace validation) |
| API | WeChain Gateway two planes: Plane A stateless ledger-proxy (Horizon is the only submission/read path), Plane B isolated custody/identity (KYC + custodial keys + signing) |
| Key custody | Split KMS domains (issuer/admin structural vs custody hot keys); multi-sig thresholds; HSM at phase 5b |
| Archives | S3-compatible history archives in every environment |
| Infra | Docker Compose (dev) / K3s (staging + production); CI GitHub Actions → GitLab at phase 5b |
| Monitoring | Prometheus + Grafana + alerting + log backend with correlation-ID; numeric block-lag alerts |
| UI | Admin console (SAP-adapted design system: navy #0B3D91, light-only, Be Vietnam Pro) with record-visibility view; standalone explorer deferred post-gate |

## Architecture

- **Two-plane gateway**: Plane A (stateless proxy: payments/trace/users-proxy/admin routes, idempotency middleware, JWKS verification, error taxonomy) and Plane B (KYC flow, wallet key derivation, sequence management, reserve funding, escrow holds, KMS signing client) — isolated network zone with NetworkPolicy/egress enforcement.
- **Governance**: quorum-set and issuer-account structural changes require 2-of-N sign-off including ≥1 outside validator operator post-gate; fallback-trigger owner outside Holco's ops boundary.
- **Gate 0 (measured)**: a 2-week ops spike — 6-node staging net, supercluster loadgen pass, halt-recovery/archive-restore/upgrade-window rehearsals, measured hours vs the 10–15 h/week expectation — is the data-driven verdict before phase-1 build (`ops-spike-results.md`); fail activates the DB-first fallback.
- **Reuse**: Anchor Platform (SEP-10/12) + stellar/wallet-backend + SDP patterns lift ~50–65% of Plane B and ~80–90% of Plane A (DISCOVERY.md §6); custom = key custody, escrow state machine, pooled ledger, anchoring.
- **Trust gates (phase-2 entry, hard)**: written legal sign-off of the WEC model (`legal-signoff.md`) + three-condition distribution gate (`validator-operator-register.md`: outside operators, keys on partner infrastructure, multi-party quorum-change sign-off). Gate failure at deadline → DB-first fallback activates automatically.
- **Ledger mechanics**: memo grammar v1 (28-byte, versioned, namespaced via registry); trace = hash-on-chain + off-chain Trace Payload Store; corrections append-only; escrow off-chain (custody-plane holds) until the audited Soroban escrow in phase 4.
- **Auth classes**: consumer apps → per-app JWT (JWKS); member backends (Deti) → mTLS + API key; admin → mTLS + on-chain multi-sig; non-custodial partners → pre-signed envelopes via gateway.

## Data Model

Stellar-native accounts/assets/trustlines/transactions with five domain entities: **Member** (root, lifecycle join/suspend/exit, validator slot separate from operator), **Account** (admin/issuer/custodial/non-custodial classes), **Asset** (code, issuer, supply + per-class issuance flags, monetary policy), **Settlement** (memo grammar v1, escrow state), **TraceRecord** (hash + off-chain payload, correction events). Seven gateway-DB migrations, each gated by its phase-0 spec artifact. KYC/personal data never on ledger; memos carry hashes and codes only.

## API Surface

`/users` (KYC + custodial provisioning), `/payments` (POST + `GET /payments/{id}` + `GET /payments?ref=`, idempotency keys required, status model, error taxonomy), `/webhooks` (CRUD, HMAC-signed, bounded retry, DLQ, delivery log), `/assets` + `/members` + `/validators` (admin, mTLS + multi-sig), `/trace` (hash batch writes, lookups, corrections), partner pre-signed-envelope submission path. Contracts gated by `payment-contract.md`, `wec-permitted-flows.md`, `identity-federation.md`.

## Deploy

- **Local**: Docker Compose — 3-node network, Horizon, Soroban RPC, archives, both planes, gateway DB, dev KMS, monitoring.
- **Staging**: 5-node network with production quorum shape; production-like permanently.
- **Production**: 5 validators + standby, ≥2 cloud accounts/regions; phase 5a rolling migration to the Holding Data Center with **standing constraint ≥2 failure domains persist** (external validators keep independent operation or gate re-evaluated); phase 5b HSM + GitLab CI.

## Design Decisions

1. **Private consortium chain** — closed validator set, trusted partners only; data readable in-network.
2. **Stellar private network over Besu/Cosmos/Geth** — payment + issuance at protocol level, no token-contract audit burden.
3. **WEC as native asset** — flags are a one-way door; points-safe profile pins at genesis, transferable set pins at legal-gate decision.
4. **Soroban only when logic demands** — phase 1–2 escrow is custody-plane holds; Soroban escrow phase 4 behind external audit.
5. **Custodial for consumers, non-custodial for consortium** — partner submission via pre-signed envelopes; no flow = gateway-custodial.
6. **Gateway holds KYC; ledger carries no personal data** — memos are hashes/codes only (NĐ 13/2023).
7. **Multi-sig + named-role signer sets** — distinct humans, independent paths; guarantee backed by KMS/IAM policy.
8. **Cloud-first, rolling DC migration at 5a** — warm rollback window; HSM separately at 5b.
9. **Consumers never see WeChain** — console + record-visibility view carry the UI.
10. **Token symbol WEC** — renamed from WEI (Ethereum gas-unit collision).
11. **Holco operates all 5 initial validators** — with the three-condition gate before consumer value.
12. **Strategic commitment + automatic fallback** (owner decision) — chain path is a labeled board-level choice; DB-first activates on gate failure.
13. **Gateway two planes** — split by blast radius; payment contract with idempotency/status/error taxonomy.
14. **Legal gate + WEC permitted-flows statement** — points-safe profile defined before the /payments contract; Law 71/2025/QH15 evaluated alongside reward points.
15. **Full five-block coverage** — Robot Shop phase 2; Donate/Media phase 4 after external audit; phase-1 acceptance decoupled from WeRWA (synthetic harness + sandbox stub).
16. **Spec package before build** — 13 phase-0 artifacts gate their dependent files.
17. **Operations layer** — staffing, runbooks by need-date (chain-halt, key-compromise, genesis, rejoin, archive recovery, upgrade voting in phase 1), DR drills, /paul:discover go/no-go rule.

## Implementation Phases

| Phase | Build highlights | Testable / Outcome |
|---|---|---|
| **0 — Spec package + spike** | 13 artifacts (trust-architecture, member-lifecycle, wec-permitted-flows, payment-contract, identity-federation, custody-design [pooled+muxed resolved], key-ceremony, kyc-flow-spec, quorum-spec [grounded], genesis-config [root sweep], passphrase-policy) + **ops-spike-results.md (gate 0)** | Blocking inputs; every later file gated per-row; spike fail → DB-first fallback |
| **1 — Network + WEC + Gateway (internal-only)** | Network + archives + both planes + 7 migrations + webhooks + memo grammar + admin CLI + monitoring + CI + phase-1 runbooks + WeRWA sandbox stub | Synthetic harness: tx ~5s (conditional on quorum design), quorum-loss + wipe-and-rejoin + Plane B failover drills with pass thresholds; internal-only mode until gates |
| **2 — WeRWA live + Robot Shop + Anchoring + Console** | Real integrations, console + record-visibility view, BSC anchoring, gate artifacts | Daily WEC transfers, anchor verification on BSC, load gate (burst profile) — entry: legal sign-off + distribution gate |
| **3 — Traceability (stage 1)** | Payload store, canonicalization + spec test, corrections, Deti mTLS SDK | Lot journey queryable by code; correction events work |
| **4 — Tokenization + Donate/Media + eKYC** | IP/energy/RWA issuance, Soroban escrow (external audit), Donate integration, eKYC adapter | IP asset issued/transferred on console; audited escrow; 5/5 blocks onboarded |
| **5a — DC migration (rolling)** | DC validators as synced replicas → quorum shift → retire, warm rollback window | ≥2 failure domains persist; rollback rehearsed |
| **5b — HSM + GitLab** | HSM key migration (staging-rehearsed), GitLab CI | Keys on HSM without threshold lockout |

## Open Questions

* Holco legal identity (Actor Map) — phase-1 entry condition
* WEC monetary policy values (cap, mint flow, distribution, redemption accounting)
* Legal frame: points-safe vs licensed digital asset (Law 71/2025/QH15) — before phase 2
* Gateway language (Node/Go) — before phase-1 sprint 1
* ~~Custodial account model~~ — RESOLVED (owner): pooled + muxed for consumers, per-user for consortium partners; gateway DB is consumer-balance source of truth
* Cross-app identity (one wallet per human vs per-app) — before phase 1
* Backup-node quorum role + threshold weights — /paul:discover
* ~~Numeric thresholds~~ — grounded (DISCOVERY.md): block-lag 10s/60s, archive ~11 min, RTO rejoin minutes-to-hour, throughput = loadgen pass; basereserve=0 safety UNCERTAIN → staging-validate small nonzero
* Fallback-trigger deadline date + candidate external validator operators — owner/legal input
* Explorer OSS candidate — verified against private Horizon (post-gate)
* Gateway reuse survey (Stellar Anchor Platform / custodial SDKs) — /paul:discover

## References

* Design document v3 (PAUL input): `apps/wechain/wechain.md`
* Plan v2: `docs/projects/wechain/PLANNING.md`
* EGM brief + review: `docs/projects/wechain/concepts_brief.md`, `consolidated_review_report.md`
* Stellar docs: https://developers.stellar.org · Law 71/2025/QH15: https://english.luatvietnam.vn

---
phase: 00-discovery
topic: Private Stellar network operations, custody model, gateway reuse, go/no-go
depth: deep
confidence: MEDIUM-HIGH
created: 2026-11-11
---

# Discovery: Private Stellar Operations, Custody Model, Gateway Reuse & Go/No-Go

**Recommendation:** Proceed with private Stellar via a **2-week ops spike** (6-node staging net, loadgen, halt-recovery + archive-restore rehearsal, measured hours) as the data-driven gate-0 verdict; adopt **pooled custody + muxed routing** for the consumer plane; correct **WEC to an issued credit asset** (not native); set **quorum threshold 4/5** (5-node set) or 5/6 with the standby as a full member; reuse **Anchor Platform + wallet-backend + SDP patterns** for ~50–65% of Plane B and ~80–90% of Plane A.

**Confidence:** MEDIUM-HIGH — every load-bearing finding is grounded in official Stellar docs or protocol CAPs (HIGH confidence), cross-verified across 4 independent research agents; the gaps are explicitly scoped: no published private-net Soroban precedent, `basereserve=0` safety UNCERTAIN, Anchor Platform/SDP on private Horizon untested.

## Objective

* Quorum-set shape for a private 5-node network (backup-node role, threshold weights)
* Private genesis/bootstrap procedure + WEC issuance mechanics (native vs issued)
* History archive strategy; private Horizon deployment
* Fee/reserve economics + numeric thresholds (fee ceiling, throughput, block-lag, RTO/RPO)
* Custodial account model: account-per-user vs pooled (+ reuse survey)
* Go/no-go input: private-Stellar ops burden vs Postgres fallback

## Scope

**Include:** stellar-core configuration/genesis/upgrades, archives, Horizon, fee/reserve mechanics, custody patterns, SDF OSS reuse survey, ops staffing reality.
**Exclude:** legal frame (separate track), UI/console design, Deti integration specifics, BSC anchoring implementation.

## Findings

### 1. WEC cannot be the network's native asset — CRITICAL DESIGN CORRECTION

**Source:** CAP-0038, CAP-0035, stellar-core config (no native-asset substitution option), SDK asset handling. Confidence: HIGH (3 agents converged).

XLM is hardcoded as the native asset (`ASSET_TYPE_NATIVE`) — no protocol mechanism designates another asset as native. **WEC must be an issued credit asset** (ALPHANUM4/12 + issuer). Consequences:

- Every WEC holder needs a **trustline** (+1 base reserve) and XLM for fees
- AUTH flags (REQUIRED/REVOCABLE/CLAWBACK) apply to issued assets — full-control combination confirmed supported; AUTH_IMMUTABLE only when policy is final
- Issuing account (holds no WEC) separated from distribution account — SDF best practice
- Private net still needs XLM supply: genesis root account holds 100B XLM — **root seed is publicly known if default passphrase adopted; sweep to multi-sig distribution account at genesis**
- From phase 4, WEC gets a Stellar Asset Contract (SAC) wrapper for Soroban

This amends Design Decision #3 and all "native asset" wording in the design doc and PLANNING.md.

### 2. Quorum shape: threshold 4/5, not 3/5

**Source:** stellar-core admin guide (configuring), example.cfg, FAILURE_SAFETY defaults. Confidence: HIGH.

- Modern config: `[[HOME_DOMAINS]]` + `[[VALIDATORS]]` auto-generates quorum; HIGH/CRITICAL quality requires **≥3 validators per home domain + a history archive**
- `FAILURE_SAFETY` default pushes **n=5 → effective threshold 4/5 (80%)**: tolerates 1 node failure. The design doc's "quorum sống khi 3/5" claim is wrong under default settings (3/5 with 2 Byzantine + 1 honest can reach threshold without honest majority)
- **Standby node: make it a full validating member (6 nodes, threshold 5/6)** or it adds no resilience
- Quorum config must be **byte-identical on all nodes** — config drift is the private-net split-brain
- Never `UNSAFE_QUORUM=true`; never `ARTIFICIALLY_*` close-time knobs in production (corrupt archive compatibility)

### 3. Archives are load-bearing from genesis

**Source:** publishing-history-archives docs, stellar-archivist, node catch-up mechanics. Confidence: HIGH (R2+R4 converged).

- **Exactly one archive per publishing node**; redundancy = number of independent archives → 6 independent archives (one per node) on distinct storage/accounts/regions; practical minimum 2–3
- `stellar-archivist scan --verify` scheduled daily; node without reachable archives **cannot sync — period**
- Horizon ingestion blocked until first checkpoint (~5–6 min after genesis)

### 4. Private Horizon + fee/reserve economics

**Source:** Horizon admin guide, CAP-33, network-upgrades docs. Confidence: HIGH mechanics / MEDIUM private-net parameter safety.

- Horizon: captive core default posture; **one ingestion instance + N API instances + well-sized Postgres**; reingestion via `db reingest range`; Postgres is the classic bottleneck
- **Fees/reserves are consensus parameters, not config files**: validators vote via `/upgrades` (base fee, base reserve, max tx set, Soroban limits) — the private net can lower them; `basereserve=0` safety UNCERTAIN (validate on staging; small nonzero is the low-risk default)
- **Sponsored Reserves (CAP-33)**: sponsor pays reserves for trustline-holding accounts with zero XLM — the mechanism that makes per-user viable without reserve cost (operational reality at 100k accounts UNCERTAIN)
- Throughput reference: ~5s closes, ~1,000 ops/ledger ≈ 200 ops/s default ceiling; loadgen validation methodology = stellar/supercluster missions (MaxTPSClassic/Mixed); "validated throughput" = loadgen pass, not a guess

### 5. Custody model: pooled + muxed for consumers (recommended)

**Source:** SDF application-design docs, CAP-27 (muxed), CAP-33, channel-accounts guide, custodian practice. Confidence: MEDIUM-HIGH.

| Dimension | Account-per-user | **Pooled + muxed/memo** |
|---|---|---|
| On-chain user-balance transparency | Full | Hot-account totals only (gateway DB holds user balances) |
| Trustline/reserve per user | 1.5 XLM locked (or CAP-33 sponsorship ops) | ~constant |
| Sequence contention | Minimal (user accounts idle; operator accounts need channel pools) | **Critical hot path** — serialized submission + channel-account pool required |
| Key management surface | 100k+ keypairs | Few hot keys — easier protection, bigger single-loss event |
| Recovery/clawback | Per-account ops | Trivial |
| Migration | → pooled: easy (sweep + merge) | → per-user: heavier (per-user on-chain event) |
| SDF tooling fit | CAP-33 needed | **Matches SDF custodial norm**; wallet-backend/SDP fit directly |

SDF materials steer custodians toward pooled accounts with muxed/memo routing. **Consortium partners (non-custodial) are the natural per-user plane.** Migration: per-user → pooled easy; reverse heavier — preserve clean muxed-ID mappings from day one. Soroban-as-pooled-ledger (phase 4) possible but per-user contract entries carry rent/TTL — custom build, no SDF reference.

### 6. Gateway build-vs-reuse: reuse the commodity, build the trust core

**Source:** anchor-platform repo (Apache-2.0, v5.0.0 2026-10-23, active), stellar/wallet-backend (active), SDP, FROST libs. Confidence: MEDIUM.

| Component | Reuse | Custom |
|---|---|---|
| SEP-10 auth/JWT, SEP-12 KYC, flow orchestration | **Anchor Platform** | jurisdiction fields |
| Reconciliation/indexing (per-account balances/history) | **stellar/wallet-backend** | proof-of-reserves attestation |
| Bulk payouts | **SDP** (10k/batch) | WEC/network adapter |
| Tx build/sign/submit | SDKs | seq manager + channel-account pool (small) |
| Key custody (hot/warm, policy) | FROST libs only | **custom or commercial** — no production OSS MPC for Stellar |
| Escrow-hold state machine | protocol primitives (claimable balances, multisig) | **custom** |
| Pooled internal ledger, hash anchoring, two-plane glue | — | **custom** |

**Plane B ≈ 50–65% liftable; Plane A ≈ 80–90%.** Caveat: AP/SDP tested against public networks — private-Horizon runtime is config-supported but undocumented territory (budget integration time).

### 7. Ops reality and go/no-go

**Source:** SDF monitoring docs, official exporter + Grafana dashboards 10603/10334 + alerting rules, May 2019 halt postmortem (67 min), Fabric/Quorum ops literature. Confidence: HIGH on tooling / MEDIUM on staffing (INFERRED — no published private-Stellar staffing data exists).

- Monitoring is lift-and-drop (1–2 days): official exporter, pre-built alerting rules, curated dashboards; key metrics: `ledger.age` <10s, `state = Synced!`, `quorum.transitive.intersection = true` (false = split risk), `qset.fail_at ≥ 2`
- **Staffing: expected 10–15 h/week** (low 5, high 20+ first year) vs Postgres backend 2–5 h/week — and the work is **on-call-shaped** (halts don't respect office hours)
- Upgrades are quorum-coordinated network events: arm all nodes simultaneously, matched core versions, vote expiry 12h; version divergence → nodes stuck, history re-join
- **No published production precedent of private net + Soroban** (HIGH confidence of absence); Soroban limits must be consciously configured via ConfigUpgradeSet (quickstart defaults are extremely low)
- The operational hotspot is Horizon/Postgres anyway — you take on chain ops *and* keep DB ops

## Go/No-Go Verdict

**Conditional GO — decided by a 2-week ops spike, not by opinion.** The spike IS the gate-0 evidence the design doc demanded:

1. Stand up the 6-node staging net (quorum-spec from this discovery)
2. Run supercluster loadgen (validate target TPS)
3. Rehearse: one halt-recovery (full runbook), one archive-restore, one upgrade window
4. Measure actual person-hours against the 10–15 h/week expectation
5. **Pass** = rehearsal sustained by the team without escalation → proceed phase 1. **Fail** = DB-first fallback activates (per the strategic-commitment clause), chain continues as internal audit infrastructure.

This converts the design's "go/no-go rule attached to /paul:discover" into a measured artifact: `docs/projects/wechain/ops-spike-results.md`.

## Design-Doc Impacts (amendments required)

1. **DD#3 + all "native asset" wording** → WEC is an issued credit asset; trustlines + reserves in the model; issuer/distribution account separation
2. **Deployment** → threshold 4/5 (5-node) or 5/6 (standby as full member); "quorum sống khi 3/5" corrected; quorum-config byte-identical invariant added
3. **Custody Model Branches** → pooled + muxed recommended for consumers (resolves the [OWNER] custody decision — pending owner confirmation)
4. **Implementation** → Phase 0/1 gains: Anchor Platform + wallet-backend + SDP as reuse components; root-account sweep at genesis; archive-per-node layout; staging Soroban limits via ConfigUpgradeSet
5. **Open Questions resolved → answered**: custody model (recommended pooled), numeric thresholds (placeholders now grounded: block-lag 10s warn / 60s page; archive checkpoint ~11 min alert; RTO rejoin minutes-to-an-hour; throughput = loadgen pass), gateway reuse survey (Plane B 50–65%, Plane A 80–90%)
6. **New gate-0 mechanism**: 2-week ops spike with `ops-spike-results.md` as the measured verdict

## Next Actions

- [ ] Owner confirms custody model (pooled+muxed recommended) → unblocks custody-design.md, identity-federation.md, migrations 002–003
- [ ] Owner accepts 2-week spike as the gate-0 mechanism → schedule it
- [ ] Apply the 6 design-doc amendments above to wechain.md v4 + PLANNING.md
- [ ] Write phase-0 artifacts now unblocked: quorum-spec.md, passphrase-policy.md (from findings 2–4)
- [ ] PAUL init (when run) copies this DISCOVERY.md into `.paul/phases/00-discovery/`

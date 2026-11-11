# WeChain

* **Author:** AN PHÚ WeChain team (brainstorm synthesized by ZCode per /egm-brainstorm)
* **Date:** 2026-11-11
* **Source plan:** `projects/wechain/PLANNING.md` (2026-11-11, approved)
* **Review mode:** BRAINSTORM — 6 Goldfish lenses in parallel (design, codebase-details, zoom-out, comprehension, implementation-readiness, structural). Raw reports retained in session transcript; this brief is the deduplicated synthesis.

## Overview

WeChain is a private Stellar-based Layer 1 (stellar-core, 5 validators, central token WEC, WeChain API Gateway) intended as the shared settlement and asset-tokenization layer for the five-block AN PHÚ ecosystem. All six review lenses support the *business goal* — a common transaction infrastructure for blocks that today have none — but five of six lenses independently reached the same structural verdict about the current design, and the sixth (comprehension) found the document itself gives contradictory answers on its four load-bearing questions. The plan is not yet buildable as written; it needs one architectural decision from the owner before any phase work starts (see Key Decisions D1–D3).

## Analysis

### Cluster 1 — The one-operator trust model voids the chain's core property (3 lenses, CRITICAL)

Design, zoom-out, and structural all converged: Holco operates all 5 validators (Decision #11), one issuer account holds issuance + freeze/revoke over every asset (Decision #3), and from phase 5 all nodes sit in one Data Center (Decision #8). SCP and the 5-node topology exist to arbitrate between independent parties; with one operator there are none. Quorum 3/5 protects against node loss — not against one ops pipeline, one cloud region, one credential compromise, or one malicious operator. Multi-sig thresholds over keys all held in the same operator's KMS add process, not independent trust. Three separate lens-level counter-arguments converged on the same conclusion: *the system as designed pays blockchain prices for database guarantees — an append-only audit table in a Postgres operated by Holco has an identical trust model and blast radius.*

**Not yet answered by the plan:** name the concrete attack or failure a ledger defends against that Holco's own database does not. The only mechanism that would create genuinely external verifiability (BSC hash anchoring) is marked "optional future" (Integration Points) while the explorer is assigned a "transparency" purpose it cannot deliver on a single-operator chain (4 lenses, MEDIUM/LOW).

### Cluster 2 — The gateway is a God component holding the plan's four most valuable assets (2 CRITICAL, 2 HIGH)

Structural and design flagged it CRITICAL: custody + KYC + the payments flow ("endpoint quan trọng nhất") + the admin/multi-sig path sit in one deployable with no HA story, no stateless/stateful statement, and per-app fallbacks that all queue against the same node. Codebase-details made it concrete: `/payments` is POST-only — no idempotency key, no `GET /payments/{id}`, no status model, no error taxonomy — so app retry after timeout double-pays, and a missed webhook is unreconcilable. The plan itself names custodial leak "sự kiện tồn vong" yet specifies the wallet system in one bullet: no key-derivation scheme, no sequence-number management, no reserve-funding policy, no compromise cascade, no breach playbook (implementation-readiness CRITICAL).

### Cluster 3 — Legal model: sequenced after launch and self-contradictory (5 lenses, CRITICAL)

The reward-points framing (Security Considerations) contradicts the token mechanics the same document specifies: user-to-user transfers (Phase 2 testable), shop payment ("Thanh toán WEC"), escrow "giữ tiền" (Integration Points), optional built-in DEX. A lawyer reads "points" (non-transferable, no monetary value); an engineer reads "closed-loop payment instrument" — both faithful readings of the same text. The legal consultation that adjudicates this is scheduled to *complete in phase 5* (Phase Breakdown) while consumer flows go live in phase 2; Open Question 1 schedules advice, not a gate or a fallback profile. New legal input from the zoom-out lens: Vietnam's Law on Digital Technology Industry No. 71/2025/QH15, effective 1 January 2026, formally recognizes digital assets as property — the plan (dated 2026-11-11) still frames the entire regulatory landscape as pre-2026 gray zone. "Reward points" should be one option among at least two, not the default frame.

### Cluster 4 — Effort allocation inverted: off-the-shelf infra over-planned, 100%-custom backend under-planned (3 lenses, HIGH/CRITICAL)

Codebase-details' summary: everything that receives detailed ink (quorum, genesis, validators, Horizon, HSM) is configuration of an off-the-shelf protocol; the component that is 100% custom code — the custodial fintech gateway — is one diagram box. Missing entirely from the plan: **history archives** (Horizon cannot ingest, standby nodes cannot rejoin — the redundancy design is unbootable as specified); the gateway's backing services (DB, KMS, webhook dispatcher, Soroban RPC — absent from every environment table); the **memo grammar** (Settlement and TraceRecord double-book one 28-byte TEXT_MEMO with no namespace or versioning; data entries are mutable and deprecation-prone); **WEC monetary policy** (supply, mint authority flow, backing — not even listed as an open question); **issuance flags** (AUTH_REQUIRED/REVOCABLE/CLAWBACK/IMMUTABLE are a one-way door decided at genesis); the trace payload off-chain store; and the **actor map** (Holco, VNeRM, VIFC, Ap Dramas never defined; Data Model says each Member runs a validator while Decision #11 says Holco runs all 5 — two readings of who operates the network).

### Cluster 5 — Coverage, sequencing, and ops gaps (4 lenses, HIGH)

- **Escrow has no phase and no audit slot**: Decision #4 says Soroban escrow "từ đầu", Phase 1's `/payments` includes escrow, but Soroban first appears in phase 4 for trace/vesting; AEGIS never fires on a contract holding consumer money.
- **Donate/Media and Robot Shop appear in no phase** — the chain's stated scope is 5 blocks; the phase plan onboards 3.
- **Phase 1's testable depends on phase 2 work** (WeRWA integration) — needs a chain-native acceptance harness; and phase 1 already carries consumer custody before console, explorer, HSM, or legal clearance exist.
- **No operations layer**: no staffing table, no budget, no schedule, no on-call, no runbooks, no DR/RTO/RPO anywhere — for private stellar-core ops the plan itself calls "phần ít tài liệu nhất của stack". Correlated 2-node loss (realistic, not exotic) halts all five blocks' settlement simultaneously; no degraded-mode policy exists.
- **Phase 5 is a mega-migration** (DC move + HSM + GitLab CI in one phase on a live network) with "ổn định" as the only gate.
- **Staging (3-node) cannot validate production (5-node) quorum behavior**; the "3/5 still alive" availability claim is asserted, not derived from a quorum set that does not exist yet.

## Goals vs. Non-Goals

* **In-Scope Goals (plan as written):** unified settlement for 5 blocks; WEC as central token; asset tokenization (IP/energy/RWA in phase 4); Deti traceability; custodial consumer wallets via ecosystem apps; self-hosted explorer + admin console; cloud-first → own DC at phase 5.
* **The plan has no Non-Goals section** — nothing states what WeChain will *not* do (public trading? fiat conversion? cross-chain beyond the optional anchor?). Four lenses flagged this; partners will assume capabilities. A permitted-flows statement for WEC (see D3) doubles as the non-goals list.

## Alternatives Weighed

| Alternative | Where it stands |
|---|---|
| **Hyperledger Besu + QBFT** | Rejected in ideation (chain-vs-chain criteria: would re-create the token-contract audit burden) — the rejection reasoning holds |
| **Cosmos SDK / Geth fork** | Rejected in ideation — reasoning holds |
| **Postgres + hash-chained append-only audit table** | **Never compared** — all 6 lenses surfaced this as the missing baseline; identical trust model at a fraction of cost as currently designed |
| **Immutable-ledger DB (immudb class)** | Middle option never considered |
| **Private-chain-as-a-service / tokenization platform** | BaaS or Tokeny-class vendors would cover the phase 4 RWA scope and eliminate the specialist-ops burden; never considered |
| **Public Stellar + anchor** | Public fees are already negligible; custodial model keeps consumers off-chain anyway; never compared |

## Key Decisions & Staging for Next Steps

**D1 — RESOLVED 2026-11-11: option (a) — keep the chain, fix the trust architecture.** Validator-distribution exit criteria are now hard phase gates (≥2 validators outside Holco, ≥2 failure domains, before phase 2 consumer value moves), BSC hash anchoring is promoted to a phase-2 requirement, and the plan's Problem Statement now states honestly what the ledger protects against (app teams and outsiders — not the operator). All refinements D2–D6 merged into `PLANNING.md` v2 (2026-11-11): gateway 2-plane split, legal gate + WEC permitted-flows statement (Law 71/2025/QH15 evaluated alongside reward points), full 5-block coverage (Robot Shop phase 2, Donate/Media phase 4 after external contract audit), spec package as phase-1 blocking inputs, operations layer (staffing, runbooks, DR gates, /paul:discover go/no-go rule).

**D2 — Gateway decomposition + payment contract (phase-1 prerequisite).** Split into a stateless ledger-proxy plane (no PII, no keys) and an isolated custody/identity plane; specify idempotency keys, payment status model, error taxonomy, webhook signing/retry/dead-letter, and a full service inventory per environment before any gateway code.

**D3 — Legal gate + WEC permitted-flows statement.** A normative statement of what WEC is (nature, convertibility, transfer rules, banned flows) plus a points-safe fallback profile; legal sign-off becomes a hard gate before phase 2 consumer launch (not phase 5); brief the advisor on Law 71/2025/QH15 as an alternative to the points frame.

**D4 — Complete coverage:** assign donate/livestream and Robot Shop to explicit phases or declare them out of scope; give Soroban escrow a named phase + external audit gate; decouple phase 1 acceptance from WeRWA (synthetic harness).

**D5 — Specification package before build:** history archives (all environments), memo grammar v1, WEC monetary policy + per-asset issuance flags, custodial wallet design doc with named owner, actor map (legal entities ↔ roles ↔ product lines), member lifecycle (join/suspend/exit), staging-as-5-node quorum rehearsal.

**D6 — Operations section:** staffing table (node operator, security engineer, on-call), budget lines, runbooks (genesis, rejoin, upgrade voting, archive recovery, chain-halt degraded mode), DR gates in the Quality Gates table, and a go/no-go rule attached to /paul:discover.

**Carry-forward if D1 = (a) or (b):** /paul:discover scope must extend to archive strategy, fee/reserve economics, and custodial account model (account-per-user vs pooled) — all flagged as missing foundations, all cheap to research before code.

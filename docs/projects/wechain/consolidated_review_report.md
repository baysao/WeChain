# Consolidated Review Report — wechain.md

* **Review:** /egm-review (Preset 1 — Consolidated, all rubrics)
* **Date:** 2026-11-11
* **Target:** `docs/projects/wechain/wechain.md` (FeatureRange 1–178, DetailedRange 179–264)
* **Stages run:** 5 (Zoom Out), 6 (Comprehension), 7 (Critic: design/structural/style), 8 (Intermediate Zoom Out), 9 (Implementation Readiness: impl-readiness/codebase-details/style)
* **Raw reports:** `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md`, `intermediate_zoom_out_report.md`, `implementation_readiness_report.md`

## Verdict

The document survived comprehension at the paraphrase level (a fresh reader restates the design correctly) and its candor is real — but **11 consolidated Blockers stand, and Stage 8's combined reading escalated the central issue from "poorly justified primary" to "architecture-default problem"**: the document contains no mechanism that ever causes the chain to acquire the properties that justify it (the gate is gameable, branch-less, pivots on an undefined actor; issuance stays centralized; 5a re-concentrates). Per the design's own conventions, this needs an owner decision on the architecture default before wording fixes are worth applying.

## 🔴 Blockers (consolidated)

| # | Blocker | Sources |
|---|---------|---------|
| B1 | **Chain-first default unenforceable + circular rejection**: phases 1–2 pay Layer-1 prices for DB-equivalent trust (doc's own admission); fallback triggers only on ops cost, never trust; rejection ground is "the ecosystem is committed" (not technical). Stage 8: this is an architecture-default problem — invert the default OR write it as a labeled strategic commitment with an automatic gate-failure fallback at a named date. | S5-B1, S7-design-4, S7-struct-6, S7-style-2/3, S8-B1 |
| B2 | **Validator-distribution gate broken three ways**: gameable (counts node operators, not key custody or quorum-config authority), no fail state, pivots on Holco — the actor the document itself cannot define. Redesign: 3 verifiable conditions (outside operators + keys on partner infra + multi-party quorum-change sign-off), defined failure branch with deadline, inline Holco structural definition. | S7-design-1, S7-struct-7, S6-B3, S8-B1 |
| B3 | **WEC economic nature undefined** — "settlement" vs "points" produce two different phase-2 products; "points-safe fallback profile" appears once, never defined. Define permitted consumer flows for phase 2 + define the points-safe profile at first use. | S6-B1, S5-M5 |
| B4 | **The Problem contradicts the trust statement**: "neutral record" claim vs operator exemption; fee rationale (Problem) vs fee concession (Alternatives). Rewrite The Problem to claim exactly what the design delivers; make neutrality an explicitly conditional, post-gate property; strike the fee argument. | S7-struct-B1, S7-style-2 |
| B5 | **Detailed Implementation fails the Zero-Decision Rule**: promises "schemas and interfaces only", delivers none; migrations 001–005 unschema'd and ungated by the custody doc; payment contract, error taxonomy, idempotency semantics, canonicalization encoding all implementer inventions. Either embed schemas/contracts per file row or name the Phase 0 artifact that contains each. | S9-impl-B1, S9-code-B1 |
| B6 | **[OWNER]/gate mechanism under-applied**: 4+ unmarked decision dependencies (gateway language → Plane B/webhooks/memo-grammar; cross-app identity → migrations 001–002 + key-derivation; KYC flow → kyc-flow; KMS choice → signing-client); numbered gate list omits its own [OWNER] gates and several design-declared hard stops (Actor Map, monetary policy, chain-halt policy, genesis check). | S9-impl-B2, S9-code-7/10, S9-style-7 |
| B7 | **Missing Risks & Mitigations section** (standard-mandatory): issuer-key loss, KMS compromise, custody breach cascade, archive loss, chain halt, scalability limits with numbers — none consolidated anywhere in the feature range. | S7-style-B1, S7-design-8, S7-struct-9 |
| B8 | **Phase 5a re-concentration contradicts the failure-domain gate** — end state is one DC, one operator, one failure domain; no post-migration constraint stated. Standing gate: ≥2 failure domains persist after 5a (warm cloud standby, second site, or retained external validator slots); re-evaluate distribution gate at 5a. | S5-M3, S7-design-7, S7-struct-5, S8-B1 |
| B9 | **Data Flow diagram contradicts the Components table on the ledger write path** — Horizon as "only read/write path" vs Plane A sending tx directly; Plane B's signed-tx route back to the network is invisible. Fix to one submission path; show the signed-envelope flow. | S6-B2 |
| B10 | **Phase 0 incomplete as the blocking-input phase**: missing member-lifecycle spec, cross-app identity/JWKS spec, WEC permitted-flows statement (has no home in any phase), idempotency contract, issuer key ceremony + key-escrow procedure, and (Stage 8) `trust-architecture.md` (gate conditions, failure branch, post-gate boundary, issuance co-signer plan). | S8-M2, S9-impl-5, S9-code-12, S9-style-8 |
| B11 | **No multi-party governance mechanism anywhere** — quorum changes, gate evaluation, fallback trigger, namespace registry, monetary policy all resolve to Holco or solo processes. Name the minimal mechanism (2-of-N signing on quorum-set and issuer changes; a fallback-trigger owner outside the operator's boundary). | S8-M3 |

## 🟡 Major (consolidated)

| # | Major | Sources |
|---|-------|---------|
| M1 | Custody account model (pooled vs per-user) decides whether the ledger is the settlement layer or a netting log — state both branches' data-flow consequences before the alternatives verdict is final; mark the goal conditional. | S5-M4, S7-design-9, S8-M1 |
| M2 | Issuance authority stays centralized post-gates (mint/freeze/clawback in one account behind one KMS) — external co-signers or explicit residual-power statement with compensating controls. | S7-design-2 |
| M3 | Issuance flags (one-way door) pinned before the legal frame that determines their correct values — sequence flag pinning after the legal decision or prove invariance across outcomes. | S7-design-3 |
| M4 | BSC anchoring overstated: buys tamper-evidence/timeline commitment, not integrity verification; partner verification procedure undefined; "without network access" literally false. | S7-design-5, S7-style-4, S6-N |
| M5 | Availability model deferred: quorum claims asserted while inputs are open questions; chain-halt degraded mode is an open question instead of a design requirement with per-app behavior; Plane B total-halt SPOF with no HA/RTO/RPO in the spec. | S7-struct-4/3, S5-M1 |
| M6 | KMS couples issuer/admin/custody keys into one compromise domain, defeating the 2-plane blast-radius split; Plane B isolation is namespace-level, below the stated "network zone" boundary — enumerate NetworkPolicy/egress files or downgrade the claim. | S7-struct-2, S9-code-11 |
| M7 | Gateway reuse never surveyed: SDF Anchor Platform (SEP-10 auth, SEP-12 KYC, tx submission) + custodial SDKs cover much of Plane A/B — add an Open Question on what is liftable under private Horizon. | S5-M6 |
| M8 | Phase-1 file table holes: WeRWA sandbox stub missing; `006_members.sql` + asset migrations missing (root entity unpersisted); no CI/Dockerfile/build manifests for phases 1–4; Soroban RPC absent from environments; admin routes assigned to no plane; standby node config unaccounted; runbooks placed in 5a/5b though chain-halt + key-compromise are due phase 1; load-test artifact missing from phase 1. | S9-impl-3/5, S9-code-3/4/5/6/9/16, S9-style-3/4/5/6/9 |
| M9 | Testable criteria unverifiable: no RTO/RPO values, no throughput numbers, "N days" unspecified, "~5s" conditional unresolved, block-lag threshold deferred with no deadline — every drill needs a pass threshold; every deferred number needs owner + deadline. | S9-impl-7 |
| M10 | Path self-contradiction: Phase 0 row says `docs/projects/wechain/wechain.md` (new) while the doc lives at `docs/projects/wechain/wechain.md` — correct path + operation; fix mixed path bases (repo-root vs app-root) in one table. | S9-impl-1/2, S9-code-2, S9-style-B1 |
| M11 | Undefined load-bearing terms: Holco, VNeRM, Ap Dramas, ROVELA/Keiretsu/Sapien, /paul:discover, Soroban, BSC, Actor Map, "extinction-event component" — glossary or expand at first use; workflow-tool references opaque. | S6-M2/M5, S7-style-5, S9-style-8 |
| M12 | Trace payload store is a TBD footnote under a load-bearing Goal — named component with durability, retention, ownership; payload-store trust assumption stated; namespace registry + gate-artifact naming (legal-signoff.md, validator-operator register) missing. | S7-struct-8, S7-design-11, S9-impl-N, S9-code-15 |
| M13 | Goals unmeasurable: "near-zero cost" (no number), "periodic" vs "hourly/daily" cadence undecided, no success metrics anywhere. | S7-style-6, S7-design-11 |
| M14 | Validator gate needs candidate operators + mechanism: nothing identifies who the external entities could be or binds them. | S6-M4, S7-struct-7 |

## 🟢 Nit (consolidated)

| # | Nit | Sources |
|---|-----|---------|
| N1 | Explorer premature on single-operator chain — defer or merge into console. | S5-N1 |
| N2 | Formatting: blank line before Alternatives; process narration ("six-lens review", "Honest assessment", finalization note) → cut or cite once; The Problem argues the solution (dup of Overview/Alternatives). | S5-N3, S7-style-N1/N2, S7-struct-N2 |
| N3 | Acronyms/terminology: RWA, VIFC, SĐT+CCCD, "quorum health liên tục" (Vietnamese in English rationale), standby-vs-backup drift, trace stage numbering, "AN PHÚ holding" casing; no References block. | S6-N, S7-style-N4, S9-style-N |
| N4 | Phase 0 "no code" label ships executable config — relabel "no application code". | S6-N, S9-code-N |
| N5 | Node TOML staging coverage (×5 vs ×6/standby); `infra/archive/` spec-vs-script ambiguity; anchoring gas-funding key custody; monitoring alerting/log backend unnamed; design-system artifacts not copied into repo; phases 3/5a/5b test files; 5a/5b rows lack sub-phase tags; file Create/Modify/Delete markers inconsistent. | S9-code-13/14/15/17/18/19, S9-style-N |
| N6 | BSC anchoring re-introduces public-chain gas dependency the Problem cites as avoided — acknowledge + cadence trade-off. | S7-struct-N |

## Traceability Matrix (raw → consolidated)

| Raw finding | Consolidated |
|---|---|
| S5-B1, S7-design-4, S7-struct-6, S7-style-2/3, S8-B1 | B1 |
| S7-design-1, S7-struct-7, S6-B3 | B2 |
| S6-B1, S5-M5 | B3 |
| S7-struct-B1, S7-style-2 | B4 |
| S9-impl-B1, S9-code-B1 | B5 |
| S9-impl-B2, S9-code-7/10, S9-style-7 | B6 |
| S7-style-B1, S7-design-8, S7-struct-9 | B7 |
| S5-M3, S7-design-7, S7-struct-5, S8-B1 | B8 |
| S6-B2 | B9 |
| S8-M2, S9-impl-5, S9-code-12, S9-style-8 | B10 |
| S8-M3 | B11 |
| S5-M4, S7-design-9, S8-M1 | M1 |
| S7-design-2 | M2 |
| S7-design-3 | M3 |
| S7-design-5, S7-style-4 | M4 |
| S5-M1, S7-struct-3/4 | M5 |
| S7-struct-2, S9-code-11 | M6 |
| S5-M6 | M7 |
| S9-impl-3/5/6, S9-code-3/4/5/6/9/16, S9-style-3/4/5/6/9 | M8 |
| S9-impl-7 | M9 |
| S9-impl-1/2, S9-code-2, S9-style-B1 | M10 |
| S6-M2/M5, S7-style-5 | M11 |
| S7-struct-8, S7-design-11, S9-impl-N, S9-code-15 | M12 |
| S7-style-6, S7-design-11 | M13 |
| S6-M4 | M14 |
| S5-N1–N3, S6-N, S7-N, S9-N | N1–N6 |

## What survived (per Stage 8)

Phase-0 blocking discipline, memo-grammar conformance gate, Soroban external-audit gate, drill-based acceptance, two-plane swap-cheap property, and the document's candor are sound. The comprehension paraphrase matched the design intent at the system level — the divergence risk is concentrated in WEC's economics, the actor identities, and the write-path contradiction.

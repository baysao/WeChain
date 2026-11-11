# Goldfish Annotated Review Report

**Target:** `docs/projects/wechain/wechain.md` (full file)
**Findings source:** `consolidated_review_report.md` (11 Blocker, 14 Major, 6 Nit)
**Owner decision input (2026-11-11):** D1' = chain primary is a **labeled strategic commitment** (not an engineering claim); automatic fallback triggers on distribution-gate failure at a named date.

## Prioritized Findings & AI Suggestions

### [B1] Chain-first default unenforceable + circular rejection — Severity: Blocker
* **Affected Scope:** Non-Goals, Alternatives Considered (Postgres row), fallback trigger wording
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Owner decision D1' supplies the missing ground: the doc must state the strategic-commitment label explicitly and wire the automatic fallback.
* **Proposed Edit:**
    * Location: Alternatives Considered (Postgres row) + Non-Goals (operator item) + Sequencing gates
    * Change: Postgres row rejection ground → "Strategic commitment (owner decision 2026-11-11): the ecosystem chooses the chain path deliberately at known trust/cost parity with the DB fallback through phase 2 — this is a board-level choice, not an engineering rejection." Add fallback trigger: "If the validator-distribution gate has not passed by its named deadline, the DB-first path activates automatically for consumer value; the chain continues as internal audit infrastructure."

### [B2] Validator gate broken three ways (gameable, branch-less, undefined pivot actor) — Severity: Blocker
* **Affected Scope:** Goals, Components, Enforced Boundaries
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Three lenses converged; redesign is stated, mechanical to apply.
* **Proposed Edit:**
    * Location: Goals + new gate definition block
    * Change: Gate becomes 3 verifiable conditions: (i) outside entities operate the nodes, (ii) signing keys generated and held on infrastructure those entities control, (iii) quorum-set changes require multi-party sign-off including outside validators. Failure branch: at gate deadline without pass → consumer value holds at points-safe profile + DB-first fallback activates. Add Holco inline structural definition ("the operating unit appointed by the holding to run validators and gateway ops; legal identity pending — see Open Questions").

### [B3] WEC economic nature undefined — Severity: Blocker
* **Affected Scope:** Goals, Non-Goals, Open Questions
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Points-safe default profile is already implied by Design Decision #14; making it explicit at first use is mechanical.
* **Proposed Edit:**
    * Location: Non-Goals + Open Questions
    * Change: Define points-safe profile at first use: "non-transferable between end users, redemption only via holding-operated flows, no VND buy-in; permissibility of consumer→merchant payment deferred to the legal gate." State phase-2 ships this profile unless the legal gate approves the transferable model in writing.

### [B4] The Problem contradicts the trust statement (neutral record, fee rationale) — Severity: Blocker
* **Affected Scope:** The Problem
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Pure text alignment; no new decisions.
* **Proposed Edit:**
    * Location: The Problem (paragraphs 1–2)
    * Change: Replace "neutral record" with "a shared settlement API and append-only audit trail binding app teams and outsiders, with conditional neutrality after the distribution gate"; strike the fee argument (keep closed validator set + issuance control as the rejection grounds).

### [B5] Detailed Implementation fails Zero-Decision Rule (no schemas, migrations ungated) — Severity: Blocker
* **Affected Scope:** Detailed Implementation preamble + Phase 0/1 tables + Sequencing gates
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Fix by naming Phase 0 artifacts per dependent file (embedding schemas in a design doc contradicts its altitude; the artifact-reference pattern satisfies the rule).
* **Proposed Edit:**
    * Location: Phase 0 table + gate 2 + Phase 1 rows
    * Change: Gate 2 extended: "custody-design.md blocks `gateway-plane-b/` AND migrations 002–003"; new gate: "payment-contract.md blocks `routes/payments`"; Phase 0 adds `payment-contract.md` (request/response, status model, error taxonomy, idempotency semantics), `trace-canonicalization-spec.md` (encoding rules), and per-migration artifact mapping (001→identity spec, 002–003→custody-design, 005→payment-contract).

### [B6] [OWNER]/gate mechanism incomplete — Severity: Blocker
* **Affected Scope:** Detailed Implementation preamble + Phase 1 rows + gate list
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Marker application is mechanical.
* **Proposed Edit:**
    * Location: Phase 1 rows + Sequencing gates
    * Change: Add markers: `gateway-plane-b/`, `webhooks/dispatcher`, `memo-grammar/*` → **[OWNER: language]**; migrations 001–002, `wallets/key-derivation` → **[OWNER: cross-app identity]**; `users/kyc-flow` → **[OWNER: KYC verify flow]**; `kms/signing-client` → **[OWNER: KMS product]**. Gate list extended with those four + Actor Map + monetary policy + chain-halt policy + genesis check.

### [B7] Missing Risks & Mitigations section — Severity: Blocker
* **Affected Scope:** New section after Non-Goals
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Standard-mandatory; content exists scattered across PLANNING.md — consolidation is mechanical.
* **Proposed Edit:**
    * Location: New `## Risks & Mitigations` section
    * Change: Rows: single-operator trust window (mitigation: distribution gate + strategic-commitment fallback), chain halt (mitigation: degraded-mode requirement, per-app table placeholder), issuer-key loss (mitigation: key ceremony + shard escrow, phase 0 artifact), KMS compromise (mitigation: key-domain split, M6), custody breach cascade (mitigation: float cap + cascade runbook phase 1), scalability limits (numbers from /paul:discover — owner+deadline attached).

### [B8] Phase 5a re-concentration contradicts failure-domain gate — Severity: Blocker
* **Affected Scope:** Deployment Environments (production, 5a)
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Standing-constraint wording; mechanical.
* **Proposed Edit:**
    * Location: Production paragraph + Phase 5a
    * Change: "≥2 failure domains persist after 5a" as a standing gate: external validators retain independent operation through 5a (or the distribution gate is re-evaluated); single-DC end state registered as accepted risk with compensating DR (warm cloud standby retained).

### [B9] Diagram vs Components write-path contradiction — Severity: Blocker
* **Affected Scope:** Technical Plan (Components + Data Flow)
* **AI Suggestion:** PROPOSE FIX
* **Justification:** One submission path must be chosen; Horizon is the stated invariant — direct core submission is the error.
* **Proposed Edit:**
    * Location: Components row (Horizon) + Mermaid diagram
    * Change: Components: "Horizon — the only ledger submission and read path; Plane B signing produces envelopes that Plane A submits via Horizon." Diagram: remove `A -->|tx| L`; add `B -->|signed envelope| A` and `A -->|submit via Horizon| H`.

### [B10] Phase 0 incomplete as blocking-input phase — Severity: Blocker
* **Affected Scope:** Phase 0 table
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Row additions are enumerated by the findings; path fix included.
* **Proposed Edit:**
    * Location: Phase 0 table
    * Change: Add rows: `docs/projects/wechain/trust-architecture.md` (gate conditions, failure branch + date, post-gate boundary, issuance co-signer plan), `member-lifecycle.md`, `wec-permitted-flows.md`, `identity-federation.md` (JWKS spec), `payment-contract.md`, `trace-canonicalization-spec.md`, `key-ceremony.md` (issuer key ceremony + shard escrow). Fix design-doc row: `docs/projects/wechain/wechain.md` — finalize in place (no docs/designs/ copy).

### [B11] No multi-party governance mechanism — Severity: Blocker
* **Affected Scope:** New subsection under Technical Plan
* **AI Suggestion:** PROPOSE FIX
* **Justification:** Minimal mechanism stated in findings; owner may expand later.
* **Proposed Edit:**
    * Location: New `### Governance` subsection
    * Change: "Quorum-set changes and issuer-account structural changes require 2-of-N sign-off where N includes at least one outside validator operator (post-gate). Fallback-trigger evaluation is owned by a named governance role outside Holco's ops boundary. Memo-grammar namespace registry owned by the holding's coordination role."

### [M1] Custody model decides what the ledger is for — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Architecture section states both branches' data-flow consequences; Goal 1 marked conditional on the /paul:discover outcome.
### [M2] Issuance authority centralized post-gates — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Non-Goals adds residual-power statement; compensating controls: time-locked issuance + external mint-approval flow (trust-architecture.md).
### [M3] Issuance flags pinned before legal frame — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Ledger Mechanics: "flags pin at genesis only for the points-safe profile; the transferable-model flag set is pinned at the legal-gate decision, before any transferable flow goes live."
### [M4] Anchoring goal overstated — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Goal 4 reworded to "tamper-evidence and timeline commitment"; verification procedure (what partners compare, payload trust) named as part of `trace-canonicalization-spec.md`.
### [M5] Availability deferred — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Topology rows marked provisional pending /paul:discover; chain-halt degraded mode promoted to named design requirement with per-app placeholder table (numbers from discovery).
### [M6] KMS key-domain coupling; Plane B isolation below stated boundary — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Components: split key domains (issuer/admin structural keys vs custody hot keys, distinct compromise cascades); k8s row: enumerate NetworkPolicy/egress files for Plane B.
### [M7] Gateway reuse survey missing — Severity: Major
* **AI Suggestion:** PROPOSE FIX — New Open Question: which gateway functions lift from SDF Anchor Platform / custodial SDKs under private Horizon; /paul:discover scope extended.
### [M8] Phase-1 file table holes — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Add rows: `integrations/werwa/` sandbox stub (phase 1, legal-gate caveat), `006_members.sql` + `007_assets.sql`, `.github/workflows/ci.yml` + Dockerfiles, Soroban RPC service, admin-endpoint plane assignment, standby node config (×6), runbook split by need-date (chain-halt, key-compromise, genesis, rejoin, archive recovery, upgrade voting → phase 1), `tests/load/` phase 1.
### [M9] Testable criteria unvalued — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Each drill row gets a pass-threshold placeholder with owner+deadline; values escalated (see below).
### [M10] Path self-contradiction — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Covered by B10 edit; annotate doc rows as repo-root-relative.
### [M11] Undefined load-bearing terms — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Add Glossary section: Holco, VNeRM, Ap Dramas, ROVELA/Keiretsu/Sapien (one line each), /paul:discover, Soroban, BSC, Actor Map, RWA, VIFC.
### [M12] Payload store TBD + registry/artifact naming — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Components adds Trace Payload Store row (durability, retention, ownership); memo namespace registry file added; gates name emitted artifacts (`legal-signoff.md`, `validator-operator-register.md`).
### [M13] Goals unmeasurable — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Fee ceiling, cadence, throughput placeholders with /paul:discover owner+deadline; "without access to the private network" rewording.
### [M14] Gate needs candidate operators — Severity: Major
* **AI Suggestion:** PROPOSE FIX — Open Questions gains "candidate external validator operators" row; names escalated.

### [N1] Explorer premature — Severity: Nit
* **AI Suggestion:** PROPOSE FIX — Merge record-visibility view into console; standalone explorer deferred to post-gate phase.
### [N2] Process narration + formatting — Severity: Nit
* **AI Suggestion:** PROPOSE FIX — Cut meta-commentary; cite concepts_brief.md once; blank line before Alternatives.
### [N3] Acronyms/terminology — Severity: Nit
* **AI Suggestion:** PROPOSE FIX — Covered by M11 glossary + casing fix.
### [N4] Phase 0 "no code" label — Severity: Nit
* **AI Suggestion:** PROPOSE FIX — Relabel "no application code".
### [N5] Inventory nits (staging ×6, archive spec/script, anchor-key custody, alerting/log backend, design-system artifacts, test files for 3/5a, sub-phase tags, markers) — Severity: Nit
* **AI Suggestion:** PROPOSE FIX — Mechanical row fixes.
### [N6] BSC gas dependency acknowledgment — Severity: Nit
* **AI Suggestion:** PROPOSE FIX — One sentence in Integration Points.

## ESCALATE (owner knowledge required)

1. **Fallback trigger calendar date** — D1' requires a named deadline for the distribution gate; propose "phase-2 entry review" but the explicit date is the owner's.
2. **Candidate external validator operators** — names of legal entities to approach (M14).
3. **Numeric thresholds** — RTO/RPO, throughput, block-lag, fee ceiling (M9/M13) come from /paul:discover with owner+deadline, not from this session.

## DECLINE

None — all findings were code-grounded and survived three-lens convergence; nothing met the Nit-worth-skipping bar.

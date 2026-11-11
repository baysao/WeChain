# Intermediate Zoom Out Report — wechain.md (Stage 8)

* **Stage:** 8 (Intermediate Zoom Out)
* **Date:** 2026-11-11
* **Target:** `docs/projects/wechain/wechain.md` (full file) against Stage 5/6/7 reports
* **Reviewer:** egm-zoom-out (fresh-context Goldfish, zoom-out standard)

## (a) Does the accumulated critique change the altitude-level verdict?

**[Blocker] Yes — the combined findings convert the Stage-5 justification problem into an architecture-default problem, and no wording fix can close it.**

Stage 5 established phases 1–2 have identical trust to the Postgres fallback at higher cost. Stage 7 then showed the only mechanism that would ever make the chain worth its cost — the validator-distribution gate — is (i) gameable (design: node operators ≠ independent trust), (ii) branch-less on failure (Stage 5 + structural), and (iii) built on an actor the document cannot define (Stage 6 Blocker). Even on gate success, issuance authority stays centralized and Phase 5a re-concentrates all validators into one DC. The future value that justifies the chain is unguaranteed on arrival, unsecured when it arrives, and unretained after.

This is a verdict on the architecture, not the prose: the chain-first default is not repairable by edits; it is either invertible (DB-first, chain behind a proven-value gate) or it is a strategic commitment that must be labeled as non-technical with an automatic fallback trigger.

Recommendation: either invert the default (Postgres hash-chain primary; chain promoted only when ≥2 genuinely independent external validators are an operating fact, not a gate), or add one paragraph stating "the chain path is a board-level strategic commitment, accepted at known trust/cost parity with the DB fallback through phase 2" and hard-wire the fallback to fire on gate failure at a named date.

## (b) Do the document's additions and mitigations survive the combined reading?

**Confirmed / aggravated:**

- Stage 5 Blocker (chain unjustified early) — **aggravated**: every safeguard added since Stage 5 (alternatives table, honest concession, "swap is cheap") taxes only the chain path; the DB path carries none of them.
- Validator gate has no failure branch — **confirmed and aggravated**: gameable (design), branch-less (structural), pivot actor undefined (comprehension). Three independent attacks on one mitigation means redesign, not rewording.
- 5a re-concentration — **confirmed** by both design and structural lenses; doc unchanged.
- WEC purpose unstated — **confirmed and aggravated** by Stage 6's Blocker: the phase-2 economic nature is unimplementable-as-written.
- Gateway reuse survey (SDF Anchor Platform/SEP) — **confirmed, unaddressed**; compounded by the KMS key-domain coupling finding.
- Stage 6 Blockers (diagram-vs-table write path, Holco undefined, WEC ambiguity) — **all stand**.

**Mitigated:**

- The sequencing skeleton survives: Phase-0 blocking discipline, memo-grammar conformance gate, Soroban audit gate, drill-based acceptance criteria are sound.
- The designated fallback now exists — but its trigger remains ops-cost-only, so the trust dimension of the exit is still missing.

## New high-altitude issues (visible only when all finding sets are combined)

**[Major] The document litigates the ledger choice exhaustively while deferring the decision that determines what the ledger is for.** The 7-way alternatives debate is downstream of the unanswered custodial-account-model question: under pooled custody, the gateway DB *is* the settlement layer and the chain records only periodic netting — the alternatives verdict was about the wrong layer. State both custody-model branches' data-flow consequences before finalizing the alternatives verdict.

**[Major] Phase 0 — the doc's answer to "blocking inputs" — contains no trust-architecture artifact**, even though the trust section is the most-attacked part of the design. Add `trust-architecture.md` to Phase 0: three-condition gate definition, failure branch with decision date, post-gate trust boundary, issuance co-signer plan, Risks & Mitigations content.

**[Major] The design's thesis is consortium trust, but the plan creates no multi-party governance mechanism anywhere.** Quorum-set changes, gate evaluation, fallback trigger, memo namespace registry, WEC monetary policy — all resolve to Holco or solo processes. Name the minimal governance mechanism (2-of-N signing on quorum-set and issuer-account changes; a fallback-trigger owner who is not the party the ledger does not defend against).

## Strongest counter-argument (this stage)

Every mitigation this document added under review makes its own primary choice worse off: the gates add cost and delay only to the chain path; the "cheap swap" design removes the chain's only near-term lock-in advantage; the gameable gate means even success does not deliver independent trust; and centralized issuance plus the 5a re-concentration mean the end state at phase 5 has the same effective trust as the Postgres fallback the document itself concedes costs a fraction. At this altitude the honest options are two: invert the default, or write down — as a board decision, not an architecture — that the ecosystem wants a chain and is paying for that preference deliberately. What the document cannot survive is its current posture: an engineering spec whose most load-bearing line is "the ecosystem is committed."

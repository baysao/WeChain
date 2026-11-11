# Zoom Out Report — wechain.md (Stage 5)

* **Stage:** 5 (Initial Zoom Out Review)
* **Date:** 2026-11-11
* **Target:** `docs/projects/wechain/wechain.md` (full file)
* **Reviewer:** egm-zoom-out (fresh-context Goldfish, zoom-out standard)

## Findings

**[Blocker] The document proves its own primary architecture fails the simplicity test, and its only exit is unenforceable.**
- Evidence: Non-Goals (line 73) states the ledger does not protect against the operator; the Postgres alternative row (line 174) concedes the fallback "delivers the same trust model as the current design at a fraction of the cost, because one operator runs every validator." The stated reason the chain stays primary is "the ecosystem is committed to the chain path with gates" — an organizational fact, not an architectural argument. The escape hatch is keyed only to "/paul:discover shows private Stellar operations exceed its go/no-go threshold" — an operational-cost criterion with no trust dimension and no number in this doc.
- Why Blocker: phases 1–2 pay full Layer-1 operational cost (quorum spec, genesis, archives, 5-node staging, K3s, monitoring, drills) for guarantees a replicated Postgres hash-chain provides identically. The doc's own Alternatives table says so.
- Recommendation: make the fallback enforceable at the trust altitude, not just the ops altitude. Define the go/no-go threshold numerically in this document, and add a second trigger: if the validator-distribution gate cannot be met by a named deadline, the DB path becomes primary automatically.

**[Major] The phase-2 validator gate is a hard stop with no failure branch.**
- Evidence: Goals and Sequencing gates make ≥2 external-entity validators a precondition for any consumer value; no counterparties are identified and the doc specifies no path if recruitment fails. The program stalls with the chain frozen internal-only and all five blocks still isolated.
- Recommendation: add a decision branch: on gate failure at deadline, either (a) the Postgres fallback becomes primary for consumer value while the chain continues as internal audit infrastructure, or (b) the ecosystem formally accepts indefinite internal-only mode, in writing.

**[Major] Phase 5a contradicts the trust architecture the document just fixed.**
- Evidence: production establishes "5 validators + 1 standby across ≥2 cloud accounts/regions," then phase 5a collapses the entire validator set into one physical Data Center owned by the one party the ledger explicitly does not defend against. From phase 5, one DC failure — or one operator decision — takes down all five blocks.
- Recommendation: keep at least one cloud (or external-partner) validator in the quorum set permanently after 5a, or amend the trust statement to say external verifiability after phase 5 rests solely on BSC anchoring.

**[Major] Altitude inversion: file-level detail is pinned while the most architecture-determining decision is open.**
- Evidence: Detailed Implementation names exact migration files and service modules while the custodial account model ("account-per-user vs pooled ledger") is marked [OWNER] and unresolved. That decision decides whether the ledger is the source of truth for consumer balances or an audit log over gateway-DB balances.
- Recommendation: state the custody-model candidates and their data-flow consequences in the Architecture section; stop naming migration files before it is decided.

**[Major] The document never states what WEC is actually for — and the non-goals strip away every value property it could have.**
- Evidence: Goal 1 promises a usable central token; Non-Goals remove trading, fiat ramps, consumer-to-consumer transfers. Nothing states who mints, against what backing, what a consumer redeems WEC for, or why a token is needed versus internal balance entries in Plane B. In phases 1–3 the design is functionally identical with no token.
- Recommendation: add a paragraph above Goals: WEC's function per phase, minimum viable mint/redemption flow, and whether phases 1–3 need the token on-ledger at all. If the honest answer is "the token matters only from phase 4," say so — it reshapes phase-1 scope.

**[Major] "Leverage existing" is applied to the explorer but not to the gateway — the 100%-custom component.**
- Evidence: the doc verifies an OSS explorer candidate but treats the gateway as fully bespoke; the Stellar ecosystem ships the SDF Anchor Platform (SEP-10 JWT auth, SEP-12 KYC, transaction submission) plus custodial SDKs with sequence management covering much of Plane A/B. No survey of existing components for the gateway exists.
- Recommendation: add an Open Question: which gateway functions can be lifted from the Stellar Anchor Platform / wallet SDKs under a private Horizon, and which are genuinely custom.

**[Nit] Explorer on a single-operator chain is premature scope.** Defer to the phase where the validator gate passes, or merge its access-controlled record view into the console.

**[Nit] Sequencing gates omit the fallback trigger they reference.** Add as gate 0: "/paul:discover go/no-go threshold — if tripped, DB-first path activates."

**[Nit] Formatting:** `## Alternatives Considered` (line 167) is glued to the previous list without a blank line.

## Strongest counter-argument (this lens)

The document establishes that during phases 1–2 the chosen architecture has an identical trust model and worse cost than a hash-chained Postgres table operated by the same single party — and keeps the chain anyway on the grounds that "the ecosystem is committed." Commitment is an input to a decision, never a substitute for one. Both safety valves fail at the moment they would matter: the go/no-go fallback triggers only on operational cost, never on trust value, and its threshold is a number the document never writes down; the validator gate is a hard stop whose failure mode is plan-free limbo. The zoomed-out reader's question — "what does this chain buy that the fallback doesn't, and when?" — the document never answers.

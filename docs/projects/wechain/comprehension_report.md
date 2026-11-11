# Comprehension Report — wechain.md (Stage 6)

* **Stage:** 6 (Comprehension Test)
* **Date:** 2026-11-11
* **Target:** `docs/projects/wechain/wechain.md` — FeatureRange 1–178, DetailedRange 179–264
* **Reviewer:** egm-comprehension (fresh-context Goldfish, no document standard)

## Paraphrase: Feature Spec

A Vietnamese corporate group ("AN PHÚ holding") runs five separate business divisions (an airport/industrial arm with a payments platform called WeRWA, a holding company with an IP platform and data centers, a media/livestream arm with donations, a robot manufacturer with an online shop, and an agri-food company needing supply-chain traceability). Today each division runs its own databases and payment records, so there is no shared, tamper-resistant record of money movement or asset ownership across the group, and outside partners (e.g., agri-food buyers) have no way to independently verify the group's records.

The proposal is to build a private (permissioned) blockchain — specifically a closed Stellar network run by five validator nodes — as one shared transaction layer for all five divisions. It comes with a native group token ("WEC"), a two-part API gateway so internal apps never touch the blockchain directly (one stateless proxy plane for payments/trace, one isolated plane holding customer identity and wallet keys), on-chain issuance of tokenized assets (IP licenses, energy certificates, real-asset instruments), and a traceability feature where only hashes of supply-chain records go on-chain (the records themselves live off-chain, and corrections are new events, never edits). Periodically, hashes of the private ledger are published to a public chain (BSC) so outsiders can verify records weren't rewritten.

The authors are candid about the central weakness: at the start, one internal unit (Holco) effectively controls the network, so the ledger protects against app teams and outsiders but not against its own operator. Before any consumer-facing money moves (phase 2), three hard gates must pass in writing: at least two validators run by legal entities outside Holco, validators spread across at least two failure domains, and legal sign-off of the consumer token model. Building on public chains was rejected (no closed validator set, public transaction graph); a plain append-only Postgres audit table is kept as a designated fallback if operating private Stellar proves too costly, because the gateway design makes swapping the backend cheap.

## Paraphrase: Detailed Implementation

The build is organized as six phases with five hard-stop gates. Phase 0 produces no code — only specification artifacts: an updated planning doc that must pin down the legal identities of the actors (Holco, VNeRM, Ap Dramas), WEC's monetary policy (supply cap, mint approval, initial distribution), asset-class authorization flags, a quorum spec from a discovery exercise (`/paul:discover`), a genesis configuration, a passphrase policy, and a custody design doc (key derivation, sequence management, funding model, compromise handling) with a named owner.

Phase 1 builds the internal-only foundation: local Docker and staging/production network configs, the two gateway planes (Plane A: payments/trace routes with idempotency and JWT verification; Plane B: KYC, wallet key derivation, sequence management, escrow holds, KMS signing), the Postgres schema (with encryption-at-retention columns for KYC per a Vietnamese data-protection decree), HMAC-signed webhooks, the versioned 28-byte memo grammar with a conformance test, a minimal admin CLI, monitoring with numeric quorum-health alerts and correlation-ID logging, and a test harness with quorum-loss, wipe-and-rejoin, and failover drills. Nothing consumer-facing ships here.

Phase 2 turns on consumer value after the legal + validator-distribution gates: real WeRWA and Robot Shop integrations, a full admin web console, a self-hosted explorer with an access/visibility policy, the BSC anchoring job, and load tests shaped by a livestream donation burst. Phase 3 adds Deti traceability: the off-chain payload store, deterministic canonicalization (so any verifier can reproduce the on-chain hash), append-only corrections, and an mTLS batch-write SDK for Deti. Phase 4 adds tokenization issuance flows (IP, energy, RWA with holder-rights notices), Soroban smart-contract escrow for donations (only behind an external audit), Donate/Media integration, and a proper eKYC provider adapter replacing the minimal phone+ID check. Phase 5a/5b migrate validators from cloud into the holding's data center via a rolling replica-and-shift procedure with a warm rollback window, move keys to HSM (rehearsed first on staging), and port CI, closing with a set of rehearsed operational runbooks.

The gating order is explicit: quorum spec blocks phase 1; the custody doc blocks Plane B; memo-grammar conformance blocks WeRWA and Deti integrations; legal sign-off plus validator distribution block phase 2; the external audit blocks the phase-4 donation flow. Two decisions are flagged as owned by the user: the gateway implementation language (Node vs Go) and the custody account model.

## Findings

**[Blocker] WEC's economic nature is unresolved in the spec, so two readers implement different products.** Goal 1 promises "one settlement layer… with a central token (WEC) usable inside the ecosystem" — "settlement" reads as real money moving. Non-Goals forbid consumer user-to-user transfers until a legal gate approves "that specific flow (the points-safe fallback profile is non-transferable)". Reader A concludes phase 2 ships consumer payments in WEC; reader B concludes phase 2 ships non-transferable loyalty points and that "WeRWA payments" means something else entirely. Compounding this, "points-safe fallback profile" appears exactly once and is never defined. Recommendation: state explicitly which consumer flows are in scope for phase 2 and define "points-safe fallback profile" at first use with its permitted flow list.

**[Blocker] The Data Flow diagram contradicts the Components table on the ledger write path.** Components says Horizon is "the only ledger read/write path the gateway uses"; the diagram shows Plane A talking REST to Horizon *and* sending `tx` directly to the Stellar network. A fresh implementer cannot tell whether transactions are submitted via Horizon or straight to stellar-core — different failure modes, latency, error surfaces — and the error taxonomy depends on the answer. Related gap: no arrow from Plane B's signing back into the submission path. Recommendation: fix the diagram to one submission path and show where signed transactions flow.

**[Blocker] The trust architecture pivots on an actor the document itself cannot define.** The trust statement and validator gate are built around Holco as "the operating unit," yet Open Questions admits Holco's legal identity is unknown. A reader cannot evaluate "no protection against the operator" without knowing who the operator is. Recommendation: define Holco's structural role inline (what "operating unit" means, who appoints it) even if legal registration is pending.

**[Major] VNeRM, Ap Dramas, and "Actor Map" are undefined terms used as load-bearing actors.** One-line definitions at first mention; describe what the Actor Map is and where it lives.

**[Major] "Six-lens review" is cited twice as the source of the trust design but never enumerated.** List the six lenses in one sentence or link the review document.

**[Major] The validator-distribution gate assumes external validators will exist, with no mechanism stated.** Nothing says who candidate operators could be or what happens if none can be found by phase 2. State candidates and the consequence of gate failure.

**[Major] Whether the "no protection against Holco" caveat expires after the gate is ambiguous.** After the gate, Holco still runs 3 of 5, still holds issuer keys, still controls KMS — the document never says what the trust boundary looks like post-gate. One sentence on the post-gate trust boundary and key custody.

**[Major] "No fiat on/off-ramp" versus "VND backing" pull in opposite directions.** Clarify whether "backing" means full redeemability (deferred), accounting-only pegging, or something else.

**[Major] The design document's canonical path is self-inconsistent.** Phase 0 says the finalized design lives at `docs/projects/wechain/wechain.md`; this document sits at `docs/projects/wechain/wechain.md`. Correct the Phase 0 row or explain the two-file relationship.

**[Major] Phase 2 references a "phase-1 stub" that Phase 1 never creates.** `integrations/werwa/` — "Phase-1 stub becomes the real integration" — but the Phase 1 file table lists no WeRWA stub. Add it to Phase 1 or reword.

**[Major] The app-versus-member caller classification is never assigned per division.** Apps use JWTs; member backends use mTLS + API key — but nothing assigns WeRWA, Robot Shop, Donate, Media, Deti to a side or states the criterion. Add a mapping table.

**[Major] Workflow tooling references are opaque to anyone outside the drafting process.** `/egm-draft`, `/paul:discover`, `/seed launch`, "PAUL", "Step 6.1 reconciliation" — link or footnote each once.

**[Nit] "Extinction-event component" is undefined jargon.** Name the component explicitly and define the term once.

**[Nit] Terminology drift: "standby" node vs "backup node"; "trace stage 1/2" numbering never defined.** Use one word; define stage numbering.

**[Nit] Acronyms and borrowed phrases left unexpanded.** RWA, VIFC, SĐT+CCCD, "SAP-adapted design system", Decree 13/2023, Soroban — expand or footnote at first use.

**[Nit] "Without network access" in the external-verifiability goal is ambiguous.** Reword to "without access to the private network."

**[Nit] Phase 0 is labeled "no code" but ships executable configuration.** Relabel (e.g., "no application code") — gate 1 treats these artifacts as blockers.

**Overall:** the document is unusually candid about its own weaknesses, and the phase sequencing with hard gates is clear. Residual divergence risk concentrates in three places: what WEC legally and economically is for consumers, who the actors (Holco/VNeRM/Ap Dramas) actually are, and the diagram-vs-table contradiction on the transaction submission path.

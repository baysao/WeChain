# Critic Report — wechain.md (Stage 7)

* **Stage:** 7 (Critic Review)
* **Date:** 2026-11-11
* **Target:** `docs/projects/wechain/wechain.md` FeatureRange (lines 1–178)
* **Reviewers:** egm-design, egm-structural, egm-style (fresh-context Goldfish, feature-spec-standard)
* **Standards applied:** feature-spec-standard for design + structural; style lens on document craft

## egm-design findings

**[Blocker] The validator-distribution gate, as specified, is gameable and therefore does not deliver the trust pivot the spec advertises.** The gate counts node operators only; trust in SCP also derives from independent quorum-set configuration and independent key generation/custody. A partner running a Holco-provisioned node, with keys minted through Holco's KMS, inside a quorum set Holco defines and can rewrite, formally satisfies the gate while contributing zero independent trust. No consequence of gate failure is defined. Recommendation: extend the gate to three verifiable conditions — (i) outside entities operate the nodes, (ii) signing keys generated and held in infrastructure those entities control, (iii) quorum-set changes require multi-party sign-off including outside validators; define gate-failure consequences before phase 1.

**[Major] Issuance authority remains fully centralized even after both gates pass.** Multi-sig over keys in one operator's KMS "is process, not independent trust" (the source planning doc's own words — the spec drops the caveat). Post-gate, Holco can still mint, freeze, claw back every asset. Recommendation: external co-signers on the issuer account, or state explicitly in Non-Goals that issuance authority is a residual centralized power with named compensating controls.

**[Major] One-way-door issuance flags are pinned before the two decisions that determine their correct values.** AUTH flags pin at genesis; the WEC monetary policy and legal frame (reward points vs Law 71/2025) are decided later. If the legal outcome changes holder rights, the irreversible flags may be wrong. Recommendation: sequence flag pinning after the legal decision, or prove flag-set invariance across both outcomes in writing.

**[Major] Rejection of the Postgres baseline as primary is circular** — "the ecosystem is committed" is not a documented technical ground. Either name the concrete technical deltas the chain delivers now, or invert the default (DB-first, chain must clear an explicit value threshold).

**[Major] The BSC-anchoring goal is overstated.** Anchoring buys tamper-evidence and timeline commitment — an operator can anchor the hash of a fabricated ledger. It does not let outsiders "verify record integrity" (payloads are off-chain, ledger contents not publicly readable). Restate the goal and define the partner verification procedure.

**[Major] The design converts five isolated failure domains into one shared failure mode; the mitigation is an open question.** Put a quantified availability statement in the spec (quorum shape under review, halt boundary, placeholder degraded-mode contract per app class).

**[Major] Phase 5a re-concentrates the network into a single physical facility**, contradicting the failure-domain gate with no post-migration constraint. Add a standing gate: ≥2 failure domains persist after 5a.

**[Major] No Risks & Mitigations section and no scalability limits anywhere in the feature range** (standard requirement). Cover quorum loss, Plane B compromise cascade, issuer-key loss, base-reserve cost at consumer scale, gateway throughput ceiling — each with mitigation and owner.

**[Major] The deferred custodial account model decides whether "settlement layer" is real.** Under the pooled model, day-to-day settlement happens in the gateway's Postgres and the chain records periodic netting — the headline goal degrades. State both models' implications and mark the goal conditional, or pre-commit.

**[Nit] Traceability "independent verification" is half-true** while the payload store is Deti-operated with retention undefined. Name the payload-store trust assumption or commit to replication/external mirroring.

**[Nit] Goals carry no success metrics; memo-grammar namespace governance has no owner.**

## egm-structural findings

**[Blocker] The Problem promises a "neutral record" the architecture does not deliver.** The Problem claims IP/energy certificates need "a neutral record"; Non-Goals states the ledger defends against everyone but Holco; the issuer, all 5 initial validators, gateway, and KMS sit inside Holco's boundary. Rewrite The Problem to claim exactly what the design delivers (shared settlement API, append-only audit trail binding app teams and outsiders, partial external verifiability via BSC); make "neutrality" an explicitly conditional, post-gate property.

**[Major] KMS/Vault couples issuer keys, admin keys, and consumer custody keys into one compromise domain**, defeating the two-plane blast-radius split. Split key custody into isolated domains with distinct compromise cascades; state in the Components table.

**[Major] Gateway Plane B is a total-halt single point for every consumer flow**, and the spec omits its availability bounds (HA/RTO/RPO and hot-float cap live only in PLANNING.md). Give Plane B parity: failover with defined RTO/RPO, float cap as the explicit blast-radius ceiling.

**[Major] Availability and halt claims are asserted while their inputs are declared open questions.** Mark topology rows provisional pending /paul:discover, or resolve quorum shape before finalization; promote chain-halt degraded mode from open question to a named design requirement with per-app behavior.

**[Major] Phase 5a silently collapses the failure-domain gate.** State that external validators retain independent operation through 5a (or the gate is re-evaluated), and register single-DC end state as an accepted risk with compensating DR.

**[Major] The designated fallback contradicts the primary choice; the rejection is non-technical.** Same as design lens — name a concrete property the chain delivers that the Postgres baseline does not under the one-operator model, or invert.

**[Major] The validator-distribution gate is load-bearing but has no fail state.** Define it (consumer value holds at points-safe internal-only profile; distribution gate re-tested on a cadence) with a decision date.

**[Major] The traceability Goal rests on an off-chain payload store that is a TBD footnote.** Add it as a named component with durability, retention, ownership requirements.

**[Major] No Risks & Mitigations section** — issuer-key loss, KMS compromise, custody breach cascade, archive loss, chain halt absent from the range; no scalability target stated.

**[Nit] Webhook dispatcher appears in the Data Flow diagram but not the Components table.** Add a row with HA and delivery-guarantee posture.

**[Nit] Missing blank line before `## Alternatives Considered`; "without network access" ambiguity; VND-backing vs no-fiat-ramp tension; BSC anchoring re-introduces public-chain gas dependency the Problem cites as avoided.**

## egm-style findings

**[Blocker] No "Risks & Mitigations" section; the standard's mandatory risk disclosure is scattered or absent.** Add a dedicated section covering single-operator trust window (with phase-2 gate as mitigation), chain halt and degraded mode, key compromise, KYC/data-protection exposure, scalability limits with numbers. Move the operator non-goal there — it is a stated limitation, not a scope exclusion.

**[Major] Internal contradiction on the fee rationale**: The Problem rejects public chains partly for "near-zero transaction fees"; the Alternatives table concedes public fees are already negligible. Strike the fee argument or state the real distinguishing reason.

**[Major] Postgres fallback rejected circularly**, violating the Alternatives Rule (no complexity/cost/performance/scalability ground offered). Document a technical requirement Postgres cannot meet, or honestly demote the chain path to "strategic choice, documented as such."

**[Major] Undefined load-bearing terms break self-containment**: Holco (trust-critical, admitted unknown), ROVELA/Keiretsu Capital/Sapien Fund/VNeRM (appear once, undefined), /paul:discover (internal process), Soroban (never identified as Stellar's smart-contract platform), BSC (never expanded). Add a glossary or expand at first use.

**[Major] Goals contain unmeasurable quantifiers**: "near-zero transaction cost" (no number), "periodic hash anchoring" (cadence is a slash-separated option), "without network access" (literally false — verification requires BSC access). State a numeric fee ceiling, fix one cadence or mark conditional, reword.

**[Nit] Process narration and self-congratulation left in the spec body** ("stress-tested through a six-lens review" with no citation; "Honest assessment:"; "(stated, not hidden)"; the finalization note narrating drafting history). Cut meta-commentary; cite concepts_brief.md once if provenance must be recorded.

**[Nit] The Problem section argues the solution**, duplicating Overview and Alternatives — keep it purely descriptive.

**[Nit] Minor terminology inconsistencies**: "AN PHÚ holding" vs "An Phú Holding"; "periodic" vs "hourly/daily"; "SAP-adapted design system" with no pointer; no References section so "the brief" and "six-lens review" dangle.

## Cross-reviewer convergence (Stage 7 synthesis)

Three lenses independently converged on four structural weaknesses:

1. **The Postgres-baseline rejection is circular and repeated in all three reports** — the doc's central justification rests on commitment, not engineering grounds; every lens demands either concrete technical deltas or an honest "strategic choice" label with an enforceable fallback.
2. **The validator gate is incomplete**: gameable (design), no fail state (structural), and its trust pivot (Holco) is undefined (comprehension, Stage 6). Gate must become three verifiable conditions + defined failure branch + inline Holco definition.
3. **Trust statements contradict the motivating claim**: "neutral record" (Problem) vs operator exemption (Non-Goals); fee rationale (Problem) vs fee concession (Alternatives); phase 5a re-concentration vs failure-domain gate. The document argues against itself in three places.
4. **Missing standard sections**: Risks & Mitigations (all three lenses — Blocker in style), success metrics on Goals, glossary for load-bearing terms.

## Strongest counter-arguments (per lens)

- **design:** "The strongest case against this spec is that its five blocks could have the shared gateway, the audit trail, the anchoring, and the same trust guarantees today — at a fraction of the cost — and the chain is justified only by a future multi-party state that no gate in the document actually guarantees will arrive or confer real power when it does."
- **structural:** "A fresh reader can reasonably conclude the structurally honest architecture is inverted: run the Postgres baseline now — same trust, same gateway, no quorum ops, no genesis one-way doors — and introduce the chain only when the external-validator condition that justifies it is a fact rather than a gate."
- **style:** "A spec that must rely on 'we are committed' to justify its most expensive choice has, by this standard's Alternatives Rule, not yet earned approval."

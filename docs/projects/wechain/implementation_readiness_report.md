# Implementation Readiness Report — wechain.md (Stage 9)

* **Stage:** 9 (Implementation Readiness Test)
* **Date:** 2026-11-11
* **Target:** `docs/projects/wechain/wechain.md` DetailedRange (lines 179–264)
* **Reviewers:** egm-implementation-readiness, egm-codebase-details, egm-style (fresh-context Goldfish, implementation-readiness-standard)

## egm-implementation-readiness findings

**[Blocker] Gateway DB migrations are named but never specified, and are not gated by the custody-design doc.** Migrations 001–005 have zero schema definitions; gate 2 blocks only `gateway-plane-b/` while migrations 002–003 implement the custody model and can legally be written before the custody design exists. Recommendation: embed table definitions or extend gate 2 to cover migrations 002–003, add a gate for 001.

**[Blocker] [OWNER] marking is incomplete; four phase-1 files depend on unresolved decisions without the marker**: Plane B/webhooks/memo-grammar depend on the gateway language; migrations 001–002 and key-derivation depend on cross-app identity; `users/kyc-flow` depends on the KYC verify flow (OTP vs manual); `kms/signing-client` depends on the KMS product choice. Mark all four or record the decisions as resolved.

**[Major] Runbook placement contradicts phase-1 obligations.** Chain-halt degraded mode and key-compromise cascade are required before phase-1 production per PLANNING.md, but all runbooks sit in 5a/5b. Split by need-date: chain-halt, key-compromise, genesis, rejoin, archive recovery, upgrade voting → phase 1; DC-migration runbook stays 5a.

**[Major] The sequencing-gate list is incomplete against the design's own decisions.** Missing: permitted-flows statement blocks `/payments` contract (Decision #14); cross-app identity blocks migrations 001–002; chain-halt policy blocks phase-1 production cutover; permitted-flows statement has no home in any phase table.

**[Major] Phase 0 spec package incomplete versus Decision #16** — missing member-lifecycle spec, cross-app identity model, WEC permitted-flows statement.

**[Major] File enumerations have concrete gaps**: no WeRWA phase-1 stub; no `members`/`assets` migrations (Member is the root entity); no CI file for phases 1–4 (GitHub Actions per PLANNING.md); no Soroban RPC in any environment; admin endpoints assigned to no plane.

**[Major] Testable criteria are not verifiable as written** — no RTO/RPO numbers, no throughput values, "N days" unspecified, "~5s" conditional never resolved, block-lag threshold deferred with no deadline. Every drill needs an explicit pass threshold; every deferred number needs an owner and deadline.

**[Major] Zero-decision leftovers inside phase-1 code files**: `errors/taxonomy` (Stellar outcome → gateway code mapping unspecified), `middleware/idempotency` (key format, replay window, replay response semantics), `trace/canonicalization` (encoding rules — the external-verifiability claim rests on it). Each needs a spec subsection before the file is written.

**[Nit] Phase 0 path inconsistency** (`docs/projects/wechain/wechain.md` vs actual `docs/projects/wechain/wechain.md`); gates produce no named artifact (no `legal-signoff.md`, no validator-operator register); memo namespace registry, anchoring gas-funding policy, eKYC provider dependency missing.

## egm-codebase-details findings

**[Blocker] "No code in this document; schemas and interfaces only" is a promise the section does not keep** — no schema and no interface appears in the range; the Zero-Decision Rule explicitly lists "choosing a database schema" as a decision the implementer must not make. Either embed the five migration schemas or name the Phase 0 artifact that contains each, file by file; same for the payment contract.

**[Major] Phase 0 points at `docs/projects/wechain/wechain.md`** — contradicts the document's actual location; readers will create a divergent copy.

**[Major] WeRWA phase-1 stub referenced by Phase 2 but absent from the Phase 1 table.**

**[Major] No build/CI artifacts until phase 5b** — GitHub Actions workflows, Dockerfiles, build manifests missing; the staging-check gate for Soroban must exist by phase 4.

**[Major] Half of PLANNING.md's route groups have no file in the inventory**: `/users` routing (and its plane boundary), `/webhooks` subscription CRUD, admin routes `/assets`/`/members`/`/validators`, partner pre-signed-envelope submission path.

**[Major] Migrations stop at idempotency; Member and Asset entities have no persistence** — add `006_members.sql` and asset/issuance migrations, or show how the CLI models on-ledger-only state.

**[Major] Pending decisions that gate phase-1 files carry no [OWNER] marker** — cross-app identity, chain-halt policy, KYC verify flow (converges with impl-readiness finding 2).

**[Major] Files not marked Create/Modify/Delete uniformly** (only two rows carry markers).

**[Major] Chain-halt runbook filed in the wrong phase** (5a/5b vs required-before-phase-1-production).

**[Major] The sequencing-gate list omits its own declared [OWNER] gates** — gateway-language and custody-model decisions absent from the numbered list.

**[Major] Plane B isolation specified below the architecture's stated boundary** — a Kubernetes namespace is not a "network zone"; enumerate NetworkPolicy/egress files or downgrade the claim.

**[Major] Phase 0 spec package incomplete versus Decision #16** — member lifecycle, idempotency contract, identity/JWKS federation spec, issuer key ceremony + key-escrow procedure all missing.

**[Nit]** staging node-4/5 config ambiguity; `infra/archive/` spec-vs-script ambiguity; BSC anchor-key custody has no file; Soroban RPC missing from environment inventories; design-system artifacts never copied into the repo; monitoring omits alerting config and log backend; phases 3 and 5a/5b have no test files.

## egm-style findings

**[Blocker] Phase 0 design-doc row points at a path that conflicts with the document's actual location and misstates the operation** — an engineer executing Phase 0 as written creates a duplicate design doc. State the canonical path and operation.

**[Major] Stated path convention violated** — "paths relative to app root" but Phase 0 rows are repo-root-relative; two path bases mixed in one table.

**[Major] Phase 1 never creates the WeRWA sandbox stub** that Phase 2 promotes.

**[Major] Source CI pipeline missing** — `.gitlab-ci.yml` described as a "port" of a GitHub Actions gate the plan never builds.

**[Major] Runbook placement contradicts sequencing commitments** (converges with impl-readiness).

**[Major] Phase 1 load-test gate has no artifact** (quality gate schedules load test for phases 1 and 2; `tests/load/` exists only in phase 2).

**[Major] Sequencing-gate list incomplete relative to declared hard stops** — Actor Map, WEC monetary policy, cross-app identity, chain-halt policy, genesis correctness never appear in the numbered list.

**[Major] [OWNER] gating covers two decisions but other open questions silently gate files** — cross-app identity, backup-node quorum role, block-lag threshold.

**[Major] Production node-config count omits the standby node** (5 validators + 1 standby = 6).

**[Nit]** 5a/5b rows lack per-row sub-phase tags; Vietnamese phrase embedded in an English rationale; extension-less path notation inconsistent; idempotency contract has no owning file; rhetorical flourishes in rationales.

## Cross-reviewer convergence (Stage 9 synthesis)

1. **The section promises schemas and interfaces and delivers none** (impl-readiness + codebase-details Blockers) — the Zero-Decision Rule fails wholesale: wallet schema, payment contract, error taxonomy, idempotency semantics, canonicalization encoding are all implementer inventions.
2. **[OWNER]/gate mechanism under-applied**: the document's own convention (decisions gate dependent files) is violated by four-plus unmarked dependencies, and the numbered gate list omits both [OWNER] gates and several design-declared hard stops.
3. **Phase-0 artifacts incomplete against Decision #16**: member lifecycle, permitted-flows statement, identity/JWKS spec, key ceremony, idempotency contract have no home.
4. **Phase-1 file table has concrete holes**: WeRWA stub, members/assets migrations, CI files, Soroban RPC, admin-endpoint plane assignment, standby node config, runbook split by need-date.
5. **Path self-contradiction**: `docs/projects/wechain/wechain.md` vs actual `docs/projects/wechain/wechain.md` (all three lenses hit it).

## Strongest counter-arguments (per lens)

- **impl-readiness:** "The plan's most concrete artifact (the file list) is the least likely to survive contact with its own first gate — if /paul:discover triggers the Postgres fallback, roughly half the enumerated phase-1 files are discarded."
- **codebase-details:** "Gates decide *when* files may be written, not *what* they must contain, so the highest-risk code is the least-specified code in the entire boundary — a defensible plan would enumerate Plane B and the escrow/trace store at real file granularity before phase 1."
- **style:** "Implementation readiness here is conditional on documents that are themselves unbuilt, so the detailed-implementation section cannot pass the readiness test on its own content — only on promises."

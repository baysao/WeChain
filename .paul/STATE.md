# PAUL State — WeChain

**Status:** pre-PAUL — SEED/EGM pipeline complete, graduation done, PAUL init pending
**Design doc (single source / PAUL input):** `docs/projects/wechain/wechain.md`
**Root README:** `$PROJECT_ROOT/README.md` (graduation brief / root contract)
**App dir:** `apps/wechain/` — empty scaffold git repo (build location only; design doc is NOT copied here)

## Phase Overview

- Gate 0 (pending): 2-week ops spike
- PAUL init: pending — input = `docs/projects/wechain/wechain.md`, defaults = `paul-flows pstack` preset + `paul-config` Security Audit (profile: standard)
- `/paul:plan` Phase 1: after init

## Open Owner Inputs (non-blocking)

- Fallback deadline date; candidate external validator operators; KYC flow; gateway language; cross-app identity model; legal engagement date; WEC monetary policy values; Holco legal identity

## Session Continuity

Last session: 2026-11-11
Stopped at: post-graduation housekeeping finished (doc-link fixes, single-source design doc, seed flow fix, ZCode model config)
Next action: either run gate-0 ops spike, or `/paul-init` with input `docs/projects/wechain/wechain.md` + pstack/paul-security defaults
Resume file: .paul/HANDOFF-2026-11-11.md
Resume context:
- Design doc is single-sourced at docs/projects/wechain/wechain.md — apps/ holds no copy; /paul:init input is that path
- ZCode model configured: glm-5.5-flash, contextWindow 128000; no configurable auto-compact threshold exists (harness-internal)
- Compact-threshold heuristic instruction for ~/.zcode/AGENTS.md still awaiting user decision (recommended: leave default)
- ~/.agents workflow files (seed/paul/egm) not yet under version control — offered to user, no response

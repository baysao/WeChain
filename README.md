# WeChain

> Private blockchain Layer 1 for the AN PHÚ holding ecosystem — shared settlement and asset-tokenization layer built on a private Stellar network.

**Status:** Graduated (2026-11-11) — brief re-synthesized from PLANNING.md v2.1 + design doc v4 (post /paul:discover); supersedes the planning-stage contract previously at this path.
**Type:** Application
**Build location:** `apps/wechain/` (own git repo) · **PAUL input file:** `docs/projects/wechain/wechain.md` (design doc v4)
**Skill Loadout:** PAUL (managed build), AEGIS (security audit after each large phase), external Soroban contract audit (phase-4 escrow), ui-ux-pro-max (console UI), /paul:discover (done — DISCOVERY.md)
**Quality Gates:** test coverage 80%, AEGIS security scan, external contract audit (phase 4), quorum health (numeric thresholds), DR/restore drills quarterly, legal sign-off + three-condition validator-distribution gate (phase-2 entry), load tests (phases 1–2), WCAG AA (frontend)
**Sources:** plan `docs/projects/wechain/PLANNING.md` (v2.1) · design doc `docs/projects/wechain/wechain.md` (v4, single source of truth for architecture) · discovery `docs/projects/wechain/DISCOVERY.md`
**Last reviewed:** 2026-11-11

## Status: Pre-Code

This repo holds design artifacts only — no source code exists yet. The quickest path to "it works" is Phase 0 (spec package + the 2-week ops spike, `ops-spike-results.md`) followed by Phase 1 (staging network + gateway — see Implementation Phases). Until then, "running the project" means running the design process, not the software.

---

## Overview

WeChain gives five business blocks of the AN PHÚ ecosystem (An Phú VIFC/WeRWA, An Phú Holding, An Phú Media, AICap, Deti) one shared transaction infrastructure: a private Stellar network (closed quorum, threshold 4/5), a central token WEC issued as a credit asset, a two-plane API gateway apps call instead of touching the ledger, on-chain asset tokenization (IP, energy certificates, RWA), and hash-anchored traceability for agri-food supply chains with BSC tamper-evidence from phase 2.

![AN PHÚ ecosystem diagram](docs/projects/wechain/ecosystem.jpg)
*Hệ sinh thái AN PHÚ — WeChain là lớp hạ tầng chung nằm dưới 5 khối (sơ đồ đầy đủ: [docs/projects/wechain/ecosystem.jpg](docs/projects/wechain/ecosystem.jpg))*

The chain-first choice is recorded as a **strategic commitment** (owner decision 2026-11-11) at known trust/cost parity with a Postgres hash-chain fallback through phase 2 — with an automatic DB-first fallback if the validator-distribution gate fails at its deadline. Gate 0 is a measured verdict: a 2-week ops spike (`ops-spike-results.md`). Pre-gate, the ledger defends against app teams and outsiders, not against the operator; post-gate residual centralized powers (issuance, KMS administration) are named with compensating controls.

![WeChain — đường đi gate & fallback](docs/projects/wechain/diagram-gates.png)

*Đường đi gate & fallback: gate nào fail (ops spike hoặc legal + validator-distribution) thì DB-first fallback kích hoạt tự động — sơ đồ tương tác: [docs/projects/wechain/diagram-gates.html](docs/projects/wechain/diagram-gates.html)*

## Why Stellar — Platform Comparison

Yêu cầu bất di bất dịch của WeChain: **mạng kín** (validator chỉ gồm đối tác trusted), **kiểm soát toàn bộ phát hành tài sản**, **phí giao dịch gần bằng 0**, **custodial gateway cho consumer**, và **ops gánh được bởi dev nội bộ**. So sánh theo đúng các tiêu chí đó:

![Vì sao chọn Stellar](docs/projects/wechain/diagram-platforms.png)

*Tóm tắt kết luận — chi tiết pros/cons trong bảng bên dưới (sơ đồ tương tác: [docs/projects/wechain/diagram-platforms.html](docs/projects/wechain/diagram-platforms.html))*

| Platform | Điểm lợi (Pros) | Điểm hại (Cons) | Fit cho WeChain |
|---|---|---|---|
| **Stellar (private network)** ✅ | Thanh toán + phát hành tài sản ở tầng giao thức: trustline, AUTH flags (REQUIRED/REVOCABLE/CLAWBACK), built-in DEX — **không cần viết/audit token contract**; Horizon REST API + SDK đầy đủ (JS/Go/Java/Rust); pooled/muxed custody là chuẩn SDF; monitoring lift-and-drop (official exporter, alerting rules, Grafana dashboards); Anchor Platform + wallet-backend + SDP reuse được 50–90% gateway; private net được hỗ trợ first-class (genesis 100B XLM, fee/reserve đổi qua config upgrade) | WEC không thể là native asset (XLM hardcoded) → mỗi holder cần trustline + reserve; **không có OSS MPC production-grade** (key custody tự build hoặc thương mại); private-Soroban chưa có precedent production; Anchor Platform trên private Horizon untested; ops 10–15 h/tuần on-call-shaped | **Chọn** — đúng bài toán thanh toán + issuance, reuse cao nhất, ops nhẹ nhất trong các options blockchain |
| **Hyperledger Besu (EVM, QBFT)** | Permissioned validator set trưởng thành; hệ sinh thái EVM lớn (Solidity dev nhiều); tooling Ethereum chuẩn | **Mọi quy tắc token/asset = Solidity contract phải tự viết + audit** — đúng gánh nặng DD#3 tránh; vẫn cần gas token config dù private; custody EVM dồi dào nhưng issuance/freeze semantics phải tự dựng; không có DEX/issuance native | Loại — audit burden tự tạo, không lợi bù |
| **Cosmos SDK (appchain)** | Modular, có PoA; tokenomics module tích hợp | Sinh cho public staking network — permissioned đi ngược framework; custom module bằng Go; ít enterprise grab-and-go; bỏ Soroban/ecosystem Stellar | Loại — custom code nhiều nhất, không khớp use case |
| **Hyperledger Fabric** | Permissioned thuần, channels, enterprise mature | Chaincode model không có asset/issuance semantics; day-two ops bị document là underbudgeted mãn tính; ordering service phức tạp; không có payment tooling công cộng nào tương đương Horizon | Loại — ops nặng hơn Stellar, payment fit kém hơn |
| **Public chain (BSC/Ethereum/Solana)** | Validator/infra không phải tự vận hành; ecosystem lớn nhất | **Vi phạm 2 yêu cầu hard**: không closed validator set (ai cũng tham gia consensus), tx graph công khai hoàn toàn; gas cost + phụ thuộc; issuance control chia sẻ với mạng; legal exposure cho consumer flows VN | Loại — phá vỡ yêu cầu nền (Design Decision #1) |
| **Postgres + hash-chained audit table** (baseline) | **Same trust model, ~1/5 chi phí ops** (2–5h/tuần vs 10–15h); không key ceremony, không quorum ops, không genesis one-way doors | Không có multi-party validator story cho tương lai consortium; không native issuance/authorization mechanics; không crypto-native asset path | **Designated fallback** — strategic commitment giữ chain làm primary, fallback tự động kích hoạt khi gate-0 spike hoặc distribution gate fail |

**Vì sao Stellar thắng:** (1) phát hành/điều phối tài sản là cơ chế giao thức sẵn — AUTH flags + trustline + clawback phủ đúng yêu cầu freeze/revoke của holding mà không cần contract audit; (2) reuse ecosystem cao nhất trong các options — 50–90% gateway lift được từ OSS SDF duy trì tích cực (Anchor Platform v5.x, wallet-backend, SDP); (3) monitoring và private-net support là first-class documentation, không phải cộng đồng tự lo; (4) custody pattern pooled/muxed là chuẩn ngành đã được SDF document — WeChain không đi đường chưa ai đi. Đổi lại, WeChain chấp nhận: WEC là credit asset (trustline-based), ops on-call-shaped 10–15h/tuần, và hai điểm untested (private-Soroban, AP-on-private-Horizon) — tất cả đã ghi vào Risks & Mitigations và gate-0 spike.

### Điểm mạnh của Stellar (highlights)

1. **Payments-first protocol** — finality ~5 giây (one-ledger, không cần chờ confirmations), phí ~100 stroops/operation (≈ $0.00001); protocol sinh ra để di chuyển tiền, không phải để chạy computation.
2. **Kiểm soát tài sản ở tầng giao thức** — trustline + AUTH_REQUIRED / AUTH_REVOCABLE / AUTH_CLAWBACK cho phép issuer approve/freeze/burn-back mà **không cần contract**: đúng mô hình quản trị tài sản của holding; AUTH_IMMUTABLE khóa policy vĩnh viễn khi đã chốt.
3. **Built-in DEX** — đổi tài sản on-chain sẵn trong giao thức (orderbook-based), không cần deploy AMM contract cho WEC ↔ tài sản hệ sinh thái.
4. **Custody là chuẩn ngành có tài liệu** — pooled accounts + muxed accounts (CAP-27), Sponsored Reserves (CAP-33, onboarding user không cần XLM), channel accounts (sequence pools) — tất cả được SDF document như pattern chính thức, không phải cộng đồng tự mò.
5. **Ecosystem tooling duy trì tích cực bởi SDF (Apache-2.0)** — Anchor Platform (SEP-10/12/24/31, release đều đặn), stellar/wallet-backend (reconciliation indexer), Stellar Disbursement Platform (bulk payout 10k/batch), SDK cho JS/Go/Java/Python/Rust — reuse 50–90% gateway của WeChain.
6. **Observability first-class** — official Prometheus exporter + pre-built alerting rules + curated Grafana dashboards (10603, 10334) từ chính Stellar org; metrics endpoint đầy đủ tài liệu (`/info`, `/quorum`, `/metrics`).
7. **Soroban — smart contract Rust hiện đại** — resource-metered theo design (CPU/memory/IO budget rõ ràng), Stellar Asset Contract bọc token chuẩn SEP-41; dùng đúng chỗ cần logic (escrow, vesting, trace validation), không lạm dụng.
8. **Private network first-class** — standalone network được hỗ trợ chính thức: genesis root 100B XLM, fee/reserve điều chỉnh qua network config upgrade, loadgen + phương pháp benchmark công khai (supercluster), quickstart để dev.
9. **Proven 10+ năm ở quy mô thật** — mainnet từ 2014; failure mode đã được postmortem công khai (halt 15/05/2019 — 67 phút, có runbook khôi phục chính thức); quy trình CAP minh bạch, protocol upgrade có guide từng phiên bản.
10. **Hiệu năng vận hành nhẹ** — SCP không PoW: validator chi phí compute thấp, không mining, không stake lock-up; phù hợp dev nội bộ chạy node.

### Chỉ số benchmark của Stellar (grounded)

Các con số WeChain dùng làm ngưỡng thiết kế — grounded trong DISCOVERY.md, không phải con số marketing:

| Chỉ số | Giá trị | Ghi chú / nguồn |
|---|---|---|
| **Ledger close (finality)** | ~5 giây | One-ledger — không chờ confirmations; là acceptance criterion phase 1 (synthetic harness: tx end-to-end ~5s, có điều kiện theo quorum design) |
| **Throughput ceiling mặc định** | ~1.000 ops/ledger ≈ **200 ops/s** | Ceiling của network config, **không phải hard limit** — nâng qua network config upgrade (vote validators) |
| **Validated throughput** | = loadgen pass | Phương pháp đo: stellar/supercluster missions (`MaxTPSClassic` / `Mixed`) — "validated" nghĩa là loadgen pass, không guess |
| **Phí giao dịch** | ~100 stroops/op ≈ **$0.00001** | Fee floor + base reserve là **consensus parameters** — private net vote hạ xuống được qua `/upgrades` |
| **Base reserve** | 0.5 XLM/account (điều chỉnh được) | `basereserve=0` safety UNCERTAIN → staging-validate small nonzero (DISCOVERY §4) |
| **Horizon ingest đầu tiên** | ~5–6 phút sau genesis | Chờ checkpoint đầu — không phải bug (xem Gotchas) |
| **Archive checkpoint chu kỳ** | ~11 phút | Ngưỡng alert archive staleness; node không với được archive là không sync |
| **Block-lag alert** | 10s warn / 60s page | Ngưỡng số cụ thể cho Prometheus alerting (phase 1 production) |
| **RTO rejoin từ archive** | phút → 1 giờ | Node wipe-and-rejoin drill trong acceptance harness phase 1 |
| **Failure mode đã đo** | Halt 15/05/2019 — **67 phút**, khôi phục đủ | Postmortem công khai + runbook chính thức; quy trình CAP minh bạch từ 2014 |
| **Genesis root (standalone)** | 100B XLM | Sweep vào multi-sig distribution account ngay genesis — trước bất kỳ tx nào khác |

> Quy tắc dùng số: **"validated throughput" chỉ nhận khi supercluster loadgen pass trên staging 6-node** (gate 0). Mọi con số trên là ceiling/reference — phase 1 đo lại trên staging trước khi lock SLA. Chi tiết: [docs/projects/wechain/DISCOVERY.md](docs/projects/wechain/DISCOVERY.md) §4.

## Stack

| Layer | Choice |
|---|---|
| Ledger | Stellar private network (stellar-core), closed quorum threshold 4/5 (standby = full member, 6-node set 5/6), validators across ≥2 cloud accounts/regions, quorum config byte-identical |
| Token | WEC — issued credit asset (XLM stays protocol-native; trustlines per holder), holding issuer account separated from distribution account; AUTH flags pinned per class at go-live |
| Smart contracts | Soroban (Rust) — phase 4+ only (escrow behind external audit, vesting, trace validation) |
| API | WeChain Gateway two planes: Plane A stateless ledger-proxy (Horizon is the only submission/read path), Plane B isolated custody/identity (KYC + custodial keys + signing) |
| Key custody | Split KMS domains (issuer/admin structural vs custody hot keys); multi-sig thresholds; HSM at phase 5b |
| Archives | S3-compatible history archives in every environment (one per node, 6 independent) |
| Infra | Docker Compose (dev) / K3s (staging + production); CI GitHub Actions → GitLab at phase 5b |
| Monitoring | Prometheus + Grafana + alerting + log backend with correlation-ID; numeric block-lag alerts (10s warn / 60s page) |
| UI | Admin console (SAP-adapted design system: navy #0B3D91, light-only, Be Vietnam Pro) with record-visibility view; standalone explorer deferred post-gate |

## Architecture

- **Two-plane gateway**: Plane A (stateless proxy: payments/trace/users-proxy/admin routes, idempotency middleware, JWKS verification, error taxonomy) and Plane B (KYC flow, wallet key derivation, sequence management, reserve funding, escrow holds, KMS signing client) — isolated network zone with NetworkPolicy/egress enforcement.
- **Governance**: quorum-set and issuer-account structural changes require 2-of-N sign-off including ≥1 outside validator operator post-gate; fallback-trigger owner outside Holco's ops boundary.
- **Gate 0 (measured)**: a 2-week ops spike — 6-node staging net, supercluster loadgen pass, halt-recovery/archive-restore/upgrade-window rehearsals, measured hours vs the 10–15 h/week expectation — is the data-driven verdict before phase-1 build (`ops-spike-results.md`); fail activates the DB-first fallback.
- **Reuse**: Anchor Platform (SEP-10/12) + stellar/wallet-backend + SDP patterns lift ~50–65% of Plane B and ~80–90% of Plane A (DISCOVERY.md §6); custom = key custody, escrow state machine, pooled ledger, anchoring.
- **Trust gates (phase-2 entry, hard)**: written legal sign-off of the WEC model (`legal-signoff.md`) + three-condition distribution gate (`validator-operator-register.md`: outside operators, keys on partner infrastructure, multi-party quorum-change sign-off). Gate failure at deadline → DB-first fallback activates automatically.
- **Ledger mechanics**: memo grammar v1 (28-byte, versioned, namespaced via registry); trace = hash-on-chain + off-chain Trace Payload Store; corrections append-only; escrow off-chain (custody-plane holds) until the audited Soroban escrow in phase 4.
- **Auth classes**: consumer apps → per-app JWT (JWKS); member backends (Deti) → mTLS + API key; admin → mTLS + on-chain multi-sig; non-custodial partners → pre-signed envelopes via gateway.

## Gotchas (from /paul:discover — read before touching the network)

* **Genesis root seed is public knowledge** if the default standalone passphrase is adopted — sweep the 100B-XLM root into the multi-sig distribution account at genesis, before anything else.
* **Quorum config must be byte-identical on all 6 nodes** — config drift is a split brain, not degraded liveness. Never `UNSAFE_QUORUM=true`; never `ARTIFICIALLY_*` close-time knobs in production (corrupts archive compatibility).
* **Upgrade votes expire silently after 12 hours** past `upgradetime`; mixed stellar-core versions during a vote strand nodes (history re-join required). Arm all nodes together, from the runbook.
* **Archives are load-bearing, not backup** — a node without reachable archives never syncs. One archive per node, published from genesis, verified daily (`stellar-archivist scan --verify`).
* **Horizon won't ingest until the first checkpoint** (~5–6 min after genesis — not a bug).
* **Soroban limits on a private net default to "extremely low"** — configure resource limits via ConfigUpgradeSet before any phase-4 contract runs, or failures look like contract bugs.
* **`basereserve=0` safety is UNCERTAIN** — staging-validate small nonzero fee/reserve values first.

## Getting Started (planned — no code yet)

```bash
# Once Phase 1 lands (see Implementation Phases):
cd apps/wechain
docker compose -f infra/docker-compose.dev.yml up   # 3-node local network + Horizon + gateway planes
# Admin CLI:
admin-cli member list ... ; admin-cli issuance new ...
# API examples will live here as each route group ships (payment-contract.md governs shapes)
```

Until then, the working surfaces are the design doc (`docs/projects/wechain/wechain.md`) and the PAUL workflow (`/paul:plan` inside `apps/wechain/`).

## Data Model

Stellar accounts/assets/trustlines/transactions with five domain entities: **Member** (root, lifecycle join/suspend/exit, validator slot separate from operator), **Account** (admin/issuer/custodial/non-custodial classes), **Asset** (code, issuer, supply + per-class issuance flags, monetary policy), **Settlement** (memo grammar v1, escrow state), **TraceRecord** (hash + off-chain payload, correction events). Seven gateway-DB migrations, each gated by its phase-0 spec artifact. KYC/personal data never on ledger; memos carry hashes and codes only.

## API Surface

`/users` (KYC + custodial provisioning), `/payments` (POST + `GET /payments/{id}` + `GET /payments?ref=`, idempotency keys required, status model, error taxonomy), `/webhooks` (CRUD, HMAC-signed, bounded retry, DLQ, delivery log), `/assets` + `/members` + `/validators` (admin, mTLS + multi-sig), `/trace` (hash batch writes, lookups, corrections), partner pre-signed-envelope submission path. Contracts gated by `payment-contract.md`, `wec-permitted-flows.md`, `identity-federation.md`.

## Deploy

- **Local**: Docker Compose — 3-node network, Horizon, Soroban RPC, archives, both planes, gateway DB, dev KMS, monitoring.
- **Staging**: 5-node network with production quorum shape; production-like permanently.
- **Production**: 5 validators + standby, ≥2 cloud accounts/regions; phase 5a rolling migration to the Holding Data Center with **standing constraint ≥2 failure domains persist** (external validators keep independent operation or gate re-evaluated); phase 5b HSM + GitLab CI.

## Design Decisions

1. **Private consortium chain** — closed validator set, trusted partners only; data readable in-network.
2. **Stellar private network over Besu/Cosmos/Geth** — payment + issuance at protocol level, no token-contract audit burden (see Why Stellar).
3. **WEC as issued credit asset** — XLM stays protocol-native (DISCOVERY.md §1); trustlines per holder; flags are a one-way door — points-safe profile pins at genesis, transferable set pins at legal-gate decision.
4. **Soroban only when logic demands** — phase 1–2 escrow is custody-plane holds; Soroban escrow phase 4 behind external audit.
5. **Custodial (pooled + muxed) for consumers, non-custodial for consortium** — partner submission via pre-signed envelopes; no flow = gateway-custodial.
6. **Gateway holds KYC; ledger carries no personal data** — memos are hashes/codes only (NĐ 13/2023).
7. **Multi-sig + named-role signer sets** — distinct humans, independent paths; guarantee backed by KMS/IAM policy.
8. **Cloud-first, rolling DC migration at 5a** — warm rollback window; HSM separately at 5b.
9. **Consumers never see WeChain** — console + record-visibility view carry the UI.
10. **Token symbol WEC** — renamed from WEI (Ethereum gas-unit collision).
11. **Holco operates all 5 initial validators** — with the three-condition gate before consumer value.
12. **Strategic commitment + automatic fallback** (owner decision) — chain path is a labeled board-level choice; DB-first activates on gate failure.
13. **Gateway two planes** — split by blast radius; payment contract with idempotency/status/error taxonomy.
14. **Legal gate + WEC permitted-flows statement** — points-safe profile defined before the /payments contract; Law 71/2025/QH15 evaluated alongside reward points.
15. **Full five-block coverage** — Robot Shop phase 2; Donate/Media phase 4 after external audit; phase-1 acceptance decoupled from WeRWA (synthetic harness + sandbox stub).
16. **Spec package before build** — 13 phase-0 artifacts gate their dependent files.
17. **Operations layer** — staffing, runbooks by need-date (chain-halt, key-compromise, genesis, rejoin, archive recovery, upgrade voting in phase 1), DR drills, gate-0 ops spike.

## Implementation Phases

| Phase | Build highlights | Testable / Outcome |
|---|---|---|
| **0 — Spec package + spike** | 13 artifacts (trust-architecture, member-lifecycle, wec-permitted-flows, payment-contract, identity-federation, custody-design [pooled+muxed resolved], key-ceremony, kyc-flow-spec, quorum-spec [grounded], genesis-config [root sweep], passphrase-policy) + **ops-spike-results.md (gate 0)** | Blocking inputs; every later file gated per-row; spike fail → DB-first fallback |
| **1 — Network + WEC + Gateway (internal-only)** | Network + archives + both planes + 7 migrations + webhooks + memo grammar + admin CLI + monitoring + CI + phase-1 runbooks + WeRWA sandbox stub | Synthetic harness: tx ~5s, quorum-loss + wipe-and-rejoin + Plane B failover drills with pass thresholds; internal-only mode until gates |
| **2 — WeRWA live + Robot Shop + Anchoring + Console** | Real integrations, console + record-visibility view, BSC anchoring, gate artifacts | Daily WEC transfers, anchor verification on BSC, load gate (burst profile) — entry: legal sign-off + distribution gate |
| **3 — Traceability (stage 1)** | Payload store, canonicalization + spec test, corrections, Deti mTLS SDK | Lot journey queryable by code; correction events work |
| **4 — Tokenization + Donate/Media + eKYC** | IP/energy/RWA issuance, Soroban escrow (external audit), Donate integration, eKYC adapter | IP asset issued/transferred on console; audited escrow; 5/5 blocks onboarded |
| **5a — DC migration (rolling)** | DC validators as synced replicas → quorum shift → retire, warm rollback window | ≥2 failure domains persist; rollback rehearsed |
| **5b — HSM + GitLab** | HSM key migration (staging-rehearsed), GitLab CI | Keys on HSM without threshold lockout |

## Open Questions

* Holco legal identity (Actor Map) — phase-1 entry condition
* WEC monetary policy values (cap, mint flow, distribution, redemption accounting)
* Legal frame: points-safe vs licensed digital asset (Law 71/2025/QH15) — before phase 2
* Gateway language (Node/Go) — before phase-1 sprint 1
* Cross-app identity (one wallet per human vs per-app) — before phase 1
* Fallback-trigger deadline date + candidate external validator operators — owner/legal input
* Explorer OSS candidate — verified against private Horizon (post-gate)
* ~~Custodial account model~~ — RESOLVED (owner): pooled + muxed for consumers, per-user for consortium partners; gateway DB is consumer-balance source of truth
* ~~Backup-node quorum role~~ — ANSWERED (DISCOVERY.md §2): standby = full validating member (6-node quorum 5/6; 5-node subset 4/5)
* ~~Numeric thresholds~~ — grounded (DISCOVERY.md): block-lag 10s/60s, archive ~11 min, RTO rejoin minutes-to-hour, throughput = loadgen pass; basereserve=0 safety UNCERTAIN → staging-validate small nonzero
* ~~Gateway reuse survey~~ — ANSWERED (DISCOVERY.md §6): Plane B 50–65% / Plane A 80–90% liftable

## References

* Design document v4 (PAUL input): `docs/projects/wechain/wechain.md`
* Discovery: `docs/projects/wechain/DISCOVERY.md` (deep, 2026-11-11)
* Plan v2.1: `docs/projects/wechain/PLANNING.md`
* EGM brief + review: `docs/projects/wechain/concepts_brief.md`, `consolidated_review_report.md`
* Ecosystem diagram: [docs/projects/wechain/ecosystem.jpg](docs/projects/wechain/ecosystem.jpg)
* Stellar docs: https://developers.stellar.org · Law 71/2025/QH15: https://english.luatvietnam.vn

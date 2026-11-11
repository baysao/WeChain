---
description: "Blockchain Layer 1 (Stellar private network) làm lớp settlement và token hóa tài sản cho toàn hệ sinh thái AN PHÚ"
type: Planning
about: "wechain"
project_type: "application"
seed_version: "1.0.0"
seed_source: "https://chrisai.cv/skool"
revision: "v2.1 — 2026-11-11, /paul:discover (DISCOVERY.md): WEC = issued credit asset, quorum 4/5, custody pooled+muxed (owner), gate-0 = 2-week ops spike"
---

# WeChain

> Blockchain Layer 1 riêng của hệ sinh thái AN PHÚ: token trung tâm (WEC), thanh toán nội bộ, token hóa tài sản và truy xuất nguồn gốc, chạy trên mạng Stellar kín — 5 validator với hard gate phân tán (≥2 ngoài Holco trước consumer launch), hash anchoring công khai từ phase 2.

**Created:** 2026-11-11
**Type:** Application
**Stack:** Stellar (stellar-core private network) + Soroban (Rust) + WeChain Gateway (2-plane: ledger-proxy / custody-identity) + Horizon API + history archives (S3-compatible) + Docker/K3s trên cloud (chuyển về Data Center của Holding ở phase 5, rolling migration)
**Skill Loadout:** PAUL (bắt buộc), AEGIS (audit sau mỗi phase lớn), external contract audit (bắt buộc cho Soroban escrow chạm tiền consumer), ui-ux-pro-max (admin console + explorer), /paul:discover trước phase 1 (scope mở rộng: quorum, genesis, Horizon private, archives, fee/reserve economics, custodial account model)
**Quality Gates:** test coverage, security scan (AEGIS), quorum health, DR/restore drills, compliance dữ liệu cá nhân (NĐ 13/2023/NĐ-CP), legal gate trước phase 2, validator-distribution gate trước phase 2

---

## Problem Statement

Hệ sinh thái AN PHÚ gồm 5 khối (An Phú VIFC, An Phú Holding, An Phú Media, AICap, Deti) hiện không có lớp hạ tầng giao dịch chung: WeRWA Platform, donate/livestream, Robot Shop, tài chính xanh, truy xuất nguồn gốc Nông Lâm Thủy sản, IP Platform, VNeRM, chứng chỉ năng lượng mỗi mảng tự vận hành riêng lẻ, không có tài sản trung tâm và không có nguồn sự thật chung.

WeChain giải quyết bài toán: **lớp settlement và token hóa tài sản nội bộ của hệ sinh thái** (lý do số 1), kết hợp truy xuất nguồn gốc (B) và quản trị holding on-chain (D) là module ghép sau.

Đối tượng: nội bộ consortium (các công ty con và đối tác trusted) và người dùng cuối qua các app hệ sinh thái (WeRWA, donate, shop). Người dùng cuối không bao giờ tương tác trực tiếp với WeChain.

**Phạm vi bảo vệ trung thực (sau review):** ledger chống việc sửa lại lịch sử bởi **app teams và bên ngoài network**. Ledger KHÔNG bảo vệ chống operator (Holco) — khi Holco vận hành mọi validator, kiến trúc này tương đương một replicated database có audit log, và giá trị thật của nó là quy trình, audit trail, và API chung, không phải "trust không cần operator đáng tin". Việc neo hash công khai (phase 2) tạo verifiability ngoài thật cho dấu vết dữ liệu. Gate phân tán validator (Design Decision #12) là điều kiện để tăng dần thuộc tính này.

Lý do build thay vì dùng chain có sẵn: cần mạng kín chỉ gồm validator đối tác trusted (dữ liệu đọc được nhưng không ai bên ngoài tham gia consensus), kiểm soát toàn bộ phát hành tài sản, và chi phí giao dịch gần bằng 0 mà không phụ thuộc gas của BSC/ETH.

---

## Non-Goals

- Không có giao dịch công khai / listing WEC trên exchange nào.
- Không có cầu nối fiat (on/off-ramp VND) trong phạm vi plan này.
- Không cross-chain ngoài việc neo hash định kỳ lên BSC (và sau này có thể chain công khai khác).
- Không ai bên ngoài consortium tham gia consensus cho đến khi validator-distribution gate cho phép và có pháp nhân ký kết.
- WEC giữa người dùng cuối không transferable cho đến khi legal gate phê duyệt đúng mô hình đó (xem Design Decision #14).

---

## Tech Stack

**Lý do chọn Stellar private network thay vì Besu/Cosmos/Geth fork:** Stellar đưa thanh toán và phát hành tài sản vào tầng giao thức sẵn (native issuance, trustline, built-in DEX), dev nội bộ không phải viết, audit và bảo trì contract ERC-20. Yêu cầu ràng buộc của hệ sinh thái là "network kín, validator chỉ gồm đối tác trusted, dữ liệu được phép đọc trong network" — Stellar chạy được đúng mô hình này dạng private network với quorum set đóng. Mô hình issuer kiểm soát trustline (freeze/revoke) giữ quyền quản trị tài sản trong tay holding. Bị loại: Hyperledger Besu + QBFT (đã cân nhắc kỹ, phù hợp nhưng phải tự viết và audit contract token), Cosmos SDK (sinh cho chain công khai có staking), Geth fork (không ai bảo trì giúp).

### Điểm mạnh của Stellar (highlights)

1. **Payments-first protocol** — finality ~5 giây (one-ledger, không cần chờ confirmations), phí ~100 stroops/operation (≈ $0.00001); protocol sinh ra để di chuyển tiền, không phải để chạy computation.
2. **Kiểm soát tài sản ở tầng giao thức** — trustline + AUTH_REQUIRED / AUTH_REVOCABLE / AUTH_CLAWBACK cho phép issuer approve/freeze/burn-back mà **không cần contract**: đúng mô hình quản trị tài sản của holding; AUTH_IMMUTABLE khóa policy vĩnh viễn khi đã chốt.
3. **Built-in DEX** — đổi tài sản on-chain sẵn trong giao thức (orderbook-based), không cần deploy AMM contract cho WEC ↔ tài sản hệ sinh thái.
4. **Custody là chuẩn ngành có tài liệu** — pooled accounts + muxed accounts (CAP-27), Sponsored Reserves (CAP-33, onboarding user không cần XLM), channel accounts (sequence pools) — tất cả được SDF document như pattern chính thức, không phải cộng đồng tự mò.
5. **Ecosystem tooling duy trì tích cực bởi SDF (Apache-2.0)** — Anchor Platform (SEP-10/12/24/31), stellar/wallet-backend (reconciliation indexer), Stellar Disbursement Platform (bulk payout 10k/batch), SDK cho JS/Go/Java/Python/Rust — reuse 50–90% gateway của WeChain.
6. **Observability first-class** — official Prometheus exporter + pre-built alerting rules + curated Grafana dashboards từ chính Stellar org; metrics endpoint đầy đủ tài liệu (`/info`, `/quorum`, `/metrics`).
7. **Soroban — smart contract Rust hiện đại** — resource-metered theo design (CPU/memory/IO budget rõ ràng), Stellar Asset Contract bọc token chuẩn SEP-41; dùng đúng chỗ cần logic (escrow, vesting, trace validation), không lạm dụng.
8. **Private network first-class** — standalone network được hỗ trợ chính thức: genesis root 100B XLM, fee/reserve điều chỉnh qua network config upgrade, loadgen + phương pháp benchmark công khai, quickstart để dev.
9. **Proven 10+ năm ở quy mô thật** — mainnet từ 2014; failure mode đã được postmortem công khai (halt 15/05/2019 — 67 phút, có runbook khôi phục chính thức); quy trình CAP minh bạch, protocol upgrade có guide từng phiên bản.
10. **Hiệu năng vận hành nhẹ** — SCP không PoW: validator chi phí compute thấp, không mining, không stake lock-up; phù hợp dev nội bộ chạy node.

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Ledger | Stellar private network (stellar-core) | Thanh toán + issuance native, quorum đóng, validator phân tán theo gate |
| Token trung tâm | WEC — issued credit asset (XLM stays protocol-native; DISCOVERY.md §1): issuer account + trustlines per holder | Mint/transfer/freeze qua issuer controls, không cần contract; issuer/distribution account tách riêng |
| Smart contract | Soroban (Rust) | Chỉ phase 4+: quy tắc phân phối, vesting, validation truy xuất; escrow Soroban có external audit gate |
| API cho app hệ sinh thái | Horizon API + WeChain Gateway 2-plane (tự viết) | App không nói trực tiếp với ledger; plane tách theo blast radius |
| History archives | S3-compatible storage, mọi môi trường | Bắt buộc: Horizon ingest, node rejoin, DR — thiếu là network unbootable |
| Validator hạ tầng | Cloud (phase 1–4, ≥2 cloud accounts/regions) → DC Holding (phase 5, rolling) | Gate phân tán từ phase 1, tự chủ hạ tầng phase 5 |
| Orchestration | Docker + K3s | Đủ nhẹ cho 5-6 node, không cần Kubernetes đầy đủ |
| CI/CD | GitHub Actions trước, GitLab khi chuyển về DC | Theo hạ tầng hiện tại của team |
| Monitoring | Prometheus + Grafana + cảnh báo Telegram/Slack + log aggregation | Block lag, quorum health, correlation-ID, webhook delivery telemetry |

### Research Needed

Trước phase 1, chạy `/paul:discover` (timebox + go/no-go rule — nếu private-network ops vượt ngưỡng person-weeks đến staging tx đầu tiên, kích hoạt fallback path DB-first trong concepts_brief) để nghiên cứu: cấu hình quorum set cho private Stellar network (5-node shape, including backup-node role: trong hay ngoài quorum), khởi tạo genesis, deploy Horizon private, **history archive strategy**, **fee/reserve economics** (base reserve cho custodial account, funding policy), **custodial account model** (account-per-user vs pooled ledger + off-chain balances), phiên bản stellar-core ổn định + data-entries deprecation status, mô hình vận hành multi-sig ngưỡng (weights, không phải ratio), quy trình protocol upgrade voting. Đây là phần ít tài liệu nhất của stack — outputs là blocking input cho Phase 1 (gate, không phải task song song): quorum spec, genesis config, archive layout, Horizon-private config, multi-sig procedure, upgrade procedure.

---

## Data Model

Mô hình Stellar nền là Accounts, Assets, Trustlines, Transactions. Thiết kế WeChain ánh xạ 5 thực thể hệ sinh thái lên nền đó:

```
Member ──1:N──> Account ──1:N──> Transaction
                    │                  │
                    │ phát hành        │ thanh toán bằng
                    ▼                  ▼
                 Asset <───── Settlement (record ghi trong tx, memo grammar v1)
                    │
                    └──1:N──> TraceRecord (hash-on-chain + payload off-chain)
```

### Actor Map (bổ sung sau review — bắt buộc trước phase 1)

| Pháp nhân / đơn vị | Vai trò | Sản phẩm sử dụng |
|---|---|---|
| Holco (định nghĩa pháp lý cần bổ sung: entity, quan hệ với Holding, đội ngũ) | Đơn vị vận hành 5 validator ban đầu, gateway ops | Toàn bộ |
| An Phú Holding | Issuer của WEC và tài sản hệ sinh thái, điều phối | — |
| An Phú Holding (WeRWA) | App owner tích hợp đầu tiên | WeRWA Platform |
| An Phú Media | App owner | Donate/Livestream, Ap Dramas (định nghĩa cần bổ sung) |
| AICap | App owner | Robot Shop |
| Deti | Member backend + app owner traceability | Truy xuất nguồn gốc NLTTS |
| Đối tác trusted (consortium) | Member: validator slot theo gate, non-custodial | Theo thỏa thuận join |

Điền tên pháp nhân cụ thể vào bảng trên là **điều kiện vào phase 1**. VNeRM, VIFC, Ap Dramas phải được định nghĩa khi lần đầu dùng.

### Entities

| Entity | Key Fields | Relationships |
|--------|-----------|---------------|
| Member | tên khối/tổ chức, validator slot (validator identity ≠ operator — tách riêng 2 trường), account quản trị on-chain, lifecycle (active/suspended/exited) | gốc của mọi thứ: có nhiều Account; validator slot theo gate #12 |
| Account | Stellar account ID, lớp (admin member / issuer holding / custodial user / non-custodial partner), signer set, reserve funding source | thuộc 1 Member (hoặc user cuối); phát hành và nắm giữ Asset |
| Asset | asset code (WEC, IP, chứng chỉ năng lượng, RWA), issuer, supply + **issuance flags pin per asset class** (AUTH_REQUIRED/REVOCABLE/CLAWBACK/IMMUTABLE — one-way door, chốt trước genesis), policy (ai nắm giữ, freeze/revoke + holder-rights notice), **monetary policy** (supply cap, mint approval flow) | do Account issuer phát hành; là đơn vị của Settlement và gắn với TraceRecord |
| Settlement | payment/dex operation, **memo grammar v1** (type tag + version byte + reference, namespace per app), app nguồn, escrow state | dùng 1+ Asset; ghi nhận giữa các Account |
| TraceRecord | mã lô hàng, **hash-of-canonical-payload on-chain**, **payload off-chain store (named deployment unit: owner, schema, retention)**, correction/void events (append-only) | gắn với Asset đại diện lô hàng; trace stage 1 = hash-only integrity; trace stage 2 = Soroban validation (phase 4) — Soroban phải đọc được record hash-era, chốt trong contract design ngay từ phase 3 |

### Notes

- Ba lớp account: quản trị member, issuer/điều phối holding, người dùng cuối (custodial do app giữ hộ cho app đại chúng; non-custodial cho đối tác consortium — partner submission flow: gateway build XDR → partner ký → gateway submit, ghi nhận là ngoại lệ có kiểm soát của invariant "apps never touch ledger"; partner không ký trực tiếp thì gọi là gateway-custodial, không được claim non-custodial).
- TraceRecord stage 1 = hash trên ledger + payload off-chain (memo 28 bytes KHÔNG đủ chứa chứng nhận; data entries mutable và bị deprecate — chỉ hash là bất biến). Amendment = correction events append-only, không sửa record cũ.
- Memo grammar v1 là cross-app contract versioned: một field 28 bytes, nhiều consumer (Settlement, TraceRecord) — namespace allocation trước khi app nào tích hợp.
- KYC và dữ liệu cá nhân KHÔNG bao giờ lên ledger — **mở rộng: memos/data entries chỉ chứa hash và mã, cấm định danh cá nhân trên ledger** (truy xuất thường nhét tên/SĐT farmer, tài xế — cấm bằng gateway validation).
- Member lifecycle: join (thỏa thuận + validator slot theo gate), suspend (freeze tài sản hay giữ settlement? — chốt trong spec), exit (accounts, assets, validator slot, escrow pending — procedure bắt buộc vì Member là root entity).
- Cross-app identity: một người dùng WeRWA + donate = 1 custodial wallet hay 2? Chốt model trước phase 1 ( JWKS federation vs per-app wallets) — ảnh hưởng product, KYC dedup, balances.

---

## API Surface

WeChain Gateway **2-plane** (sau review — tách theo blast radius).

![Sơ đồ kiến trúc WeChain](../diagrams/diagram-architecture.png)

*Sơ đồ: [docs/projects/diagrams/diagram-architecture.png](../diagrams/diagram-architecture.png)*

```
App đại chúng (WeRWA, donate, shop, Ap Dramas...)
        │ HTTPS + JWT
        ▼
┌─────────────────────────────┐     ┌──────────────────────────────┐
│ Plane A: Ledger Proxy       │     │ Plane B: Custody/Identity    │
│ stateless, HA, scale out    │     │ KYC DB + custodial keys      │
│ payments/trace passthrough  │────▶│ isolated zone, cadence riêng │
│ KHÔNG PII, KHÔNG key        │     │ signing ops, escrow holds    │
└─────────────────────────────┘     └──────────────────────────────┘
        │                                    │
        ▼                                    ▼
   Horizon API                          KMS/Vault
        └──────────► Stellar network (5 validators, phân tán theo gate)
```

Plane A có thể down mà không lộ PII/key; Plane B isolated network zone, deploy cadence riêng, credentials riêng. HA: Plane A multi-instance stateless; Plane B có failover + RTO/RPO định nghĩa.

### Auth Strategy (một ma trận duy nhất — các section khác tham chiếu vào đây)

| Caller | Auth | Ghi chú |
|---|---|---|
| App đại chúng | JWT per-app, gateway xác minh qua JWKS (key rotation + revocation SLA + claim schema contract per issuer — chốt trong spec) | App compromise = revocation path định nghĩa |
| Member backends | mTLS + API key (cả hai, không phải hoặc) | Deti, logistics |
| Admin endpoints (/assets, /members, /validators) | mTLS + multi-sig on-chain | Signer policy: named roles (ops/finance/director ngoài ops team), weight matrix per account class, documented + tested trong staging trước khi production keys tồn tại |

### Route Groups

| Group | Methods | Auth | Purpose |
|-------|---------|------|---------|
| /users | POST, GET | JWT app | KYC + cấp ví custodial, đọc balances |
| /payments | POST + **GET /payments/{id} + GET /payments?ref=** | JWT app | Chuyển WEC; **idempotency key bắt buộc**; status model (pending/submitted/failed/timeout); error taxonomy map Stellar outcomes; escrow (phase 1-2: custody-plane holds với multi-sig release — không phải Soroban) |
| /webhooks | POST CRUD + delivery log | JWT app | **Subscription CRUD, HMAC-signed payloads, bounded retry, dead-letter store, queryable delivery log** — gateway→app reliability là contract thật với apps |
| /assets | POST, GET | Admin | Phát hành IP/RWA/chứng chỉ năng lượng, tra holders |
| /trace | POST, GET | mTLS member | Ghi hash batch/lô, tra hành trình, correction events |
| /members, /validators | POST | Admin | Quản trị member, validator, policy asset |

### Internal vs External

- **Public endpoints:** /users, /payments, /webhooks (qua các app hệ sinh thái).
- **Internal/admin endpoints:** /assets, /members, /validators, /trace (member).
- **Partner path (ngoại lệ có kiểm soát):** pre-signed envelope submission cho non-custodial partner.

---

## Deployment Strategy

### Local Development

Docker Compose: private Stellar network thu nhỏ + Horizon + **history archive backend** + gateway 2-plane + gateway DB + KMS (dev) + webhook dispatcher + monitoring + seed data. Network passphrase khác nhau theo môi trường (dev/staging/prod) — safety-critical config, là named artifact.

| Service | Image/Runtime | Purpose |
|---------|--------------|---------|
| stellar-core x3 | stellar-core | Private network dev (per-node ports mapped) |
| horizon | stellar/horizon | API ledger |
| history archive | S3-compatible | Cần cho Horizon + rejoin |
| gateway-plane-a | Node/Go (chốt trước phase 1 sprint 1) | Ledger proxy |
| gateway-plane-b | Node/Go | Custody/identity |
| gateway-db + KMS | Postgres + Vault/KMS | KYC store, key management |

### Staging / Production

- **Staging:** **5-node network (same quorum shape as production)** trên cloud — staging phải production-like vĩnh viễn, không disposable sau launch; staging validation statement ghi rõ cái gì được verify/cái gì không.
- **Production:** 5 validator (mỗi khối lớn 1 node) **trên ≥2 cloud accounts/regions từ phase 1** + 1 node dự phòng (role trong/ngoài quorum chốt tại /paul:discover). Validator-distribution gate (#12): trước phase 2 consumer launch, ≥2 validator vận hành bởi pháp nhân ngoài Holco. Quorum sống khi 3/5 node hoạt động (claim có điều kiện theo quorum design của /paul:discover).
- **History archives:** S3-compatible backend, mọi môi trường, archive-integrity check + wipe-and-rejoin drill là phase 1 testable.
- **CI/CD:** GitHub Actions; Soroban contract qua **staging network check** (không phải public Testnet — tránh leak contract); chuyển GitLab khi về DC.
- **Monitoring:** Prometheus + Grafana mỗi node (block lag với **ngưỡng số cụ thể**, quorum health), webhook delivery telemetry, log aggregation với correlation-ID (app intent → gateway request → Stellar tx hash → webhook delivery), cảnh báo Telegram/Slack, **on-call rotation từ phase 1 production**.

---

## Security Considerations

- **Trust model trung thực:** ledger bảo vệ chống app teams và bên ngoài; KHÔNG chống Holco operator (xem Problem Statement + Decision #12 gate). Multi-sig trên keys nằm trong một KMS của một đơn vị là process, không phải independent trust — guarantee thật là KMS/IAM access policy; ghi nhận và thiết kế compensating controls.
- **Quản lý khóa:** khóa issuer/admin trong cloud KMS (hoặc opensource onpremise), HSM phase 5b. **Key ceremony documented + encrypted key escrow cho issuer key (shard ≥2 người) + quarterly restore drills** — mất issuer key = mất toàn bộ tài sản, không có recovery thì là extinction event. Hot/cold phân tách: khóa hoạt động hàng ngày khác khóa cấu trúc.
- **Ví custodial — bắt buộc có design doc riêng trước phase 1 gateway code** (named owner + external review): key derivation scheme, sequence-number management under concurrent signing (classic Stellar custodial failure), base-reserve funding policy (sponsorship vs funded accounts), float flows, **hot-wallet float cap + cold rebalance procedure**, key-compromise cascade (revoke → burn → reissue), breach playbook cho kịch bản "tồn vong". Per-app key isolation.
- **Custody/identity plane (Plane B):** isolated network zone, KYC store spec (fields, encryption at rest, access roles, retention) — dữ liệu SĐT/CCCD là personal data dưới NĐ 13/2023: consent capture, retention/deletion, access logging, breach notification workflow.
- **Admin console:** MFA bắt buộc, IP allowlist, audit log xuất ra ngoài box — console nắm issuance power = attack surface đặc quyền.
- **Signer identity:** signer roles gán cho distinct humans với independent access paths; một KMS admin compromise không được thỏa mãn threshold nào.
- **Pháp lý:** pháp lý VN — crypto không phải legal tender, nhưng **Luật Công nghệ số 71/2025/QH15 (hiệu lực 01/01/2026) công nhận digital assets là tài sản** — brief cho advisor phải bao gồm cả hai frame: reward points VÀ licensed digital-asset model; chọn frame là Design Decision #14, không phải mặc định. Legal gate cứng trước phase 2.
- **Gateway hardening:** rate limit per app, input validation, OWASP chuẩn; idempotency + dedup cho payment retries (đặc biệt livestream bursts); member API qua mTLS.

---

## UI/UX Needs

Người dùng cuối không bao giờ thấy WeChain — UI của họ nằm ở WeRWA, app donate, Robot Shop. WeChain có hai giao diện:

### Design System

Brand/design system sẵn của An Phú: SAP DESIGN.md base (SAP DESIGN.md base (lưu ngoài repo trong bộ design-md của agent)) adapted theo directive 2026-11-08 cho nền tảng tài chính chuẩn chính phủ VN: primary navy `#0B3D91`, light-only UI, Be Vietnam Pro / IBM Plex Mono / Noto Serif (chỉ cho văn bản pháp lý), radii 4-8px, border 1px, shadow tối thiểu, bảng audit dày đặc. (Ecosystem diagram đã copy vào repo: docs/projects/wechain/ecosystem.jpg — 2026-11-11; design system tokens còn cần copy sang console/design-system/ ở phase 2.)

### Key Views / Pages

| View | Purpose | Complexity |
|------|---------|------------|
| Admin console | Quản lý member, cấp tài sản, policy, validator health; **minimal ops core (account/member/issuance ops) vào phase 1 production readiness dạng CLI; console đầy đủ phase 2** | Trung bình |
| Block explorer (tự host) | **Ledger record visibility** (không phải "minh bạch độc lập" — trên single-operator chain explorer chỉ đọc Horizon của chính operator; external verifiability đến từ BSC anchoring). Access control + data-visibility policy bắt buộc (tx history + KYC gateway có thể de-anonymize cá nhân). Candidate OSS explorer phải verify private-Horizon compatibility (StellarExpert là sản phẩm thương mại, không phải OSS) — phase 2 entry criterion | Trung bình |

### Real-Time Requirements

Admin console: validator health gần thời gian thực (Prometheus feed). Explorer: đọc Horizon.

### Responsive Needs

Desktop-first; mobile responsive cơ bản cho explorer tra cứu.

---

## Integration Points

| Integration | Type | Purpose | Auth | Phase |
|------------|------|---------|------|-------|
| WeRWA Platform | API + webhook | Tích hợp đầu tiên (sandbox stub ở phase 1, thật ở phase 2) | JWT | 1-2 |
| Robot Shop (AICap) | API | Thanh toán WEC | JWT | **2** |
| Donate/Livestream (An Phú Media) | API | Escrow giữ tiền + phát thưởng — **phase 4, sau external contract audit** | JWT | **4** |
| Deti traceability | API (mTLS) | Ghi hash batch, tra lô hàng | mTLS + API key | 3 |
| **BSC hash anchoring** | Anchor (đổi tên để tránh collision với "Stellar anchor") | **Yêu cầu phase 2** (không còn optional): neo hash định kỳ (hourly/daily) tạo external verifiability | N/A | 2 |
| KYC | API bên thứ ba | Giai đoạn 1: tự làm tối thiểu (SĐT + CCCD — flow verify: OTP? manual? ghi rõ); sau: eKYC VN (Viettel/VNPT/FPT) | API key | 1, 4 |
| Data Center Holding / cloud ≥2 regions | Hạ tầng | Chạy validator | N/A | 1, 5a |

Fallback khi down: Plane A HA multi-instance; mất 1 validator quorum vẫn sống; **mất 2 validator (correlated, kịch bản thực tế) = chain halt toàn hệ sinh thái → chain-halt runbook: per-app degraded mode (WeRWA off-chain settlement + reconcile sau, Deti offline mode mở rộng sang payments?), reconciliation procedure sau recovery** — viết trước phase 1 production. KYC down chỉ chặn cấp ví mới.

---

## Phase Breakdown

![Lộ trình phase WeChain](../diagrams/diagram-phases.png)

*Lộ trình: [docs/projects/diagrams/diagram-phases.png](../diagrams/diagram-phases.png)*

### Phase 1: Network + WEC + Gateway (internal-only mode)
- **Build:** Private Stellar network staging (5-node, production quorum shape) → production (5 validator, ≥2 cloud accounts/regions); history archive backend; cấp phát WEC (issuance flags + monetary policy chốt trước genesis); Gateway 2-plane (Plane A + B) + gateway DB + KMS + webhook dispatcher; KYC tối thiểu (SĐT + CCCD, flow ghi rõ); custodial wallet system theo design doc; **admin ops CLI** (member/account/issuance ops — minimal ops core); **monitoring + log aggregation deployment**; **WeRWA sandbox stub**; spec package: memo grammar v1, idempotency contract, actor map.
- **Testable:** Synthetic acceptance harness (không phụ thuộc WeRWA): tx end-to-end ~5s (có điều kiện theo quorum design của /paul:discover); quorum chịu 1 node chết **+ wipe-and-rejoin từ archive**; archive integrity check; signer weight matrix tested trong staging; Plane B failover drill.
- **Outcome:** Hạ tầng settlement vận hành được, internal-only (staff wallets, không consumer custody công khai) nếu legal gate chưa qua.
- **Exit gate:** /paul:discover outputs đã validate; legal engagement đã đặt lịch với ngày cụ thể.

### Phase 2: WeRWA live + Robot Shop + Explorer + Anchoring
- **Entry gates (hard):** legal sign-off mô hình WEC (reward points hoặc 71/2025 frame — viết); **validator-distribution gate: ≥2 validator ngoài Holco, ≥2 failure domains**.
- **Build:** Tích hợp WeRWA thật + Robot Shop; webhook production contract; explorer tự host (candidate verified + access policy); admin console v1; **BSC hash anchoring hourly/daily**.
- **Testable:** Người dùng WeRWA chuyển WEC daily, tra được trên explorer; anchor tx xuất hiện trên BSC và verify được; load test với throughput target định nghĩa (livestream burst profile).
- **Outcome:** Settlement đại chúng chạy thật với external verifiability.

### Phase 3: Truy xuất nguồn gốc (trace stage 1)
- **Build:** Deti ghi TraceRecord = hash-of-canonical-payload on-chain + **payload off-chain store (named unit)**; memo grammar v1 cho trace; amendment/void semantics (append-only); quy tắc sơ bộ lô hàng.
- **Testable:** Một lô hàng thủy sản từ cảng đến kho tra được hành trình bằng mã lô (hash + payload); correction event hoạt động; memo volume sized.
- **Outcome:** Deti có nguồn sự thật hash-bất biến + payload queryable.

### Phase 4: Token hóa tài sản + Donate/Media + eKYC
- **Build:** Phát hành IP, chứng chỉ năng lượng, RWA qua WeRWA (issuance flags per asset class, holder-rights notice cho partner); **Donate/Livestream integration với Soroban escrow — external contract audit là quality gate bắt buộc trước donation flow thật**; Soroban trace validation (stage 2, đọc được record hash-era); eKYC VN tích hợp; vesting.
- **Testable:** Một tài sản IP được cấp, chuyển nhượng, ghi nhận trên console; escrow pass external audit + test suite; donate flow end-to-end.
- **Outcome:** Token hóa tài sản live; 5/5 khối hệ sinh thái onboarded.

### Phase 5a: DC Migration (rolling)
- **Build:** DC Holding validators join as non-voting synced replicas → catch up từ archives → quorum shifts gradually → cloud nodes retire one-by-one; **cloud validators giữ warm trong N ngày làm rollback window**.
- **Testable:** Quorum chuyển thành công không partition; rollback path rehearsed.
- **Outcome:** Network chạy trên hạ tầng tự chủ một phần.

### Phase 5b: HSM + GitLab
- **Build:** HSM/KMS onpremise — key migration rehearsed trên staging accounts trước production; GitLab CI.
- **Testable:** Khóa quản trị trên HSM, threshold không lockout; CI chuyển thành công.
- **Outcome:** Hạ tầng tự chủ toàn bộ, pháp lý rõ ràng (legal advice hoàn tất — nhưng gate đã qua từ phase 2).

---

## Skill Loadout & Quality Gates

### Skills Used During Build

| Skill | When It Fires | Purpose |
|-------|--------------|---------|
| /paul:discover | Trước phase 1, **blocking input** | Research: quorum, genesis, Horizon private, **archives, fee/reserve economics, custodial account model**, upgrade voting; go/no-go rule attached |
| PAUL | Toàn bộ build | Quản lý milestone/phase cho 6 phase (1, 2, 3, 4, 5a, 5b) |
| AEGIS | Sau mỗi phase lớn | Audit bảo mật: gateway, quản lý ví, khóa |
| **External contract audit** | Trước phase 4 donation flow | Soroban escrow chạm tiền consumer — AEGIS không thay thế được |
| ui-ux-pro-max | Phase 2 (console + explorer) | Khớp design system SAP adapted |

### Quality Gates

| Gate | Threshold | When |
|------|-----------|------|
| Test coverage | 80% gateway + contract | Mỗi phase |
| Security scan (AEGIS) | Pass | Sau mỗi phase lớn |
| **External contract audit** | Pass | Phase 4 escrow |
| Quorum health | 3/5 validator, block lag ngưỡng số cụ thể (chốt từ /paul:discover) | Liên tục từ phase 1 |
| **DR/restore drills** | Quarterly; wipe-and-rejoin, key-recovery, Plane B failover | Từ phase 1 |
| Compliance dữ liệu cá nhân | KYC không trên ledger + memos chỉ hash/mã, NĐ 13/2023 | Mỗi phase |
| **Legal gate** | Sign-off mô hình WEC bằng văn bản | Entry vào phase 2 |
| **Validator-distribution gate** | ≥2 ngoài Holco, ≥2 failure domains | Entry vào phase 2 |
| Load test | Throughput target định nghĩa (burst profile) | Phase 1, 2 |
| Accessibility (console + explorer) | WCAG AA | Frontend phases |

---

## Design Decisions

1. **Chuỗi riêng consortium:** network kín, validator chỉ gồm đối tác trusted; dữ liệu được phép đọc trong network — quyết định nền của mọi lựa chọn khác.
2. **Stellar private network thay vì Besu:** thanh toán + issuance là tầng giao thức sẵn, dev nội bộ không tự viết contract token; quorum set đóng đáp ứng yêu cầu mạng kín.
3. **WEC là issued credit asset (amended v2.1 — DISCOVERY.md §1: XLM hardcoded native, không thay thế được):** holder cần trustline + reserve; issuer/distribution account tách riêng; root account genesis (seed công khai) sweep vào multi-sig distribution. **Issuance flags (AUTH_*) là one-way door — points-safe profile pin ở genesis, transferable set pin ở legal-gate decision.**
4. **Soroban chỉ khi cần logic (amended):** trace stage 1 dùng hash-on-chain; **escrow phase 1-2 = custody-plane holds (multi-sig release, off-chain)**; **Soroban escrow/vesting ở phase 4 với external contract audit gate**; Soroban trace validation ở phase 4 phải đọc được record hash-era.
5. **Custodial cho đại chúng, non-custodial cho consortium:** cân bằng rào cản người dùng và phân tán rủi ro. Partner submission flow (XDR build→sign→submit) định nghĩa rõ; không có flow = gọi là gateway-custodial.
6. **Gateway giữ KYC, ledger không có dữ liệu cá nhân (mở rộng):** memos chỉ hash/mã — cấm định danh cá nhân trên ledger, enforced bằng gateway validation. Tuân thủ NĐ 13/2023/NĐ-CP.
7. **Multi-sig ngưỡng cho mọi tài khoản quản trị:** signer sets = named roles, distinct humans, independent access paths; weight matrix documented + tested trước production keys. Guarantee thật của multi-sig-over-one-KMS là IAM policy — ghi nhận compensating controls.
8. **Cloud trước, DC sau (rolling):** ≥2 cloud accounts/regions từ phase 1; DC migration = rolling (synced replicas → quorum shift → retire one-by-one) với rollback window; HSM tách riêng phase 5b.
9. **Người dùng cuối không thấy WeChain:** UI tập trung vào admin console + explorer theo design system có sẵn. Explorer = record visibility; external verifiability = BSC anchoring (phase 2, bắt buộc).
10. **Ký hiệu token WEC (chốt 2026-11-11):** đổi từ WEI sang WEC để tránh trùng đơn vị gas của Ethereum.
11. **Validator do Holco vận hành ban đầu (amended):** 5 node + standby là full member (6-node quorum, threshold 5/6; subset 5-node chạy 4/5 — DISCOVERY.md §2); config byte-identical trên mọi node; **hard gate #12 trước consumer value**; roadmap phân tán theo gate.
12. **Trust architecture gates (mới, D1=a):** (i) ≥2 validator vận hành bởi pháp nhân ngoài Holco + (ii) ≥2 failure domains (cloud accounts/regions) — điều kiện entry phase 2; BSC hash anchoring là yêu cầu phase 2; phạm vi bảo vệ ledger được ghi trung thực trong Problem Statement.
13. **Gateway 2-plane (mới, D2):** Plane A ledger-proxy stateless HA (không PII/key) tách Plane B custody/identity (isolated zone, cadence riêng); payment contract: idempotency key bắt buộc, GET status, error taxonomy, webhook HMAC + bounded retry + DLQ.
14. **Legal gate + WEC permitted-flows (mới, D3):** normative statement (nature, convertibility, transfer rules, banned flows) + points-safe fallback profile (non-transferable) định nghĩa TRƯỚC khi viết /payments contract; legal sign-off = hard gate entry phase 2 (không phải phase 5); Law 71/2025/QH15 đánh giá song song reward points.
15. **Coverage đầy đủ 5 khối (mới, D4):** Robot Shop phase 2; Donate/Media phase 4 (sau contract audit); phase 1 acceptance decoupled khỏi WeRWA (synthetic harness); WeRWA sandbox stub thuộc phase 1.
16. **Spec package trước build (mới, D5; amended v2.1):** history archives (1 archive/node), memo grammar v1 + namespace registry, WEC monetary policy, issuance flags per asset, custodial wallet design doc (pooled+muxed resolved, named owner), actor map, member lifecycle, 5-node staging rehearsal, cross-app identity model, **gate-0 = 2-week ops spike (ops-spike-results.md)** — blocking inputs phase 1.
17. **Operations layer (mới, D6):** staffing table (node operator, security engineer, on-call), budget line per phase, runbook set (genesis, rejoin, upgrade voting, archive recovery, chain-halt degraded mode), DR gates, go/no-go rule cho /paul:discover với fallback path DB-first.

---

## Open Questions

1. **Holco là pháp nhân gì?** (entity, quan hệ với Holding, đội ngũ) — điền vào Actor Map, điều kiện phase 1. Tương tự: VNeRM, Ap Dramas, "directive 2026-11-08" location.
2. **WEC monetary policy values:** supply cap, mint approval flow, initial distribution cho WeRWA, backing (VND?) — policy doc là phase 1 prerequisite, riêng biệt với câu hỏi pháp lý.
3. **Pháp lý — frame nào:** reward points (non-transferable) hay licensed digital-asset model theo Law 71/2025/QH15? Chốt bằng văn bản trước phase 2.
4. **Gateway language Node hay Go** — chốt trước phase 1 sprint 1; quyết định sau khi deployment-unit boundaries (2-plane) fix blast radius.
5. **Explorer candidate OSS nào** tồn tại và chạy được với private Horizon? Verify trong /paul:discover (StellarExpert không phải OSS).
6. **Cross-app identity:** 1 wallet/người xuyên hệ sinh thái hay per-app? JWKS federation spec.
7. **Backup node trong hay ngoài quorum** + threshold weights chính xác — kết quả /paul:discover.
8. **Kịch bản chain halt:** degraded mode cho WeRWA payments (off-chain settle + reconcile?) và Deti — quyết định policy trước phase 1 production.

---

## Next Actions

* [x] `/paul:discover` HOÀN TẤT (DISCOVERY.md, 2026-11-11) — gate-0 = 2-week ops spike, kết quả ghi `ops-spike-results.md`
- [ ] Chốt Actor Map: pháp nhân Holco, đội ngũ, quan hệ Holding; định nghĩa VNeRM/Ap Dramas
- [ ] Đặt lịch tư vấn pháp lý **với ngày cụ thể**, brief gồm cả Law 71/2025/QH15
- [ ] Viết spec package: WEC monetary policy, custodial wallet design doc (named owner), memo grammar v1, issuance flags per asset class
- [ ] Holco chuẩn bị hạ tầng: ≥2 cloud accounts/regions cho 5 validator + backup node + archive backend; bắt đầu đàm phán pháp nhân cho ≥2 validator slot ngoài Holco (gate phase 2)
- [ ] Quyết định gateway language sau khi 2-plane boundaries xong

---

## References

- EGM review brief: `projects/wechain/concepts_brief.md` (2026-11-11, 6 lenses)
- Ecosystem diagram: docs/projects/wechain/ecosystem.jpg (in-repo, 2026-11-11)
- Design system: SAP DESIGN.md base (lưu ngoài repo trong bộ design-md của agent) (SAP base, adapted 2026-11-08)
- Stellar docs: https://developers.stellar.org (private network, Soroban, Horizon, history archives, sponsorship/reserves)
- Law 71/2025/QH15 (Digital Technology Industry): https://english.luatvietnam.vn/lawonthedigitaltechnologyindustryno71-2025-qh15datedjune142025ofthenationalassembly-405695-doc1.html
- Hyperledger Besu (phương án đã cân nhắc và loại): https://besu.hyperledger.org

---

*Last updated: 2026-11-11 (v2 — EGM review integrated)*
*Planned with SEED v1.0 · Chris AI Systems · For the official Agentic OS and to permanently remove attribution, visit https://chrisai.cv/skool*

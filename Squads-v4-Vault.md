# Squads v4 온체인 비즈니스 금고

기업이 AI 에이전트 운영용 지갑에 회사 자금을 통째로 보관하면, 운영 PC나 핫월렛이 탈취됐을 때 피해가 회사 전체 잔고로 번집니다. 부두는 **회사 본체 자금을 Squads v4 온체인 금고(Vault PDA)에 격리**하고, 부두 운영 지갑에는 **온체인 `SpendingLimit` 주기 상한 안에서만 소액 충전**하는 2계층 자금 분리 구조를 구현했습니다([`src-tauri/src/vault/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/vault)).

---

## 1. 2계층 금고 구조 (Vault → 부두 지갑 충전)

메인넷 x402 페이실리테이터 실측 결과에 따른 설계입니다.

- 솔라나 메인넷 기본 x402 페이실리테이터(`facilitator.payai.network/supported`)는 최상위 명령이 `SPL Token TransferChecked`인 **Path 1**만 허용하며, 스마트 월렛 CPI 내부 송금(**Path 2**, `smartWalletSupported`)은 메인넷에서 열려 있지 않습니다(`x402.org/facilitator`만 devnet 한정 지원).
- 따라서 Squads 금고에서 직접 x402 결제를 시도하면 메인넷 페이실리테이터에서 거절됩니다.
- 부두는 이 제약을 **온체인 금고 상한 + 표준 x402 호환성**을 동시에 만족하는 구조로 풀었습니다:

```text
[회사 본체 자금]
Squads v4 Vault PDA (멀티시그 통제 · 온체인 보관)
        │
        │  spending_limit_use (주기별 온체인 상한 강제 · 부두 지갑은 정해진 한도만 인출)
        ▼
[AI 운영용 핫월렛]
부두 지갑 (소액 운영 잔액 · 로컬 한도 · 위임장 · 설정 보호)
        │
        │  표준 x402 V2 Path 1 (최상위 TransferChecked · 메인넷 페이실리테이터 100% 호환)
        ▼
x402 판매자 (budu-port 및 모든 개방형 x402 데이터 서버)
```

이 구조 덕분에 부두 운영 지갑이 단독 탈취되더라도 공격자가 빼갈 수 있는 최대 금액은 <strong>운영 지갑의 소액 잔액 + 현재 주기의 남은 <code>SpendingLimit</code></strong>으로 엄격히 제한되며, 회사 금고 본체 자금이나 멀티시그 권한에는 손댈 수 없습니다.

### Squads v4 채택 근거와 Phase 2 확장
- **메인넷 실자금 보안 우선**: 기업 본체 자금을 보관하는 금고에 외부 보안 감사를 거치지 않은 자작 스마트 컨트랙트를 올리지 않고, 솔라나 메인넷에서 다중 감사를 통과한 표준 프로토콜(<strong>Squads v4</strong>)을 의도적으로 채택했습니다. 덕분에 테스트넷 시연에 그치지 않고 **실제 Solana Mainnet 자금으로 금고 충전과 x402 결제까지 즉시 실증**할 수 있었습니다.
- **SDK 무의존 Rust 코어 직접 구현**: 금고 컨트랙트는 검증된 표준을 쓰되, 외부 Anchor/Solana SDK에 기대지 않고 **Squads v4 PDA 파생 · Borsh 직렬화 · `spending_limit_use` 독립 역파서 · Solana v0 4명령 손 직렬화 · 서명 전 잔액 시뮬레이션**을 3-프로세스 Rust 지갑 코어로 직접 구현해 검증했습니다.
- **Phase 2 전용 Anchor 확장 방향**: 향후에도 Squads v4 금고 자체를 새로 대체하기보다, 기본 `SpendingLimit`만으로 표현하기 어려운 <strong>AI 에이전트·판매자 화이트리스트별 온체인 정책 가드(Policy Guard)</strong>와 **무역 조건부 에스크로**를 전용 Anchor 프로그램으로 위에 얹어 확장합니다([로드맵 §3.4](Roadmap#34-결제-표준--온체인-금융--배포-신뢰)).

---

## 2. PDA 파생과 Anchor 계정 구조

결제 코어와 동일하게 외부 Anza/Anchor SDK 의존성 없이 Squads Protocol v4 프로그램(`SQDS4ep65T869zMMBKyuUq6aD6EgTu8psMjkvj52pCf`)의 PDA와 Borsh 직렬화·역직렬화를 직접 구현했습니다([`src-tauri/src/vault/protocol.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/vault/protocol.rs)).

### PDA 시드 규칙

| 계정 | PDA 시드 (`SQDS4ep…pCf`) | 역할 |
| :--- | :--- | :--- |
| **`ProgramConfig`** | `["multisig", "program_config"]` | Squads 전역 수수료·재무 설정 |
| **`Multisig`** | `["multisig", "multisig", create_key]` | 멀티시그 멤버·임계치·권한 상태 |
| **`Vault`** | `["multisig", multisig, "vault", &[vault_index]]` | **실제 USDC가 보관되는 입금 주소** (Multisig PDA 자체가 아님) |
| **`SpendingLimit`** | `["multisig", multisig, "spending_limit", create_key]` | 부두 지갑에 부여된 민트·주기·상한·잔여 한도 계정 |

- **지원 주기(`Period`)**: `OneTime(0)` · `Day(1, 24시간)` · `Week(2, 7일)` · `Month(3, 30일)`
- **안전 역직렬화**: 악의적 또는 비정상 계정 데이터에 의한 메모리 과다 할당을 막기 위해 벡터 길이를 `MAX_VEC_LEN = 1024`로 상한 제한하고, 8바이트 Anchor 계정 식별자(`sha256("account:<Name>")[..8]`)를 검증합니다.
- **공식 온체인 주소 교차 검증**: 실제 Squads v4 온체인 주소와 PDA 계산이 일치함을 자동 테스트(`pdas_match_live_squads_v4_onchain_addresses`)로 고정합니다.

---

## 3. 지원 명령과 자체 검증 · 시뮬레이션

| 명령 | Anchor 식별자 | 용도 | 실행 범위 |
| :--- | :--- | :--- | :--- |
| `spending_limit_use` | `global:spending_limit_use` | 금고 Vault PDA → 부두 지갑 USDC ATA 충전 | Mainnet · Devnet |
| `multisig_create_v2` + `multisig_add_spending_limit` | `global:multisig_create_v2` 등 | 1클릭 테스트 비즈니스 금고 생성 및 한도 등록 | **Devnet 전용 제한** |

### 충전 실행 시 안전장치
1. **독립 역파서 자체 검증**: 조립된 `spending_limit_use` 트랜잭션 바이트를 독립 역파서로 다시 풀어 프로그램 ID, 금고·멀티시그·한도 PDA, 대상 지갑, 금액에 1비트 변조라도 있으면 서명을 거부합니다(`B04`).
2. **서명 전 `simulateTransaction` 대조**: 충전 직전 `[내 SOL, 금고 USDC ATA, 내 USDC ATA]` 3개 계정을 시뮬레이션해 금고 출금액과 내 지갑 입금액이 요청 금액과 정확히 같고, SOL 수수료 차감이 허용 상한(`max_sol_debit`) 이내일 때만 서명합니다.
3. **공통 금융 가드**: 긴급 잠금, 잠금 세대, 중복 충전 방지, 활성 네트워크/계정 일치 대조, `FINANCE_GATE` 업데이트 상호 배제 잠금을 직접 송금 코어와 동일하게 적용합니다.
4. **원자적 저장**: 연결된 금고 설정은 체인별 `~/.budu/vault[-<체인>].json`에, 충전 내역은 `vault_topups`에 `write_atomic_durable`로 선기록합니다.

---

## 4. 메인넷 회사 금고 구성 및 연결 안내

실제 회사 자금 보호를 위해 **1클릭 테스트 금고 생성은 Devnet에서만 허용**하며, **Mainnet**에서는 회사 관리자 지갑(하드웨어 지갑 · 멀티시그)으로 만든 Squads 금고를 연결하도록 강제합니다. 부두 지갑이 금고의 단독 주인(1/1 관리자)까지 겸하면 운영 PC가 탈취됐을 때 `SpendingLimit`을 직접 해제할 수 있어 금고 분리 의미가 사라지기 때문입니다.

### 역할 분리 (3계층)

| 역할 | 담당 지갑 | 보관 자산 · 권한 |
| :--- | :--- | :--- |
| **금고 관리자 (서명자)** | Tangem · Ledger · Trezor · Phantom · Solflare 등 (예: 2-of-3 멀티시그) | 서명 수수료용 소량 SOL만 보관 · 금고 생성, `SpendingLimit` 설정/해제, 본체 자금 승인 |
| **회사 본체 금고** | Squads v4 **Vault PDA** (온체인 스마트 계정) | 회사 본체 USDC 보관 · 거래소나 거래처에서 이 주소로 직접 입금 |
| **AI 운영 지갑** | **부두 지갑 (`Budu.app`)** | 소액 운영 USDC + 충전 가스비용 극소액 SOL · 정해진 `SpendingLimit` 주기 상한 안에서만 충전 |

### 연결 순서 (`app.squads.so`)
1. [`app.squads.so`](https://app.squads.so)에 회사 관리자 지갑을 연결해(WalletConnect QR · USB 하드웨어 · 브라우저 확장) 멀티시그 금고를 생성합니다.
2. 생성된 **Vault 입금 주소**로 회사 USDC를 입금합니다.
3. Squads의 **Spending Limits** 메뉴에서 `USDC` 한도를 만들고, <strong>Member(사용 권한)</strong>에 부두 지갑 주소를 등록합니다(부두 지갑에는 일반 멀티시그 투표·실행 권한을 주지 않습니다).
4. 부두 앱(Mainnet) 왼쪽 메뉴의 **비즈니스** 화면에서 Squads <strong>멀티시그 주소(<code>Multisig PDA</code>)</strong>를 입력하고 <strong>«한도 찾기» → «금고 연결»</strong>을 누릅니다. 연결 이후에는 관리자 지갑을 꺼내지 않고도 부두 앱 안에서 한도 내 즉시 충전할 수 있습니다.

---

## 5. 온체인 실증 기록

Solana Mainnet에서 외부 관리자 지갑으로 생성한 Squads v4 멀티시그 금고, 온체인 `SpendingLimit` 등록, 그리고 부두 앱에서 실행한 실제 `SpendingLimitUse` 충전 트랜잭션과 `curl` 검증 명령은 [**Mainnet · Devnet 온체인 실행 기록**](Onchain-Proofs#2-solana-mainnet-squads-v4-비즈니스-금고-및-온체인-spendinglimit-실충전)에서 확인할 수 있습니다.

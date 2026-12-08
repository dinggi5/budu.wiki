# 개발 여정: 구상부터 실현까지 (Development Journey)

<strong>부두(Budu)</strong>는 2026년 11월 21일 부산항 해운·물류 현장의 데이터 조달 문제를 조사하며 첫 설계를 시작한 뒤, 18일간의 집중 개발을 거쳐 **`v1.6.0`**(macOS 공증 · Windows 설치본 · Solana Mainnet 실결제 및 Squads v4 금고 실충전 완료)까지 발전해 온 오픈소스 프로젝트입니다.

이 문서는 단순히 완성된 기능을 나열하는 대신, **처음 어떤 질문에서 출발했고, 무엇을 과감히 덜어냈으며, 개발 도중 마주한 실제 프로토콜 제약·크래시·보안 위협을 어떻게 실측과 코드로 해결했는지**를 시간순으로 정리합니다.

---

## 1. 숫자로 보는 개발 기록 (`2026-11-21` ~ `2026-12-08`)

| 항목 | 실현 지표 (`v1.6.0` 기준) |
| :--- | :--- |
| **개발 기간 및 배포 이력** | 18일간 **260+ 커밋** · **97건의 PR**(기능 단위 분리 · 리뷰 · Rebase 머지) · **24회 정식 태그 릴리스**(`v1.0.0` → `v1.6.0`) |
| **자동화 검증 · 보안 테스트** | 오프라인 CI 자동 테스트 **562건 통과** (macOS · Windows 매트릭스 매 커밋 실행) · 공격 시나리오 **B01–B19** 자동화 |
| **코드 품질 규율** | 비테스트 전 소스 파일 **400줄 이하** 유지(최대 400줄) · Rust 3개 크레이트 `clippy -D warnings` 경고 **0건** · 디자인 토큰 정적 강제 |
| **실물 배포 · 체험 환경** | Apple Developer ID 서명·공증 macOS DMG · Windows NSIS 설치본 · 앱 내 자동 업데이트 · [웹 데모](https://dinggi5.github.io/budu/demo/) · [무서버 웹 검증기](https://dinggi5.github.io/budu/) |
| **온체인 실증** | **Solana Mainnet** `x402` 실결제(`0.06 USDC` · 구매자 `0 SOL`) 및 **Mainnet Squads v4 금고** 실충전(`0.1 USDC`) 온체인 확정 |

---

## 2. 구상의 출발점 — 현장 조사에서 제품 방향 확정까지

### 2.1 처음 던진 질문: "AI에게 지갑을 그대로 맡기면 어떤 사고가 날까?"
AI 에이전트가 `x402` 표준으로 유료 API를 호출하는 CLI 도구는 이미 등장하고 있었습니다. 하지만 기업 실무에서 AI 프로세스 안에 개인키를 함께 두면, 외부 웹페이지의 간접 프롬프트 인젝션이나 에이전트 오작동 한 번으로 자금이 통째로 빠져나갈 수 있습니다.

그래서 부두의 출발점은 <strong>"결제 기능"이 아니라 "지출 통제와 신뢰 경계"</strong>였습니다. AI 에이전트와 통신하는 네트워크 프로세스(`budu-mcp`)에서 개인키를 완전히 떼어 내고, 별도의 데스크톱 지갑(`Budu.app`)이 사람 승인 · 누적 한도 · 설정 무결성 · 감사 증빙을 통제하는 구조를 첫 원칙으로 세웠습니다.

### 2.2 부산항 현장·제도 조사가 바꾼 기획
"어디서 이 지출 통제 지갑이 가장 절실한가"를 확인하기 위해 부산항 해운·물류 데이터 환경과 국내외 무역결제 실증 사례([`docs/RESEARCH-busan-trade.md`](https://github.com/dinggi5/budu/blob/main/docs/RESEARCH-busan-trade.md))를 조사하며 세 가지 현실을 확인했습니다.

1. **데이터의 파편화와 체선 리스크**: 한국 수출입 물량의 <strong>99.7%</strong>가 해운을 통해 오가고 선박 체선(Demurrage)이 하루만 발생해도 수천만 원에서 억 단위 손실이 생기지만, 정작 중소 해운·물류사가 입항 준비 보고서 하나를 만들려면 기상청(파고) · 국립해양조사원(조석) · 해양수산부(선박운항)에 각각 가입해 API 키를 발급받거나 사이트를 일일이 열어야 했습니다.
2. **송금 자체보다 병목은 «증빙과 내부통제»**: 국내외 스테이블코인 무역결제 실증 사례들을 살펴보니, 토큰을 전송하는 기술 자체보다 <strong>'어떤 거래가 어떤 서류·예산·승인 아래에서 일어났는지 감사와 회계로 연결하는 증빙 체계'</strong>가 실제 도입의 핵심이었습니다.
3. **지금 바로 성립하는 실무 영역**: 거액 무역대금 결제 자체는 외환 제도 정비와 은행 컨소시엄의 영역이지만, AI 에이전트가 입항 판단을 위해 건당 <strong>0.06 USDC(약 80원)</strong>로 항만·기상 데이터를 사 오는 **무역 백오피스 소액 데이터 조달**은 기존 카드·PG 수수료 구조로는 성립하지 않아 `x402`와 솔라나의 가치가 가장 선명하게 드러나는 자리였습니다.

### 2.3 초기에 과감히 덜어낸 것과 핵심으로 올린 것
초기 기획 단계에서 모든 것을 한꺼번에 넣으려 하지 않고, **지금 진짜 작동하고 검증 가능한 구조**에 집중하기 위해 범위를 날카롭게 재정의했습니다.

| 초기 검토안 | 실제 선택한 방향 | 결정 이유 |
| :--- | :--- | :--- |
| **폐쇄형 자체 데이터 마켓** | 개방형 `x402` 표준 지갑 + 첫 실데이터 게이트웨이(`budu-port`) + 로컬 우선 디렉터리 | 특정 마켓에 종속되지 않아야 앞으로 등장할 국내외 해운·관세·IoT `x402` 판매자와 코드 수정 없이 연결됨 |
| **선적 에스크로 컨트랙트** | 무역 백오피스 소액 결제 + 프로젝트(작업) 단위 예산 · 온체인 증빙 · ERP 전표 | 외환 규제 미개방 영역을 억지로 흉내 내기보다, 지금 즉시 실결제와 회계·감사까지 완결할 수 있는 워크플로를 우선 완성 |
| **단일 프로세스 CLI 지갑** | OS 수준 2프로세스 분리(`Budu.app` ↔ `budu-mcp`) + 네이티브 데스크톱 앱 | 비개발자 실무자도 승인 창·한도·영수증·금고를 직관적으로 통제하고, AI 프로세스가 침해돼도 개인키를 구조적으로 격리 |

---

## 3. 구상에서 `v1.6.0`까지 — 6단계 진화 과정

부두는 한 번에 거대한 기능을 얹지 않고, **결제 코어 → AI 신원·위임 → 제3자 감사·변조 방어 → 온체인 금고·상시 AI 방어 → 크로스플랫폼·시뮬레이션·메인넷 실증 → 상업화 인프라**의 6단계로 계층을 쌓아 올렸습니다.

```mermaid
flowchart TD
    subgraph P1["초기 구축 · 기반 확립 (11/21 – 12/07)"]
        direction LR
        S1["1단계 · v1.0.0<br/>2프로세스 결제 코어<br/>v0 손 직렬화 · Devnet 실결제"]
        S2["2단계 · v1.0.3–v1.2.2<br/>AI 키 · 위임장 · 응답 캐시<br/>브랜드 · Apple 공증 배포"]
        S3["3단계 · v1.3.0–v1.3.5<br/>무서버 웹 검증기 · 설정 보호<br/>공공 실데이터 · 400줄 모듈화"]
        S1 --> S2 --> S3
    end

    subgraph P2["기업 통제 · 크로스플랫폼 · 상업화 (12/07 – 12/08)"]
        direction LR
        S4["4단계 · v1.4.0–v1.4.2<br/>Squads v4 온체인 금고<br/>연타·유사주소·출처추적 방어"]
        S5["5단계 · v1.5.0–v1.5.3<br/>Windows · 시뮬레이션 · Pay-on-Success<br/>X25519 기밀 · Mainnet 실증"]
        S6["6단계 · v1.6.0<br/>수수료 10% 원장 · 데이터 디렉터리<br/>무역 경비 ERP 전표 · 공식 위키"]
        S4 --> S5 --> S6
    end

    P1 --> P2
```

### 1단계 · 결제 코어와 프로세스 분리 (`11/21 – 11/27` · `v1.0.0`)
- **2프로세스 신뢰 경계 확립**: 네트워크와 `402` 파싱을 담당하는 `budu-mcp`(키 없음)와 개인키 암호화 보관·서명을 맡는 `Budu.app`을 `~/.budu/` 파일 IPC로 분리했습니다.
- **닫힌 솔라나 결제 코어**: BIP-39 → SLIP-0010(`m/44'/501'/{n}'/0'`) 팬텀 호환 키 파생과 Solana v0 4명령 손 직렬화([`svm_x402.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/svm_x402.rs))를 구현하고, 공식 `@x402/svm` 클라이언트가 만든 트랜잭션과 서명까지 바이트 단위 100% 일치를 검증한 뒤 Devnet 첫 실결제를 성공시켰습니다.
- **실무 지출 제어의 기초**: 결제 승인 전 한도 차단, 프로젝트(작업) 단위 예산, `finalized` 블록 높이 기준 온체인 정산 확정 및 미정산 1회 환불([`confirm.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/confirm.rs)), USDC·SOL 직접 송금을 완성해 공개 저장소 첫 버전 <strong><code>v1.0.0</code></strong>을 출시했습니다.

### 2단계 · AI 신원 · 위임장 · 절약 · 공증 배포 (`11/28 – 12/03` · `v1.0.3` → `v1.2.2`)
- **Apple 공식 배포 파이프라인**: [`scripts/release.sh`](https://github.com/dinggi5/budu/blob/main/scripts/release.sh)를 구축해 컴파일과 서명 자격증명을 격리하고, 앱·사이드카·DMG 전 구간에 Developer ID 하드닝 런타임 서명과 Apple `notarytool` 공증·스테이플을 자동화했습니다.
- **AI 에이전트 키 · 위임장 · 조달 영수증 (`v1.1.0`)**: AP2 Intent Mandate 개념을 참고해 에이전트별 Ed25519 키와 Solana Offchain Message v0 서명 기반 **AI 예산(위임장)** 및 **조달 영수증**을 구현했습니다. Claude Code · Codex · Antigravity 연결과 데스크톱 앱 내장 CLI 자동 탐지까지 통합했습니다.
- **응답 캐시와 브랜드 정립 (`v1.2.0` – `v1.2.2`)**: 판매자 `Cache-Control` 신선도 안의 중복 호출을 0원으로 처리하는 응답 캐시([`saving.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-mcp/src/saving.rs))와 입항 묶음 브리핑(`/busan-arrival-brief`, `0.06 USDC`)을 추가했고, 기하 갈매기 아이콘 · 구 부산기 블루(`#004B95`) · 항만 버밀리온(`#C43326`) 브랜드와 다중 계정 관리를 완성했습니다.

### 3단계 · 제3자 감사 검증 · 설정 변조 방어 · 공공 실데이터 (`12/04 – 12/07` · `v1.3.0` → `v1.3.5`)
- **무서버 웹 검증기와 `did:web` 회사 신원 (`v1.3.0`)**: 결제 메모에 위임장 해시(`budu:<hash>:<nonce>`)를 앵커링하고, 회사 도메인 `/.well-known/budu.json` 증명과 브라우저 정적 검증기([`Budu Verify`](https://dinggi5.github.io/budu/))를 배포해 제3자가 서버 없이 솔라나 RPC와 도메인을 직접 대조하도록 만들었습니다.
- **설정 변조 탐지 (`v1.3.2`)**: 지갑 계정 0 키로 한도·화이트리스트·에이전트 등록부를 서명하는 설정 보호([`seal.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/seal.rs))와 `wallet.enc` v4 AES-GCM AAD 표식을 도입해, 앱 외부에서 설정을 완화하거나 보호 기록을 지우면 즉시 자율 결제를 중단하도록 막았습니다.
- **공공 실데이터 · CI · 대규모 모듈화 (`v1.3.3` – `v1.3.5`)**: 공유 코드를 정식 크레이트 `budu-shared`로 분리하고 GitHub Actions CI를 가동했습니다. 기상청 파고 · 국립해양조사원 조석 · 해양수산부 선박운항 3개 기관 실데이터를 연동하고 `budu-port` 메인넷(PayAI) 지원을 열었으며, 전체 코드베이스 4개 영역 보안 감사와 **전 비테스트 파일 400줄 이하 리팩토링**, 약관·개인정보 처리방침([`TERMS.md`](https://github.com/dinggi5/budu/blob/main/TERMS.md) · [`PRIVACY.md`](https://github.com/dinggi5/budu/blob/main/PRIVACY.md))을 마무리했습니다.

### 4단계 · Squads v4 온체인 금고 & 상시 AI 방어 3종 (`12/07 – 12/08` · `v1.4.0` → `v1.4.2`)
- **Squads v4 비즈니스 금고 (`v1.4.0`)**: 회사 본체 자금을 온체인 멀티시그 금고에 분리 보관하고, 부두 운영 지갑은 온체인 `SpendingLimit` 안에서만 충전하는 구조를 SDK 없이 Borsh/PDA 손 직렬화로 직접 구현([`vault/protocol.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/vault/protocol.rs))해 전용 «비즈니스» 화면에 통합했습니다.
- **상시 방어 3종 완성 (`v1.4.2`)**: 토글 없이 항상 켜지는 보안 장치로 ① **소액 연타 차단 · 판매자 주소 고정**, ② **유사 주소 경고(Address Poisoning)**([`similar.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/similar.rs)), ③ **외부 응답 출처 추적(Taint Tracking)**([`taint.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-mcp/src/taint.rs))을 구현했습니다. 이와 함께 거래처 주소록, 빈 토큰 계정 SOL 예치금 회수, 우선순위 수수료, 표시 통화를 더해 지갑 실사용성을 끌어올렸습니다.

### 5단계 · 크로스플랫폼 · 시뮬레이션 · Pay-on-Success · 메인넷 실증 (`12/08` · `v1.5.0` → `v1.5.3`)
- **Windows 정식 지원 및 자동 업데이트 (`v1.5.0` – `v1.5.1`)**: macOS 전용 시스템 호출을 OS별 모듈로 격리하고 Windows 작업표시줄 트레이 · Toast 알림 · Win32 Job Object 프로세스 트리 관리 · NSIS 설치본 자동 빌드 파이프라인을 구축했으며, SignPath Foundation 오픈소스 코드 서명 심사를 신청했습니다. 이어 보유 SPL · Token-2022(PYUSD · USDG 등) fail-closed 확장 검증 송금과 Ed25519 서명 검증 기반 앱 내 자동 업데이트([`updater.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/updater.rs))를 추가했습니다.
- **서명 전 시뮬레이션 · 성공 후 정산 · 기밀 암호화 (`v1.5.2` – `v1.5.3`)**: 모든 서명 직전에 동일 슬롯 `simulateTransaction`으로 전후 잔액 변화를 대조([`simulate.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/simulate.rs))하고, 게이트웨이의 9.5초 마감 **성공 후 정산(Pay-on-Success)**([`pay-on-success.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/pay-on-success.mjs))과 원천 API 메타 영수증(`source_hash` · `verify_url`), 그리고 선박명·`B/L` 같은 기밀 업무 정보의 **솔트 SHA-256 / X25519 암호화 첨부**([`biz_memo.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-shared/src/biz_memo.rs)) 및 `Budu Verify` 9항목 로컬 복호화까지 완성했습니다.
- **Solana Mainnet 실증 완료**: 실제 Solana Mainnet에서 AI 에이전트가 `0.06 USDC`(`0 SOL`)로 `/busan-arrival-brief`를 결제·정산하고, 외부 관리자 멀티시그 **Mainnet Squads v4 금고**에서 온체인 `SpendingLimit`으로 `0.1 USDC`를 부두 지갑에 실충전하는 전 과정을 온체인에 확정했습니다([온체인 실행 기록](Onchain-Proofs)).

### 6단계 · 상업화 기반: 수수료 원장 · 디렉터리 · 무역 경비 ERP (`12/08` · `v1.6.0`)
- **수익 모델의 코드 실체화**: `budu-port`에 정수 micro-USDC 기반 **x402 거래 수수료(10%) 원장 및 2단계 예약·복구 공급사 정산 파이프라인**([`ledger.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/ledger.mjs))을 구현했습니다(공공 원본 0% · 부두 가공 브리핑 100% · 민간 파트너 10% + 도메인 인증 첫 `100 USDC` 무료).
- **확장 가능한 무역·회계 연결**: `UN/LOCODE` 기반 로컬 우선 **무역·항만 데이터 디렉터리**([`directory.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/directory.rs))와 원클릭 허용(SSRF · 비전역 IP 차단 도메인 확인 포함), 선박·항차·`B/L` 태그 기반 **더존 · QuickBooks · CargoWise ERP 전표 및 인쇄용 HTML 정산서**([`receipt/erp.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/receipt/erp.rs))를 완성하고, 4개 아코디언 도움말과 공식 기술·보안 위키를 구축했습니다.

---

## 4. 실측과 시행착오가 만든 7가지 엔지니어링 결정

단순히 문서를 읽고 옮겨 적는 대신, **실제 네트워크·실제 바이너리·실제 API에 부딪혀 확인한 문제들**이 부두의 설계를 단단하게 만들었습니다.

### 1. SDK 대신 Solana v0 4명령 손 직렬화 + 독립 역파서 (`Closed-by-Construction`)
- **마주한 문제**: 초기 설계에서 범용 솔라나 SDK 크레이트 조합을 검토했을 때 의존성 버전 충돌과 바이너리 비대화 문제가 드러났고, 더 본질적으로는 외부에서 넘겨받은 트랜잭션 바이트에 서명(블라인드 서명)하는 구조 자체가 `Approve`나 `SetAuthority` 주입 위험을 남겼습니다.
- **해결**: [`src-tauri/src/svm_x402.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/svm_x402.rs)가 정확히 4개 명령(`ComputeBudget`×2 · `SPL TransferChecked` · `SPL Memo`)만 손으로 직렬화하고, 독립 역파서(`verify_message`)로 다시 분해해 승인 조건과 단 1비트라도 어긋나면 서명을 차단하도록 설계했습니다. 공식 `@x402/svm` 클라이언트가 생성한 골든 벡터와 서명까지 바이트 단위 100% 일치를 자동 테스트로 고정했습니다.
- **결제 순서 불변식**: 402 응답 시점에 트랜잭션을 먼저 조립하면 사람이 승인 창에서 검토하는 사이 솔라나 블록해시(약 60~90초)가 만료됩니다. 이를 막기 위해 **«승인 → 블록해시 조회 → 조립 → 자체 검증 → 시뮬레이션 → 서명»** 순서를 코어 불변식으로 못 박았습니다.

### 2. 페이실리테이터 실측에서 나온 Squads v4 «금고 → 운영 지갑 충전» 설계
- **마주한 문제**: 처음에는 Squads v4 멀티시그 금고에서 곧바로 x402 결제를 내보내는 방식을 검토했습니다. 그러나 실제 메인넷 기본 페이실리테이터(`/supported`)를 직접 조회해 보니 스마트 월렛 CPI 송금(`smartWalletSupported`)을 지원하지 않고 최상위 `TransferChecked`만 허용한다는 사실을 확인했습니다.
- **해결**: 메인넷 범용 호환성과 온체인 자금 격리를 동시에 만족시키기 위해 **«회사 본체 자금은 Squads v4 온체인 Vault PDA에 격리 → 부두 운영 지갑에는 멀티시그 권한 없이 `SpendingLimit`만 부여해 필요액만 충전 → 표준 Path 1 x402 결제»** 구조로 전환했습니다([Squads v4 설계 상세](Squads-v4-Vault)).

### 3. 첫 실물 승인 테스트에서 잡은 Rust `async` 215 KB 스택 오버플로
- **마주한 문제**: 300여 건의 단위 테스트를 모두 통과한 뒤 첫 실물 GUI 승인 테스트를 돌리자, 비밀번호 승인 직후 앱이 즉시 크래시(`tokio` 워커 스레드 스택 오버플로)했습니다. `size_of_val`로 실측해 보니 `with_pinned_chain`과 `with_pinned_account` 래퍼가 중첩된 `async fn` 상태 머신을 통째로 품으면서 층마다 4배씩 부풀어 승인 future 하나가 <strong>215,344 바이트(약 215 KB)</strong>에 달해 있었습니다.
- **해결**: 두 래퍼를 `Box::pin` 기반으로 전환해 future 크기를 <strong>544 바이트(99.7% 축소)</strong>로 줄였고, 이후 같은 문제가 절대 재발하지 않도록 결제 승인 · 프로젝트 예산 · 백그라운드 정산 · MCP 실행 future가 **16 KB를 넘으면 CI가 즉시 실패하는 회귀 가드**([`src-tauri/src/ipc/future_size_guard.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/ipc/future_size_guard.rs))를 영구 추가했습니다.

### 4. 공공 실데이터 실전 엣지 케이스와 «성공 후 정산(Pay-on-Success)»
- **마주한 문제**: 기상청 · 국립해양조사원 · 해양수산부 공공 API를 실제로 붙이자 관측 결측치(`-99`), 줄 끝 쉼표·등호, 지점명 공백으로 인한 열 밀림, ETag `304` 빈 본문 응답, 업스트림 타임아웃 등 명세서에 적히지 않은 실전 문제들이 드러났습니다. 업스트림이 깨졌는데도 USDC가 먼저 정산되면 안 되었습니다.
- **해결**: `budu-port`에 [`pay-on-success.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/pay-on-success.mjs)를 도입해 `x402` 사전 `verify`만 통과시킨 뒤 **9.5초 단조 시계 마감** 안에 HTTP 2xx · 명시적 에러 필드 부재 · 경로별 필수 스키마를 통과한 경우에만 `facilitator.settle()`을 호출하도록 바꿨습니다. 동시에 수신 원문 바이트의 SHA-256(`source_hash`)과 1클릭 `verify_url`을 싣는 [`meta-receipt.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/meta-receipt.mjs)를 결합했습니다.

### 5. 로컬 파일 변조와 간접 프롬프트 인젝션에 맞선 다층 방어 (`B01–B19`)
- **마주한 문제**: 지갑 프로세스를 분리했더라도, 악성 프롬프트나 외부 조작이 `~/.budu/settings.json`의 한도를 슬쩍 올리거나, 외부 웹사이트 본문에 숨긴 지시로 AI가 공격자 주소로 연쇄 결제를 시도하거나, 앞뒤 글자가 비슷한 주소(Address Poisoning)로 착각을 유도할 수 있었습니다.
- **해결**: 공격 경로를 **B01–B19** 시나리오로 분류하고 각각 자동화 테스트와 방어 코드를 짝지었습니다([공격 시나리오 매트릭스](Security-Test-Matrix)).
  - **설정 보호 (`seal.rs` · `wallet.enc` v4 AAD)**: 지갑 계정 0 키로 서명한 기준선과 비교해 외부 변조·기록 삭제 시 즉시 자율 결제를 중단.
  - **유사 주소 경고 (`similar.rs`)**: 내 계정·화이트리스트·전체 아카이브와 대조해 앞뒤 3자 일치 또는 1~2자 치환을 탐지하고 다른 글자를 빨간색으로 강조.
  - **외부 응답 출처 추적 (`taint.rs`)**: `x402_fetch`가 읽은 외부 응답과 리다이렉트 홉의 교차 출처 URL·솔라나 주소를 15분간 파일 잠금 저장소에 기록하고, 오염 시 자율·예산·자동 학습을 전면 차단.

### 6. 네트워크 · 암호 · OS 실측으로 바로잡은 디테일 4선
- **솔라나 계정 렌트 동적 조회**: 라이브 시뮬레이션에서 실제 새 토큰 계좌 렌트(`1,488,440 lamports`)가 과거 고정 상수(`2,039,280`)와 달라진 것을 실측하고, 매 송금 시 `getMinimumBalanceForRentExemption`을 실시간 조회하되 실패 시에만 보수적 상한으로 폴백하도록 수정했습니다.
- **동일 슬롯 시뮬레이션 대조**: `getMultipleAccounts`(전)와 `simulateTransaction`(후)의 슬롯이 어긋나면 다른 트랜잭션의 입출금이 섞일 수 있습니다. `pre_slot == post_slot` 일치 시에만 통과(최대 3회 재시도, 불일치 시 fail-closed)하도록 강화했습니다.
- **상수 시간 네이티브 WebCrypto `X25519` 채택**: 초기 브라우저 복호화 프로토타입의 `BigInt` Montgomery ladder가 비밀키 비트 분기에 따른 타이밍 노출 우려가 있음을 확인하고, RFC 8410 PKCS#8 래퍼 + 네이티브 `crypto.subtle.deriveBits({ name: "X25519" })`([`docs/biz.js`](https://github.com/dinggi5/budu/blob/main/docs/biz.js))로 교체한 뒤 Rust↔JS 결정적 벡터 바이트 일치를 검증했습니다.
- **Windows PowerShell 5.1 인자 인용과 Job Object**: Windows CI 실측에서 PowerShell 5.1의 `NeedQuotes`가 공백과 따옴표가 섞인 JSON 인자를 이중 분할하는 문제를 발견해 JSON 내부 공백을 표준 `\u0020`으로 정규화했고, 타임아웃 시 손자 프로세스까지 깔끔히 정리하도록 Win32 Job Object RAII 래퍼를 적용했습니다.

### 7. 디자인과 언어의 절제 — «2색 · 4단계 글자 · 보편적 용어 · 선 걷어내기»
- 초기 버전에서 16종에 달하던 글자 크기와 여러 강조 색상을 **회색 계열 + 구 부산기 블루(`#004B95`, 버튼 대비 `8.6:1` AAA) + 항만 버밀리온(`#C43326`)** 2색 토큰과 <strong>4단계 타이포그래피(<code>12 / 14 / 18 / hero</code>)</strong>로 압축하고, [`scripts/check.mjs`](https://github.com/dinggi5/budu/blob/main/scripts/check.mjs) 1단계 정적 검사로 임의 색상·픽셀 크기 유입을 자동 차단했습니다.
- 초기 메뉴바 팝오버 중심 구조에서 **큰 창 기본 + 선택적 메뉴바 팝오버**로 중심을 옮겼고, 목록 행 사이의 불필요한 구분선을 걷어내 여백과 면으로 정보를 구분했습니다.
- 내부 용어 대신 비개발자 실무자도 바로 이해하는 **«설정 보호»**, **«AI 예산»**, **«화이트리스트»** 같은 보편적 용어로 다듬고, 사용자가 매번 건드릴 필요 없는 내부 안전장치는 평소 화면을 어지럽히지 않다가 예외가 발생할 때만 명확한 팝업으로 알리는 UX 원칙을 지켰습니다.

---

## 5. 품질을 지킨 개발 규율과 검증 성장 추이

짧은 기간에 24회 릴리스를 거듭하면서도 결제 코어와 보안 경계의 안정성을 지키기 위해 다음 네 가지 규율을 끝까지 유지했습니다.

1. **기능 단위 PR · `main` 보호 · Rebase 머지**: `main` 직접 푸시를 막고 기능 하나당 독립 PR(총 97건 머지)로 분리했습니다. 모든 PR은 7종 표준 라벨(`Feature · Bug · Security · Design · Refactor · Docs · Maintenance`)과 비개발자도 읽을 수 있는 변경 설명, 독립적인 코드·보안 리뷰, 그리고 CI 통과를 거친 뒤 머지했습니다.
2. **비테스트 전 소스 파일 400줄 이하 상한**: 코드가 커질 때마다 1,000줄이 넘어가던 핵심 파일(`policy.rs`, `history.rs`, `server.mjs`, `SettingsScreen.tsx` 등)을 역할별 하위 모듈과 정식 공유 크레이트(`budu-shared`)로 분리했습니다. 현재 `v1.6.0` 기준 전체 비테스트 소스 파일의 최대 길이는 **400줄 이하**(`svm_x402.rs` 398줄 · `flow.rs` 399줄 · `vault.rs` 400줄)입니다.
3. **매 커밋 8단계 크로스플랫폼 CI (`npm run check`)**: 디자인 규칙 → `tsc` → 3개 Rust 크레이트(`budu-shared` · `budu-mcp` · `src-tauri`) `clippy -D warnings` 및 단위 테스트 → `budu-port` 파서·정산·원장 테스트 → `Budu Verify` Rust↔JS 교차 테스트를 macOS · Windows 러너에서 매 커밋 검증합니다.
4. **정직한 한계 공개**: 현재 구현의 범위와 OS 경계 밖 한계는 과장하지 않고 [**보안 모델 · 남아 있는 한계**](Security-Model#4-남아-있는-한계)에 8가지 항목으로 투명하게 기록했습니다.

### 마일스톤별 자동화 테스트 성장 추이

| 시점 (릴리스) | 오프라인 자동 테스트 | 주요 추가 검증 범위 |
| :--- | :---: | :--- |
| **`v1.0.0`** (`11-27`) | **340건** | v0 4명령 손 직렬화·골든 벡터 일치, 프로젝트 예산, 온체인 정산 확정·환불, 직접 송금 |
| **`v1.1.0`** (`11-30`) | **375건** | 에이전트 Ed25519 키 서명, Offchain Message v0 위임장 사슬, 조달 영수증 |
| **`v1.4.0`** (`12-07`) | **436건** | `budu-shared` 중복 제거 후 `Budu Verify` 21건 + `seal.rs` + Squads v4 PDA·Borsh 역파서 |
| **`v1.4.2`** (`12-08`) | **497건** | 연타 차단 · 판매자 주소 고정 · 유사 주소(`similar.rs`) · 외부 출처 추적(`taint.rs`) |
| **`v1.5.0`** (`12-08`) | **515건** | Windows 코어·트레이·Win32 Job Object · **macOS + Windows CI 매트릭스 가동** |
| **`v1.5.2`** (`12-08`) | **532건** | 서명 전 동일 슬롯 `simulateTransaction` · `Pay-on-Success` · 원천 메타 영수증 |
| **`v1.5.3`** (`12-08`) | **551건** | `X25519` · 솔트 `SHA-256` 기밀 첨부(Rust↔WebCrypto 교차 벡터) · Windows NTFS ACL |
| **`v1.6.0`** (`12-08`) | **562건** | `budu-port` 수수료 10% 원장·2단계 정산 · 데이터 디렉터리 SSRF 차단 · 정수 환율 ERP 전표 |

---

## 6. 버전별 주요 릴리스 이력 (`v1.0.0` → `v1.6.0`)

전체 24개 정식 태그 릴리스의 흐름을 마일스톤 단위로 정리했습니다. 각 링크에서 당시 릴리스 노트와 배포 산출물을 확인할 수 있습니다.

| 버전 구간 | 날짜 | 핵심 변화 |
| :--- | :--- | :--- |
| [**`v1.0.0`**](https://github.com/dinggi5/budu/releases/tag/v1.0.0) | `2026-11-27` | 최초 공개 — 2프로세스 분리, Solana v0 4명령 손 직렬화·역파서, 프로젝트 예산, 정산 온체인 확정·만료 환불, USDC·SOL 직접 송금, 2색·4단계 타이포 체계 |
| [**`v1.0.1`**](https://github.com/dinggi5/budu/releases/tag/v1.0.1) – [**`v1.0.3`**](https://github.com/dinggi5/budu/releases/tag/v1.0.3) | `11-28` ~ `11-30` | 네트워크별 한도, 승인 요청 바꿔치기 차단, 보관 파일 체인 확정·환불, Apple Developer ID 서명·공증 배포 스크립트(`release.sh`) 구축 |
| [**`v1.1.0`**](https://github.com/dinggi5/budu/releases/tag/v1.1.0) – [**`v1.1.2`**](https://github.com/dinggi5/budu/releases/tag/v1.1.2) | `11-30` ~ `12-01` | AI 에이전트별 Ed25519 키, 서명된 AI 예산(위임장), 조달 영수증, Claude Code · Codex · Antigravity 연동 |
| [**`v1.2.0`**](https://github.com/dinggi5/budu/releases/tag/v1.2.0) – [**`v1.2.2`**](https://github.com/dinggi5/budu/releases/tag/v1.2.2) | `12-01` ~ `12-03` | `Cache-Control` 응답 캐시·절약액 집계, 입항 묶음 브리핑(`0.06 USDC`), 기하 갈매기 아이콘·구 부산기 블루·항만 버밀리온, 다중 계정 관리, `packages/` 구조 개편 |
| [**`v1.3.0`**](https://github.com/dinggi5/budu/releases/tag/v1.3.0) – [**`v1.3.2`**](https://github.com/dinggi5/budu/releases/tag/v1.3.2) | `12-04` ~ `12-05` | 결제 메모 위임장 해시, `did:web` 회사 도메인 증명, 무서버 웹 검증기(`Budu Verify`), AI별 내역·캐시 격리, 계정 0 서명 설정 보호(`seal.rs` · `wallet.enc` v4 AAD) |
| [**`v1.3.3`**](https://github.com/dinggi5/budu/releases/tag/v1.3.3) – [**`v1.3.5`**](https://github.com/dinggi5/budu/releases/tag/v1.3.5) | `12-06` ~ `12-07` | `budu-shared` 크레이트 정식화, GitHub Actions CI, 기상청·국립해양조사원·해양수산부 실데이터 연동, `budu-port` 메인넷(PayAI), 전 파일 400줄 이하 모듈화·전면 보안 감사, 약관·개인정보 처리방침 |
| [**`v1.4.0`**](https://github.com/dinggi5/budu/releases/tag/v1.4.0) – [**`v1.4.2`**](https://github.com/dinggi5/budu/releases/tag/v1.4.2) | `12-07` ~ `12-08` | Squads v4 온체인 비즈니스 금고(`SpendingLimit` 충전), 위임장 헤더 최소 공개, 상시 방어 3종(연타·주소 고정 / 유사 주소 경고 / 외부 출처 추적), 거래처 주소록·빈 토큰 계정 회수·표시 통화 |
| [**`v1.5.0`**](https://github.com/dinggi5/budu/releases/tag/v1.5.0) – [**`v1.5.1`**](https://github.com/dinggi5/budu/releases/tag/v1.5.1) | `12-08` | Windows 정식 지원·CI 매트릭스·NSIS 설치본 자동 빌드, SignPath 코드 서명 신청, 보유 SPL·Token-2022(PYUSD·USDG) fail-closed 송금, Ed25519 서명 검증 앱 내 자동 업데이트(`FINANCE_GATE`) |
| [**`v1.5.2`**](https://github.com/dinggi5/budu/releases/tag/v1.5.2) – [**`v1.5.3`**](https://github.com/dinggi5/budu/releases/tag/v1.5.3) | `12-08` | 서명 전 동일 슬롯 `simulateTransaction`, `Pay-on-Success` 9.5초 정산, 원천 메타 영수증(`source_hash` · `verify_url`), X25519·SHA-256 기밀 첨부 및 검증기 9항목 복호화, **Solana Mainnet x402 실결제 및 Squads v4 금고 실충전 완료** |
| [**`v1.6.0`**](https://github.com/dinggi5/budu/releases/tag/v1.6.0) | `12-08` | `budu-port` x402 수수료(10%) 원장·2단계 공급사 정산, 무역·항만 데이터 디렉터리(`UN/LOCODE`), 선박·항차·`B/L` 무역 경비 정산서 및 더존·QuickBooks·CargoWise ERP 전표, 4개 카테고리 아코디언 도움말, 기술·보안 위키 구축 |

---

## 7. 이어서 보기

- **설계와 보안 상세**: [**시스템 아키텍처 & 신뢰 경계**](Architecture) · [**보안 모델 · 다층 방어 · 한계**](Security-Model) · [**공격 시나리오 테스트 (B01–B19)**](Security-Test-Matrix)
- **직접 검증해 보기**: [**Mainnet · Devnet 온체인 실행 기록**](Onchain-Proofs) · [**부두 웹 검증기 (`Budu Verify`)**](https://dinggi5.github.io/budu/) · [**웹에서 앱 체험하기**](https://dinggi5.github.io/budu/demo/)
- **다음 단계**: [**로드맵 및 확장 전략 (`v1.7` · `Phase 2`)**](Roadmap)

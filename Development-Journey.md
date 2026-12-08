# 개발 과정 (Development Journey)

<strong>부두(Budu)</strong>는 2026년 5월 말 `x402` 프로토콜에 대한 관심으로 시작해 반년간 개발해 온 로컬 AI 지갑 [**Kura (`dinggi5/kura`)**](https://github.com/dinggi5/kura)를 원천으로 삼아, 2026년 11월 공모전을 계기로 **Solana 기반 부산항 해운·물류 무역 특화 지출 통제 인프라**로 재설계·확장해 <strong><code>v1.7</code></strong>까지 만든 오픈소스 프로젝트입니다.

`Kura`에서 출발해 부산항 무역 특화로 방향을 잡은 배경, 버전별 개발 흐름, 그리고 개발 도중 실측과 시행착오로 내린 주요 설계 결정을 정리합니다.

---

## 1. 출발과 방향

### 1.1 원천 프로젝트: `Kura` (`2026.05 – 11`)
부두의 출발점은 2026년 5월 말부터 개인적으로 개발해 온 로컬 AI 지갑 [**Kura (`dinggi5/kura`)**](https://github.com/dinggi5/kura)입니다. 평소 `x402` 결제 표준과 AI 에이전트 자율 결제에 관심이 많아, *"AI가 유료 API를 호출하더라도 개인키는 기기 밖으로 나가지 않고, 사람이 비밀번호와 한도로 승인하는 지갑"*을 Base·Arc(EVM) 환경에서 구현했습니다.

약 6개월간 `v0.1.0`부터 `v0.5.2`까지 15차례 릴리스를 거치며 **MCP 사이드카와 Tauri 데스크톱 앱의 2프로세스 분리, 파일 기반 IPC, Argon2id + AES-256-GCM 로컬 암호화, 건당·일일 한도 통제, Apple Developer ID 공증 배포**의 뼈대를 검증했습니다.

### 1.2 부산항 무역 특화 전환 (`2026.11`)
2026년 11월 공모전을 계기로 개인용 범용 지갑에서 나아가 **해운·물류 현장에 맞춘 솔라나 지출 통제 인프라**로 방향을 넓혔습니다. 부산항 데이터 환경과 국내외 무역결제 실증 사례([`docs/RESEARCH-busan-trade.md`](https://github.com/dinggi5/budu/blob/main/docs/RESEARCH-busan-trade.md))를 조사하며 세 가지를 확인했습니다.

1. **수작업 모니터링과 AI 자동화의 벽**: 한국 수출입 물량의 <strong>99.7%</strong>가 해운으로 오가고 체선·체화료(Demurrage) 부담이 크지만, 중소 해운·물류 실무자는 여전히 Port-MIS·터미널 선석표·선사·해양기상 사이트를 수작업으로 오갑니다. 이를 AI 에이전트로 자동화하려 해도 기관별 연동 공수와 민간 AIS·기상 API의 고가 월구독이 장벽이었습니다.
2. **송금보다 증빙과 내부통제**: 국내외 스테이블코인 무역결제 실증 사례를 보면, 토큰 전송 기술보다 <strong>'어떤 거래가 어떤 예산과 승인 아래 일어났는지 감사·회계·분쟁 대응(SOF 등)으로 잇는 증빙 체계'</strong>가 실제 도입의 병목이었습니다.
3. **백오피스 초소액 데이터 조달**: 거액 무역대금 결제는 외환 제도 정비가 더 필요하지만, AI 에이전트가 입항 판단을 위해 건당 <strong>0.06 USDC(약 85원)</strong>로 가공 브리핑이나 민간 데이터를 사 오는 영역은 기존 카드·PG 수수료로 성립하지 않아 `x402`와 솔라나가 바로 쓰일 수 있었습니다.

### 1.3 범위 정리 (`Kura` → `Budu`)

| 구분 | 내용 |
| :--- | :--- |
| **이어받은&nbsp;구조**<br><sub>Kura&nbsp;·&nbsp;2026.05–11</sub> | 2프로세스 분리(`Tauri` ↔ `MCP`) · 파일 IPC 불변식 · Argon2id/AES-256-GCM 암호화 · 건당/일일 한도 · Apple 공증 배포 경험. 데이터 폴더·번들 ID·식별자는 완전히 분리해 컴파일 가드로 격리했습니다. |
| **전면&nbsp;재구축**<br><sub>Budu&nbsp;·&nbsp;2026.11–12</sub> | EVM(`Base`/`Arc` · `alloy`) 제거 후 **Solana 결제 코어를 바닥부터 재작성**(v0 4명령 직접 직렬화·역파서·시뮬레이션·정산 확정)하고, **기업·무역 기능 전체를 새로 구현**했습니다(부산항 실데이터 게이트웨이·성공 후 정산·수수료 원장, 프로젝트 예산, AI 키·위임장·영수증, 무서버 웹 검증기·`did:web`, 설정 보호, Squads v4 금고, 상시 AI 방어 3종, X25519 기밀 첨부, Windows 지원, 데이터 디렉터리·ERP 전표). |
| **범위&nbsp;제외**<br><sub>초기&nbsp;검토안</sub> | 폐쇄형 자체 데이터 마켓 대신 **개방형 `x402` + 로컬 우선 디렉터리**를, 선적 에스크로 컨트랙트 대신 **지금 즉시 실결제·감사·회계까지 완결되는 백오피스 소액 결제**를 선택했습니다. |

---

## 2. 개발 흐름 (`Kura` → `v1.7`)

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/dinggi5/budu/images/development-journey.svg" width="100%" alt="Kura에서 부두(Budu) v1.7까지의 개발 과정" />
</p>

정식 태그 릴리스(`v1.0.0` → `v1.6.0`)와 최신 `v1.7`(`main`)의 주요 변화입니다. 각 버전 링크에서 당시 릴리스 노트와 배포 파일을 확인할 수 있습니다.

| 버전&nbsp;·&nbsp;날짜 | 핵심 변화 |
| :--- | :--- |
| [**`v1.0.0`**](https://github.com/dinggi5/budu/releases/tag/v1.0.0)<br><sub>2026.11.27</sub> | 최초 공개 — 2프로세스 분리, Solana v0 4명령 직접 직렬화·역파서, 프로젝트 예산, 정산 온체인 확정·만료 환불, USDC·SOL 직접 송금, 2색·4단계 타이포 체계 |
| [**`v1.0.1`**](https://github.com/dinggi5/budu/releases/tag/v1.0.1)&nbsp;–&nbsp;[**`v1.0.3`**](https://github.com/dinggi5/budu/releases/tag/v1.0.3)<br><sub>11.28&nbsp;–&nbsp;11.30</sub> | 네트워크별 한도, 승인 요청 바꿔치기 차단, 보관 파일 체인 확정·환불, Apple Developer ID 서명·공증 배포 스크립트([`release.sh`](https://github.com/dinggi5/budu/blob/main/scripts/release.sh)) 구축 |
| [**`v1.1.0`**](https://github.com/dinggi5/budu/releases/tag/v1.1.0)&nbsp;–&nbsp;[**`v1.1.2`**](https://github.com/dinggi5/budu/releases/tag/v1.1.2)<br><sub>11.30&nbsp;–&nbsp;12.01</sub> | AI 에이전트별 Ed25519 키, Solana Offchain Message v0 서명 AI 예산(위임장), 조달 영수증, Claude Code · Codex · Antigravity 연동 |
| [**`v1.2.0`**](https://github.com/dinggi5/budu/releases/tag/v1.2.0)&nbsp;–&nbsp;[**`v1.2.2`**](https://github.com/dinggi5/budu/releases/tag/v1.2.2)<br><sub>12.01&nbsp;–&nbsp;12.03</sub> | `Cache-Control` 응답 캐시([`saving.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-mcp/src/saving.rs))·절약액 집계, 입항 묶음 브리핑(`0.06 USDC`), 기하 갈매기 아이콘·구 부산기 블루·항만 버밀리온, 다중 계정 관리, `packages/` 구조 개편 |
| [**`v1.3.0`**](https://github.com/dinggi5/budu/releases/tag/v1.3.0)&nbsp;–&nbsp;[**`v1.3.2`**](https://github.com/dinggi5/budu/releases/tag/v1.3.2)<br><sub>12.04&nbsp;–&nbsp;12.05</sub> | 결제 메모 위임장 해시, `did:web` 회사 도메인 증명, 무서버 웹 검증기([`Budu Verify`](https://dinggi5.github.io/budu/)), AI별 내역·캐시 격리, 계정 0 서명 설정 보호([`seal.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/seal.rs) · `wallet.enc` v4 AAD) |
| [**`v1.3.3`**](https://github.com/dinggi5/budu/releases/tag/v1.3.3)&nbsp;–&nbsp;[**`v1.3.5`**](https://github.com/dinggi5/budu/releases/tag/v1.3.5)<br><sub>12.06&nbsp;–&nbsp;12.07</sub> | `budu-shared` 공유 크레이트 정식화, GitHub Actions CI, 기상청·국립해양조사원·해양수산부 실데이터 연동, `budu-port` 메인넷(PayAI), 전면 보안 감사, [`TERMS.md`](https://github.com/dinggi5/budu/blob/main/TERMS.md)·[`PRIVACY.md`](https://github.com/dinggi5/budu/blob/main/PRIVACY.md) |
| [**`v1.4.0`**](https://github.com/dinggi5/budu/releases/tag/v1.4.0)&nbsp;–&nbsp;[**`v1.4.2`**](https://github.com/dinggi5/budu/releases/tag/v1.4.2)<br><sub>12.07&nbsp;–&nbsp;12.08</sub> | Squads v4 온체인 비즈니스 금고([`vault/protocol.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/vault/protocol.rs)), 위임장 헤더 최소 공개, 상시 방어 3종(연타·주소 고정 / 유사 주소 [`similar.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/similar.rs) / 외부 출처 추적 [`taint.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-mcp/src/taint.rs)), 거래처 주소록·빈 토큰 계정 회수·표시 통화 |
| [**`v1.5.0`**](https://github.com/dinggi5/budu/releases/tag/v1.5.0)&nbsp;–&nbsp;[**`v1.5.1`**](https://github.com/dinggi5/budu/releases/tag/v1.5.1)<br><sub>12.08</sub> | Windows 정식 지원·CI 매트릭스·NSIS 설치본 자동 빌드, Windows 코드 서명 정책 수립, 보유 SPL·Token-2022(PYUSD·USDG) fail-closed 송금, Ed25519 서명 검증 앱 내 자동 업데이트([`updater.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/updater.rs)) |
| [**`v1.5.2`**](https://github.com/dinggi5/budu/releases/tag/v1.5.2)&nbsp;–&nbsp;[**`v1.5.3`**](https://github.com/dinggi5/budu/releases/tag/v1.5.3)<br><sub>12.08</sub> | 서명 전 동일 슬롯 시뮬레이션([`simulate.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/simulate.rs)), 성공 후 정산(`Pay-on-Success`), 원천 메타 영수증(`source_hash` · `verify_url`), X25519·SHA-256 기밀 첨부([`biz_memo.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-shared/src/biz_memo.rs)) 및 검증기 9항목 복호화, **Solana Mainnet x402 실결제 및 Squads v4 금고 실충전 완료** |
| [**`v1.6.0`**](https://github.com/dinggi5/budu/releases/tag/v1.6.0)<br><sub>12.08</sub> | `budu-port` x402 수수료(10%) 원장·공급사 정산([`ledger.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/ledger.mjs)), 무역·항만 데이터 디렉터리([`directory.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/directory.rs)), 선박·항차·`B/L` 무역 경비 정산서 및 더존·QuickBooks·CargoWise ERP 전표([`receipt/erp.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/receipt/erp.rs)), 4개 아코디언 도움말, 기술·보안 위키 구축 |
| [**`v1.7`**](https://github.com/dinggi5/budu/commits/main)<br><sub>12.08&nbsp;·&nbsp;main</sub> | `budu-port` Cloud Run 상시 HTTPS 대응 · 공공 원본 3종(`/wave`·`/tide`·`/congestion`) 무료 분리 및 가공 입항·체선 리스크 브리핑(`/busan-arrival-brief`), GitHub Pages 체험 웹 자동 배포, `Antigravity` 우선 노출 및 메인넷/데브넷 UI 강화 |

---

## 3. 주요 설계 결정과 해결한 문제

개발 도중 실제 네트워크·바이너리·공공 API를 직접 시험하면서 확인한 문제와 해결 과정입니다.

### 3.1 Solana v0 4명령 직접 직렬화와 결제 순서
- **문제**: 초기에 범용 솔라나 SDK 크레이트 조합을 검토했을 때 의존성 버전 충돌과 바이너리 비대화 문제가 있었고, 외부에서 받은 트랜잭션 바이트에 그대로 서명(블라인드 서명)하는 구조로는 `Approve`나 `SetAuthority` 주입 위험을 원천 차단하기 어려웠습니다.
- **해결**: [`src-tauri/src/svm_x402.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/svm_x402.rs)가 허용된 4개 명령(`ComputeBudget`×2 · `SPL TransferChecked` · `SPL Memo`)만 직접 직렬화하고, 독립 역파서(`verify_message`)로 다시 분해해 승인 조건과 1비트라도 어긋나면 서명을 차단하도록 설계했습니다. 공식 `@x402/svm` 클라이언트가 생성한 골든 벡터와 서명까지 바이트 단위 100% 일치를 자동 테스트로 고정했습니다.
- **결제 순서**: 402 응답 시점에 트랜잭션을 미리 조립하면 사람이 승인 창에서 검토하는 사이 솔라나 블록해시(약 60~90초)가 만료됩니다. 이를 막기 위해 **«승인 → 블록해시 조회 → 조립 → 자체 검증 → 시뮬레이션 → 서명»** 순서를 코어 불변식으로 고정했습니다.

### 3.2 페이실리테이터 실측과 Squads v4 2단계 금고
- **문제**: 처음에는 Squads v4 멀티시그 금고에서 바로 x402 결제를 보내는 방식을 검토했으나, 실제 메인넷 기본 페이실리테이터(`/supported`)를 조회해 보니 스마트 월렛 CPI 송금(`smartWalletSupported`)을 지원하지 않고 최상위 `TransferChecked`만 허용했습니다.
- **해결**: 메인넷 호환성과 온체인 자금 격리를 함께 만족시키기 위해 **«회사 본체 자금은 Squads v4 온체인 Vault PDA에 격리 → 부두 운영 지갑에는 멀티시그 권한 없이 `SpendingLimit`만 부여해 필요액만 충전 → 표준 Path 1 x402 결제»** 구조로 전환했습니다([Squads v4 설계 상세](Squads-v4-Vault)).

### 3.3 Rust `async` 215 KB 스택 오버플로 해결
- **문제**: 단위 테스트를 모두 통과한 뒤 첫 실물 GUI 승인 테스트를 돌리자, 비밀번호 승인 직후 앱이 크래시(`tokio` 워커 스레드 스택 오버플로)했습니다. `size_of_val`로 실측해 보니 `with_pinned_chain`과 `with_pinned_account` 래퍼가 중첩된 `async fn` 상태 머신을 통째로 품으며 층마다 4배씩 부풀어 승인 future 하나가 <strong>215,344 바이트(약 215 KB)</strong>에 달해 있었습니다.
- **해결**: 두 래퍼를 `Box::pin` 기반으로 전환해 future 크기를 <strong>544 바이트(99.7% 축소)</strong>로 줄였고, 같은 문제가 재발하지 않도록 주요 비동기 경로가 **16 KB를 넘으면 CI가 실패하는 회귀 테스트**([`src-tauri/src/ipc/future_size_guard.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/ipc/future_size_guard.rs))를 추가했습니다.

### 3.4 공공 API 실데이터 예외와 성공 후 정산 (`Pay-on-Success`)
- **문제**: 기상청·국립해양조사원·해양수산부 공공 API를 연동하자 관측 결측치(`-99`), 줄 끝 쉼표·등호, 지점명 공백으로 인한 열 밀림, ETag `304` 빈 본문 응답, 업스트림 타임아웃 등 명세서에 적히지 않은 예외가 드러났습니다. 업스트림이 실패했는데도 USDC가 먼저 정산되면 안 되었습니다.
- **해결**: `budu-port`에 [`pay-on-success.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/pay-on-success.mjs)를 도입해 `x402` 사전 `verify`만 통과시킨 뒤 **9.5초 단조 시계 마감** 안에 HTTP 2xx · 명시적 에러 필드 부재 · 경로별 필수 스키마를 통과한 경우에만 `facilitator.settle()`을 호출하도록 바꿨습니다. 동시에 수신 원문 바이트의 SHA-256(`source_hash`)과 1클릭 `verify_url`을 싣는 [`meta-receipt.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/meta-receipt.mjs)를 결합했습니다.

### 3.5 네트워크 · 암호 · OS 실측 보완
- **솔라나 계정 렌트 동적 조회**: 라이브 시뮬레이션에서 실제 새 토큰 계좌 렌트(`1,488,440 lamports`)가 과거 고정 상수(`2,039,280`)와 달라진 것을 확인하고, 매 송금 시 `getMinimumBalanceForRentExemption`을 실시간 조회하되 실패 시에만 보수적 상한으로 폴백하도록 수정했습니다.
- **동일 슬롯 시뮬레이션 대조**: `getMultipleAccounts`(전)와 `simulateTransaction`(후)의 슬롯이 다르면 다른 트랜잭션의 입출금이 섞일 수 있어 `pre_slot == post_slot` 일치 시에만 통과(최대 3회 재시도, 불일치 시 fail-closed)하도록 강화했습니다.
- **네이티브 WebCrypto `X25519` 전환**: 초기 브라우저 복호화 프로토타입의 `BigInt` 구현이 비밀키 비트 분기에 따른 타이밍 노출 우려가 있어, RFC 8410 PKCS#8 래퍼 + 상수 시간 네이티브 `crypto.subtle.deriveBits({ name: "X25519" })`([`docs/biz.js`](https://github.com/dinggi5/budu/blob/main/docs/biz.js))로 교체하고 Rust↔JS 결정적 벡터 바이트 일치를 검증했습니다.
- **Windows PowerShell 5.1 인용과 Job Object**: Windows CI 실측에서 PowerShell 5.1의 `NeedQuotes`가 공백과 따옴표가 섞인 JSON 인자를 이중 분할하는 문제를 발견해 JSON 내부 공백을 `\u0020`으로 정규화했고, 타임아웃 시 손자 프로세스까지 종료하도록 Win32 Job Object RAII 래퍼를 적용했습니다.

### 3.6 디자인과 용어 정리
- 초기 버전에서 16종에 달하던 글자 크기와 여러 강조 색상을 **회색 계열 + 구 부산기 블루(`#004B95`, 버튼 대비 `8.6:1` AAA) + 항만 버밀리온(`#C43326`)** 2색 토큰과 <strong>4단계 타이포그래피(<code>12 / 14 / 18 / hero</code>)</strong>로 압축하고, [`scripts/check.mjs`](https://github.com/dinggi5/budu/blob/main/scripts/check.mjs) 1단계 정적 검사로 임의 색상·픽셀 크기 유입을 차단했습니다.
- 초기 메뉴바 팝오버 중심 구조에서 **큰 창 기본 + 선택적 메뉴바 팝오버**로 중심을 옮겼고, 목록 행 사이의 불필요한 구분선을 걷어내 여백과 면으로 정보를 구분했습니다.
- 지어낸 용어를 쓰지 않고 **«설정 보호»**, **«AI 예산»**, <strong>«화이트리스트»</strong>처럼 바로 이해되는 표현으로 통일했습니다. 사용자가 매번 조작할 필요 없는 내부 안전장치는 평소 화면에서 숨기고, 이상이 생겼을 때만 팝업으로 알립니다.

---

## 4. 관련 문서

- **아키텍처 · 보안**: [**시스템 아키텍처 & 신뢰 경계**](Architecture) · [**보안 모델 · 다층 방어 · 한계**](Security-Model) · [**공격 시나리오 테스트 (B01–B19)**](Security-Test-Matrix)
- **실증 · 검증**: [**Mainnet · Devnet 온체인 실행 기록**](Onchain-Proofs) · [**부두 웹 검증기 (`Budu Verify`)**](https://dinggi5.github.io/budu/) · [**웹에서 앱 체험하기**](https://dinggi5.github.io/budu/demo/)
- **다음 계획**: [**로드맵 및 확장 전략 (`v1.7` · `Phase 2`)**](Roadmap)

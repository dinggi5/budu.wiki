# 시스템 아키텍처 & 신뢰 경계

부두는 <strong>판매자·네트워크와 맞닿는 프로세스(<code>budu-mcp</code>)</strong>와 <strong>개인키를 보관하고 서명하는 프로세스(<code>Budu.app</code>)</strong>를 운영체제 수준에서 분리합니다. AI 에이전트(Antigravity, Claude Code, Codex 등)는 `budu-mcp`를 통해서만 유료 API를 호출하며, 개인키나 지갑 비밀번호는 `Budu.app` 밖으로 절대 나가지 않습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/dinggi5/budu/main/.github/readme/architecture.svg" width="100%" alt="부두 시스템 아키텍처" />
</p>

---

## 1. 세 프로세스와 신뢰 경계

```text
 AI 에이전트 ──stdio MCP──▶ budu-mcp (Rust)          ~/.budu/ (파일 IPC)        Budu.app (Tauri: Rust + React)
                           · HTTP · 402 파싱·재요청  ──payment_request.json──▶  · 키 파생·암호화 보관·서명
                           · 키 없음, 비번 없음      ◀──payment_result.json───  · 한도·위임장·설정 보호(seal)
                           · 응답 캐시 · 출처 추적   ──x402_settlements──────▶  · 시뮬레이션 · 승인 창 · 정산 확정
                                                    ◀──app_alive.json────────  · Squads v4 온체인 금고 충전
```

| 프로세스 | 위치 | 맡는 일 | 구조적으로 못 하는 일 |
| :--- | :--- | :--- | :--- |
| **GUI 지갑 (`Budu.app`)** | [`src-tauri/`](https://github.com/dinggi5/budu/tree/main/src-tauri) + [`src/`](https://github.com/dinggi5/budu/tree/main/src) | 키 파생·암호화 저장, 설정 보호(`seal`), 한도·위임장 판정, 서명 전 시뮬레이션, v0 트랜잭션 조립·자체 검증·서명, 승인 창, 내역·정산 확정, Squads v4 금고 관리 | x402 판매자에게 직접 HTTP 요청을 보내지 않습니다 |
| **MCP 사이드카 (`budu-mcp`)** | [`packages/budu-mcp/`](https://github.com/dinggi5/budu/tree/main/packages/budu-mcp) | AI와 stdio MCP 통신, 판매자 HTTPS 요청, 402 조건 닫힌 선택, 응답 캐시, 리다이렉트 가드, 외부 응답 출처 추적(`taint`), 조달 영수증 서명 | 지갑 개인키·비밀번호를 본 적이 없으며, 한도·잠금을 우회할 수 없습니다 |
| **데이터 게이트웨이 (`budu-port`)** | [`packages/budu-port/`](https://github.com/dinggi5/budu/tree/main/packages/budu-port) | Cloud Run 상시 HTTPS 운영 · 공공 원본 3종(기상청 파고 · 국립해양조사원 조석 · 해양수산부 혼잡) 무료 제공, 가공 입항·체선 브리핑(`0.06 USDC`) x402 판매, Pay-on-Success, 메타 영수증·수수료 원장 | 사용자 지갑·로컬 파일에 접근하지 않습니다 |

두 Rust 프로세스(`src-tauri`, `budu-mcp`)는 공유 크레이트 [`packages/budu-shared/`](https://github.com/dinggi5/budu/tree/main/packages/budu-shared)를 path 의존성으로 함께 사용합니다. `~/.budu` 파일 규격(`policy`), 에이전트 키·위임장·원천 증빙 형식(`agent_shared`), 기밀 메모 암호화(`biz_memo`), 솔라나 주소·RPC·시뮬레이션(`solana`), OS별 원자적 저장 규칙(`platform`)을 단일 정본으로 유지해 두 프로세스가 체인·계정·형식을 다르게 해석하는 사고를 차단합니다.

### 파일 기반 IPC(`~/.budu/`) 선택 이유
- GUI 앱과 MCP 사이드카가 서로 다른 시점에 재시작·종료되더라도 요청·결제 시도 상태가 유실되지 않습니다.
- 경합과 타임아웃은 **순서 불변식**으로 닫습니다: 결제 시도 기록(`approvals/<id>.json`)에 대해 **GUI는 기록을 먼저 쓴 뒤 요청 파일을 확인**하고, **MCP는 시간 초과 시 요청 파일을 먼저 지운 뒤 시도 기록을 읽습니다**.
- 요청 파일(`payment_request.json`)은 **누구나 변조할 수 있다고 가정**하므로, GUI가 체인·계정·금액·수취 주소·에이전트 Ed25519 서명·위임장·한도·상시 위험 장치를 처음부터 전부 재대조합니다.

---

## 2. 결제 한 건의 전체 수명주기

핵심 원칙은 <strong>«승인 → 블록해시 조회 → 조립 → 자체 검증 → 시뮬레이션 → 서명»</strong>입니다. 402 응답을 받자마자 트랜잭션을 조립하면 사람이 승인 창에서 확인하는 사이 솔라나 블록해시(약 60~90초)가 만료되기 때문입니다.

```mermaid
sequenceDiagram
    participant A as AI 에이전트
    participant M as budu-mcp (키 없음)
    participant F as ~/.budu (파일 IPC)
    participant G as Budu.app (GUI · 키 보관)
    participant S as 판매자 + 페이실리테이터
    participant C as Solana RPC

    A->>M: x402_fetch(url, memo, biz_meta, job)
    M->>M: 응답 캐시 확인 (Cache-Control max-age 안이면 0원 반환)
    M->>S: GET url (HTTPS 강제 · 리다이렉트 추적)
    S-->>M: 402 Payment Required (PAYMENT-REQUIRED)
    M->>M: Solana USDC exact 조건만 닫힌 선택 + 출처 오염(taint) 검사
    M->>F: payment_request.json (에이전트 Ed25519 서명 포함)
    G->>F: 감시 스레드 / 폴링 (ipc/watchdog.rs)
    G->>G: 창 전 사전 검사 — 한도·위임장 밖이면 창 없이 거절
    alt 자율 한도 또는 프로젝트 예산 안 (위험 감지 없음 · 설정 무결)
        G->>G: 메모리 키로 자동 승인 (session/mod.rs / job/mod.rs)
    else 사람 승인 필요
        G->>C: 승인 창용 사전 simulateTransaction 미리보기
        G->>G: 승인 시트 표시 — 잔액 변화·위험 경고 확인 후 비밀번호 승인
    end
    G->>G: TOCTOU 재대조 → 잠금 확인 → 한도 선예약 (x402/mod.rs)
    G->>C: getLatestBlockhash
    G->>G: v0 4명령 조립 → 독립 역파서 자체 검증 → simulateTransaction 잔액 검증
    G->>G: 부분 서명(signatures[1]) 생성
    G->>F: 내역 "signed" 선기록 → payment_result.json
    M->>S: 같은 요청 + PAYMENT-SIGNATURE (리다이렉트 전면 금지)
    S->>S: Pay-on-Success 검증 (budu-port: 원천 API 스키마·9.5초 마감 확인)
    S->>C: 수수료 서명(signatures[0]) 더해 온체인 정산 제출
    S-->>M: 200 OK + PAYMENT-RESPONSE + meta_receipt + 본문
    M->>F: x402_settlements (delivered · source_evidence · 에이전트 영수증)
    M-->>A: 본문 + verify_url (또는 «돈이 나갔을 수 있음» 경고)
    G->>C: signatures[1] 기준 온체인 확정 확인 (confirm/mod.rs)
    G->>G: settled / reverted / expired 판정 — 미정산 확정 시 1회 환불
```

---

## 3. 코드베이스 구조와 기술 스택

### 기술 스택

| 계층 | 기술 | 역할 |
| :--- | :--- | :--- |
| **데스크톱 앱 코어** | Tauri 2 · Rust (`src-tauri/`) | 암호화 키 저장, 한도·위임장·설정 보호, 트랜잭션 직렬화·검증·시뮬레이션·서명, Squads v4 금고, 자동 업데이트 |
| **UI 프런트엔드** | React 19 · TypeScript · Tailwind CSS 4 · Vite (`src/`) | 표시와 입력 전용(금액·상태 판정은 `src/lib/ledger.ts` 단일화) |
| **MCP 서버** | Rust · `rmcp` stdio (`packages/budu-mcp/`) | Antigravity · Claude Code · Codex 연동, 402 해석, 캐시, 리다이렉트·출처 오염 가드 |
| **공유 크레이트** | Rust (`packages/budu-shared/`) | `~/.budu` 파일 규격, 에이전트 서명·원천 증빙, X25519 기밀 메모, 솔라나 RPC·시뮬레이션 |
| **데이터 게이트웨이** | Node.js · Express 5 · `@x402/express` (`packages/budu-port/`) | 부산항 실데이터(기상청·국립해양조사원·해양수산부), Pay-on-Success, 메타 영수증 |
| **무서버 웹 검증기** | Vanilla ES Modules · WebCrypto Ed25519/X25519 (`docs/`) | GitHub Pages 정적 배포, CSP `script-src 'self'`, 브라우저 직접 RPC·도메인 검증 및 로컬 복호화 |

### 디렉터리 및 핵심 모듈 지도

```text
budu/
├── src/                        React UI (표시·입력 전용)
│   ├── screens/                WalletScreen, ConnectScreen, SettingsScreen 등
│   ├── components/             PaymentApprovalModal, SimilarAddressAlert 등
│   └── lib/ledger.ts           금액·상태 판정 단일화
├── src-tauri/src/              Tauri Rust 코어 (macOS · Windows)
│   ├── svm_x402/               솔라나 v0 4명령 손 직렬화 · 독립 역파서 · 골든 벡터 검증
│   ├── x402/                   결제 정책 오케스트레이션(재대조→한도 선예약→시뮬레이션→서명)
│   ├── simulate/               서명 전 simulateTransaction 잔액 변화 판정(fail-closed)
│   ├── seal.rs, seal_store/    계정 0 서명 설정 보호(seal.json) · 변조 감지 팝업
│   ├── limits/, job/, session/ 건당·일일 한도, 프로젝트 예산, 자율 결제 세션(zeroize)
│   ├── history/, ipc/          감사 내역, 상시 가드(연타·주소 고정), 요청 중재·감시 스레드
│   ├── similar/                유사 주소(Address Poisoning) 코퍼스 대조
│   ├── agents/, identity.rs    에이전트 키 등록부, 위임장 서명·검증, did:web 회사 신원
│   ├── biz_privacy.rs          기밀 첨부 모드(SHA-256 / X25519) 설정 관리
│   ├── vault/                  Squads v4 PDA · Borsh 직렬화 · SpendingLimit 충전
│   ├── send/, reclaim/         직접 송금(SOL · SPL · Token-2022) · 빈 토큰 계정 회수
│   ├── keys.rs, wallet/        BIP-39 → SLIP-0010 Ed25519, Argon2id + AES-256-GCM (v4 AAD)
│   ├── connect/                Antigravity · Claude Code · Codex 자동 연결 (macOS/Windows)
│   ├── updater.rs              Ed25519 서명 검증 자동 업데이트 · FINANCE_GATE 상호 배제
│   └── confirm/                온체인 정산 확정(finalized 기준) 및 미정산 환불
├── packages/
│   ├── budu-shared/src/        policy(파일 규격) · agent_shared(서명/원천증빙) · biz_memo(X25519) · solana(RPC/시뮬)
│   ├── budu-mcp/src/           flow(402·리다이렉트) · payment(IPC) · saving(캐시) · taint(출처 추적) · server(MCP)
│   └── budu-port/              부산항 x402 게이트웨이 · lib/(pay-on-success · meta-receipt · ledger) · tests/ · golden.mjs
└── docs/                       웹 검증기(index.html · verifier/) · 체험 데모 · 정책/증명 문서
```

---

## 4. 직접 구현과 라이브러리 역할 분담

| 구분 | 구성 요소 | 선택 이유 |
| :--- | :--- | :--- |
| **직접 구현** | 솔라나 v0 메시지·명령 직렬화, SLIP-0010, compact-u16, 계정 정렬, Squads v4 PDA·Borsh 직렬화 | Anza(Solana) 크레이트 생태계의 버전 충돌을 피하고 빌드·감사 표면적을 최소화하기 위함입니다. 대신 `packages/budu-port/golden.mjs`가 공식 `@x402/svm`으로 생성한 골든 벡터(`svm_x402_golden.json`)와 **1바이트도 다르지 않음**을 CI 테스트로 고정합니다. |
| **직접 구현** | 솔라나 JSON-RPC (`reqwest`) | 사용하는 RPC 메서드가 소수이며, 제네시스 해시 확인·`simulateTransaction` raw base64 파싱·에러 URL 마스킹을 정밀하게 통제할 수 있습니다. |
| **검증된 라이브러리** | `ed25519-dalek`, `curve25519-dalek`, `argon2`, `aes-gcm`, `hmac`, `sha2`, `bip39`, `zeroize`, `rmcp`, Tauri 2 | 암호 기본 연산과 플랫폼 런타임은 검증된 표준 크레이트에 맡깁니다. |

---

## 5. 로컬 데이터 구조 (`~/.budu/`)

데브넷은 접미사 없이, 메인넷은 `-101` 접미를, 2번 계정부터는 `-a<n>` 접미를 붙여 연습 기록과 실제 자금 장부가 섞이지 않도록 파일 이름 단계부터 분리합니다(`budu-shared/src/policy.rs`). 모든 핵심 파일은 임시 파일 기록 + `fsync` + 원자적 교체로 손상을 방지합니다.

| 파일 / 디렉터리 | 쓰는 쪽 → 읽는 쪽 | 내용 |
| :--- | :--- | :--- |
| `wallet.enc` | GUI → (메타만 MCP) | Argon2id + AES-256-GCM 암호화 시드(`v4` AAD 보호 표식 포함) + 평문 계정 공개 주소 목록 |
| `seal.json` | GUI | 설정 보호 서명본 — 한도·자율 결제·화이트리스트·에이전트 등록부를 계정 0 키로 서명한 오프체인 메시지 |
| `settings.json` | GUI → MCP | 선택 체인(`chain_id`), 체인별 한도, 사용자 RPC, 언어, 비즈니스 모드, 기밀 첨부 모드(`biz_privacy` — 공개키만 저장) |
| `payment_request.json` / `payment_result.json` | MCP ↔ GUI | 단일 결제 요청(에이전트 Ed25519 서명 포함) 및 서명 결과 |
| `approvals/<id>.json` | GUI → MCP | 결제 시도 기록(`sending` → `done`/`failed`/`handed`) — 타임아웃 경합 차단용 |
| `app_alive.json` / `mcp_alive.json` | 상호 | 하트비트(앱 미실행 시 MCP가 즉시 안내) |
| `history[-<체인>][-a<계정>].json` | GUI → MCP | 결제 감사 로그 및 영수증(넘친 기록은 `.archive.jsonl` 보관) |
| `sol_sends[-<체인>][-a<계정>].json` | GUI | 직접 송금(SOL · USDC · SPL · Token-2022) 기록 — AI 결제 한도와 분리 |
| `x402_settlements[-<체인>].json` | MCP → GUI | 판매자 정산 TX, 본문 전달 여부(`delivered`), 조달 영수증, 원천 API 증빙 |
| `spend` · `trusted` · `job_names` `[-<체인>].json` | GUI | 당일 사용액 장부 · 자동 승인 화이트리스트(`seal` 대상) · 프로젝트 별명 |
| `contacts[-<체인>].json` | GUI | 거래처 주소록(별칭·회사 이름표만 보관 — 자동 승인 권한은 `trusted`에만 존재) |
| `directory_partners.json` | GUI | 사용자가 가져온 외부 무역·항만 파트너 디렉터리(JSON v1 · 최대 100곳 · 1 MiB) |
| `job_meta[-<체인>].json` | GUI | 프로젝트별 무역 참조 정보(선박·항차·B/L 번호·프로젝트 코드) — 정산서·ERP 전표 결합 |
| `tokens[-<체인>].json` | GUI | 사용자 지정 SPL / Token-2022 토큰 목록 |
| `vault[-<체인>].json` · `vault_topups` | GUI | 연결된 Squads v4 금고 정보 및 충전 이력 |
| `lock.json` | GUI | 긴급 잠금 상태 및 잠금 세대 |
| `agents.json` · `agents/<이름>.key` | GUI → MCP | 에이전트 공개키 등록부(`seal` 대상) · 에이전트 개인키(`0600`, 요청마다 재확인) |
| `mandates[-<체인>].jsonl` | GUI | 지갑 키로 서명한 AI 예산(위임장) 추가 전용 로그 |
| `cache/<sha256>.json` · `savings[-<체인>].jsonl` | MCP → GUI | 신선도(`Cache-Control`) 응답 캐시 및 중복 결제 절약 기록 |
| `taint/` | MCP (파일 잠금) | 최근 16건·15분 외부 응답 교차 출처 URL·주소 오염 추적 저장소 |

---

## 6. 현재 지원 범위 및 구조적 제약

- **결제 규격**: `x402` V2 · Solana · USDC `exact` 단일 규격을 지원합니다(직접 송금은 SOL · SPL · Token-2022 토큰 지원).
- **동시성**: 한 번에 결제 승인 한 건, 열린 프로젝트 예산 한 건으로 직렬화해 혼선과 TOCTOU를 줄입니다.
- **운영체제**: macOS(Apple Silicon · Developer ID 서명·공증)와 Windows(x64 · NSIS 설치본, 코드 서명 심사 대기 중)를 지원합니다.
- **정산 확인 범위**: `confirm/mod.rs`는 현재 활성 체인의 본 파일과 최근 7일 이내 보관 파일 기록을 폴링합니다. 비활성 체인 기록은 해당 체인으로 전환할 때 확정 판정을 완료합니다(보수적 처리 — 미확정 거래를 실패·환불로 오판하지 않음).

보안 위협 모델과 남아 있는 한계의 세부 사항은 [**보안 모델 · 다층 방어 · 한계**](Security-Model)를 참고하세요.

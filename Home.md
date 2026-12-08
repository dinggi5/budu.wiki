# 부두(Budu) 기술 · 보안 위키

<strong>부두(Budu)</strong>는 부산항 해운·물류 업무를 수행하는 AI 에이전트를 위한 **비수탁 솔라나(Solana) 지출 통제 지갑**과 **x402 데이터 게이트웨이(`budu-port`)** 프로젝트입니다.

AI 에이전트가 `x402` 표준으로 유료 데이터를 직접 구매하되, **개인키는 사용자 기기 밖으로 나가지 않고, AI나 로컬 설정 파일이 외부에서 조작되더라도 승인·한도·금고 상한을 넘을 수 없도록** 설계했습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/dinggi5/budu/main/.github/readme/architecture.svg" width="100%" alt="부두 시스템 아키텍처" />
</p>

---

## 대상별 읽기 안내

| 대상 | 추천 순서 |
| :--- | :--- |
| **처음&nbsp;보는&nbsp;분&nbsp;·&nbsp;심사위원** | [개발 과정 (구상 → 실현)](Development-Journey) → [보안 모델 · 다층 방어 · 한계](Security-Model) → [Mainnet · Devnet 온체인 실행 기록](Onchain-Proofs) |
| **보안&nbsp;검토자&nbsp;·&nbsp;감사&nbsp;담당자** | [보안 모델 · 다층 방어 · 한계](Security-Model) → [공격 시나리오 테스트 (B01–B19)](Security-Test-Matrix) → [위임장 · 원천 증빙 · X25519 · 웹 검증기](Identity-Verification-and-Privacy) |
| **기업&nbsp;도입&nbsp;담당자** | [Squads v4 온체인 금고](Squads-v4-Vault) → [로드맵 및 확장 전략](Roadmap) → [부두 웹 검증기 직접 열기](https://dinggi5.github.io/budu/) |
| **개발자&nbsp;·&nbsp;기여자** | [시스템 아키텍처 & 신뢰 경계](Architecture) → [x402 결제 · 시뮬레이션 · 정산](x402-Payment-and-Settlement) → [개발 · CI 검증 · 배포 및 서명](Build-and-Release) |

---

## 문서 목차

### 개발 과정
- [**개발 과정 (구상 → 실현)**](Development-Journey) — 2026년 5월 `x402` 로컬 지갑(`Kura`)에서 부산항 무역 특화 솔라나 인프라(`Budu`)까지의 흐름, 주요 설계 결정 및 릴리스 이력

### 아키텍처 & 프로토콜
- [**시스템 아키텍처 & 신뢰 경계**](Architecture) — 3개 프로세스 분리(`Budu.app` · `budu-mcp` · `budu-port`), 결제 수명주기 시퀀스, 코드베이스 모듈 지도, `~/.budu/` 파일 명세
- [**x402 결제 · 시뮬레이션 · 정산**](x402-Payment-and-Settlement) — Solana v0 메시지 4명령 손 직렬화, 서명 전 `simulateTransaction` 잔액 변화 대조, 성공 후 정산(Pay-on-Success), 응답 캐시, 온체인 정산 확정 규칙
- [**Squads v4 온체인 금고**](Squads-v4-Vault) — 페이실리테이터 실측에 따른 «금고 → 운영 지갑 충전» 설계, Vault PDA / `SpendingLimit` Borsh 직렬화 및 역파서 검증

### 보안 & 검증
- [**보안 모델 · 다층 방어 · 한계**](Security-Model) — 주체별 위협 모델, 설정 보호(`seal.rs` · `wallet.enc` v4 AAD), 상시 안전장치(연타 차단 · 주소 고정 · 유사 주소 경고 · 외부 응답 출처 추적), 남아 있는 8가지 한계
- [**공격 시나리오 테스트 (B01–B19)**](Security-Test-Matrix) — 공격 경로별 기대 결과 · 구현 코드 · 자동 테스트 매핑 및 CI 562건 재현 방법

### 신원 · 감사 · 프라이버시
- [**위임장 · 원천 증빙 · X25519 · 웹 검증기**](Identity-Verification-and-Privacy) — 에이전트 Ed25519 키, Solana Offchain Message v0 위임장·조달 영수증, 원천 API `source_hash`·`verify_url`, 기밀 데이터 솔트 SHA-256 / X25519 암호화 첨부, 무서버 웹 검증기(`Budu Verify`) 9항목 및 `did:web` 회사 도메인 증명

### 실증 · 운영 · 로드맵
- [**Mainnet · Devnet 온체인 실행 기록**](Onchain-Proofs) — 실제 Solana Mainnet x402 결제 TX, Mainnet Squads v4 금고 생성·`SpendingLimit` 등록·실충전 TX, 1클릭 웹 검증 링크 및 `curl` 재현 명령
- [**개발 · CI 검증 · 배포 및 서명**](Build-and-Release) — `npm run check` 파이프라인, macOS Apple Developer ID 서명·공증, Windows NSIS 빌드·코드 서명 정책, 앱 내 자동 업데이트, `budu-port` Cloud Run / Docker 배포
- [**로드맵 및 확장 전략**](Roadmap) — 해운(`KRPUS`) → 해외 항만·인천공항(`KRICN`)·관세·IoT 확장 근거, `Phase 2` 4대 축 및 수익 모델

---

## 핵심 지표 (`v1.7` 기준)

| 항목 | 현황 |
| :--- | :--- |
| **지원&nbsp;플랫폼** | macOS (Apple Silicon · Developer ID 서명 및 Apple 공증 완료) · Windows (x64 · NSIS 설치본, SignPath 코드 서명 심사 대기 중) |
| **결제&nbsp;표준** | `x402` V2 · Solana `exact` · USDC (SPL Token) · SOL/SPL/Token-2022 직접 송금 |
| **부산항&nbsp;게이트웨이** | Cloud Run 상시 HTTPS 운영 · 공공 원본 3종 무료 분리(`0 USDC`) 및 가공 입항·체선 브리핑(`0.06 USDC`) · 수수료(10%) 원장 및 공급사 정산 |
| **자동화&nbsp;검사** | 오프라인 CI 자동 테스트 **562건 통과** (macOS · Windows 러너 매 커밋 검증) |
| **무역&nbsp;·&nbsp;기업&nbsp;기능** | 무역·항만 데이터 디렉터리 · 선박/항차/B/L 기반 ERP 전표(더존·QuickBooks·CargoWise) 및 인쇄용 HTML 정산서 |
| **웹&nbsp;검증기** | 무서버 정적 페이지 ([`dinggi5.github.io/budu`](https://dinggi5.github.io/budu/)) · 9항목 판정 · Rust 정답 벡터 교차 테스트 23건 통과 |
| **라이선스** | [MIT License](https://github.com/dinggi5/budu/blob/main/LICENSE) |

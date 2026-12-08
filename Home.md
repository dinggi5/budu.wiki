# 부두(Budu) 공식 위키

[**부두(Budu)**](https://github.com/dinggi5/budu)의 사업 전략, 개발 과정, 시스템 구조, 보안 검증, 배포 가이드를 범주별로 정리한 공식 문서 허브입니다.  
제품 한눈에 보기와 화면 미리보기는 [**저장소 README**](https://github.com/dinggi5/budu#readme)에서 먼저 확인하실 수 있습니다.

---

## 문서 안내

### 개요 · 사업 · 실증
- [**로드맵 및 사업 전략**](Roadmap) — 해운·물류 시장 근거, 4축 수익 모델(공공 무료 · 가공 데이터 차등 과금 · 민간 API 중개 · B2B), `Phase 2` 해외 항만·항공화물 확장 계획
- [**개발 과정 (구상 → 실현)**](Development-Journey) — 초기 로컬 지갑(`Kura`)에서 부산항 실무용 솔라나 지갑(`Budu`)까지의 흐름, 주요 설계 결정 및 릴리스 이력
- [**Mainnet · Devnet 온체인 실행 기록**](Onchain-Proofs) — 실제 Solana Mainnet `x402` 실결제 · Mainnet Squads v4 금고 실충전 기록, 1클릭 웹 검증 링크 및 `curl` 재현 방법

### 시스템 구조 · 결제
- [**시스템 아키텍처 & 신뢰 경계**](Architecture) — 지갑(`Budu.app`) · 중계(`budu-mcp`) · 게이트웨이(`budu-port`) 분리 구조, 결제 수명주기, 모듈 지도 및 `~/.budu/` 파일 명세
- [**x402 결제 · 시뮬레이션 · 정산**](x402-Payment-and-Settlement) — Solana v0 4명령 직접 조립, 서명 전 `simulateTransaction` 잔액 대조, 성공 후 정산(`Pay-on-Success`), 응답 캐시 및 온체인 확정 규칙
- [**Squads v4 온체인 금고**](Squads-v4-Vault) — 회사 본체 자금 격리 및 온체인 지출 한도(`SpendingLimit`) 충전 설계, PDA · Borsh 직렬화 및 역파서 검증

### 보안 · 감사 · 검증
- [**보안 모델 · 다층 방어 · 한계**](Security-Model) — 주체별 위협 모델, 설정 변조 보호(`seal.rs` · `wallet.enc` v4 AAD), 상시 안전장치, 현재 남아 있는 한계 공개
- [**공격 시나리오 19종 검증 (B01–B19)**](Security-Test-Matrix) — 19가지 공격 경로별 차단 구조, 구현 코드 매핑 및 자동 테스트 562건 재현 방법
- [**위임장 · 기밀 암호화 · 웹 검증기**](Identity-Verification-and-Privacy) — AI 예산 위임장, 원천 데이터 영수증(`source_hash`), 선박명·B/L 기밀 암호화(X25519), 무서버 웹 검증기(9항목) 및 회사 도메인 증명

### 개발 · 빌드 · 배포
- [**개발 · CI 검증 · 배포 및 서명**](Build-and-Release) — `npm run check` 파이프라인, macOS Apple 공증, Windows 배포·코드 서명 정책, 자동 업데이트, `budu-port` Cloud Run / Docker 운영

---

## 목적별 추천 읽기 경로

| 목적 | 추천 순서 |
| :--- | :--- |
| **심사위원 · 사업 검토** | [로드맵 및 사업 전략](Roadmap) → [Mainnet · Devnet 온체인 실행 기록](Onchain-Proofs) → [개발 과정 (구상 → 실현)](Development-Journey) |
| **기업 도입 · 재무 담당자** | [Squads v4 온체인 금고](Squads-v4-Vault) → [위임장 · 기밀 암호화 · 웹 검증기](Identity-Verification-and-Privacy) → [부두 웹 검증기 직접 열기](https://dinggi5.github.io/budu/) |
| **개발자 · 아키텍처 검토** | [시스템 아키텍처 & 신뢰 경계](Architecture) → [x402 결제 · 시뮬레이션 · 정산](x402-Payment-and-Settlement) → [개발 · CI 검증 · 배포 및 서명](Build-and-Release) |
| **보안 · 감사 검토** | [보안 모델 · 다층 방어 · 한계](Security-Model) → [공격 시나리오 19종 검증 (B01–B19)](Security-Test-Matrix) → [위임장 · 기밀 암호화 · 웹 검증기](Identity-Verification-and-Privacy) |

---

## 현재 구성 요약

| 항목 | 현황 |
| :--- | :--- |
| **지원&nbsp;플랫폼** | macOS (Apple Silicon · Developer ID 서명 및 Apple 공증 완료) · Windows (x64 · NSIS 설치본 · SHA-256 체크섬 제공, 공식 코드 서명 Phase 2 예정) |
| **결제&nbsp;표준** | `x402` V2 · Solana `exact` · USDC (SPL Token) · SOL/SPL/Token-2022 직접 송금 |
| **부산항&nbsp;게이트웨이** | Cloud Run 상시 HTTPS 운영 · 공공 원본 3종 무료(`0 USDC`) · 가공 데이터 상품별 건당 차등 과금(현재 기본 입항·체선 브리핑 `0.06 USDC`) · 민간 API 수수료(10%) 원장 및 정산 |
| **무역&nbsp;·&nbsp;기업&nbsp;기능** | 항만·공급사 데이터 디렉터리 · 선박/항차/B/L 기반 ERP 전표(더존·QuickBooks·CargoWise) 및 인쇄용 정산서 |
| **보안&nbsp;·&nbsp;자동&nbsp;검증** | 19가지 공격 시나리오 차단 검증(`B01–B19`) · 오프라인 CI 자동 테스트 **562건 통과** (macOS · Windows 매 커밋 검증) |
| **웹&nbsp;검증기** | 무서버 정적 페이지 ([`dinggi5.github.io/budu`](https://dinggi5.github.io/budu/)) · 9항목 판정 · Rust 교차 테스트 23건 통과 |
| **라이선스** | [MIT License](https://github.com/dinggi5/budu/blob/main/LICENSE) |

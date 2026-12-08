# 개발 · CI 검증 · 배포 및 코드 서명

부두 저장소의 로컬 실행, 자동화 검사(`npm run check`), macOS 공증 및 Windows NSIS 배포 파이프라인, 그리고 `budu-port` x402 게이트웨이 운영 절차를 정리한 문서입니다.

---

## 1. 로컬 개발 및 전체 검증

### 요구 사항
- Node.js (`^20.19.0 || >=22.12.0`)
- Rust stable 툴체인 (`cargo`, `clippy`)
- Tauri 2 플랫폼 의존성(macOS Xcode CLT / Windows WebView2 + MSVC)

### 개발 실행

```bash
npm ci
npm run sidecars   # budu-mcp 사이드카 바이너리 빌드
npm run tauri dev  # 데스크톱 앱 개발 모드 실행
```

### 전체 검사 한 줄 (`npm run check`)

```bash
npm run check
```

[`scripts/check.mjs`](https://github.com/dinggi5/budu/blob/main/scripts/check.mjs)가 macOS와 Windows 공통으로 아래 순서를 실행합니다(GitHub Actions [`.github/workflows/check.yml`](https://github.com/dinggi5/budu/blob/main/.github/workflows/check.yml) 매트릭스 동일):

1. **디자인 규칙 검사**: `src/` 내 직접 `text-[Npx]` · Tailwind 팔레트 색상 사용 차단
2. **TypeScript 검사**: `tsc --noEmit`
3. **`budu-shared`**: `cargo clippy --all-targets -- -D warnings` · `cargo test`
4. **`budu-mcp`**: `cargo clippy --all-targets -- -D warnings` · `cargo test`
5. **사이드카 확인**: 호스트 타깃 `budu-mcp` 바이너리 미존재 시 자동 빌드
6. **`src-tauri`**: `cargo clippy --all-targets -- -D warnings` · `cargo test`
7. **`budu-port`**: `tests/test-parse.mjs` · `tests/test-ledger.mjs` (의존성 설치 시)
8. **웹 검증기**: `node docs/test/verify.test.mjs` (Rust 정답 벡터·X25519 교차 검증 23건)

실제 네트워크·Devnet RPC가 필요한 통합 테스트는 `#[ignore]`로 분리되어 있으며 `cargo test -- --ignored`로 별도 실행합니다.

---

## 2. macOS 배포본 (Developer ID 서명 · Apple 공증)

[`scripts/release.sh`](https://github.com/dinggi5/budu/blob/main/scripts/release.sh) 한 줄로 검사 → 컴파일 → Developer ID 서명(앱 · `budu-mcp` 사이드카) → Apple `notarytool` 공증 → 스테이플 → DMG 서명·공증 → Gatekeeper 확인까지 일괄 수행합니다.

```bash
# 1) 파이프라인 점검(서명까지)
./scripts/release.sh --no-notarize

# 2) 로컬 공증 DMG 생성
./scripts/release.sh

# 3) GitHub 릴리스 게시 (버전 태그 생성 + DMG 업로드 + 업데이터 서명)
./scripts/release.sh --publish --notes release/notes.md
```

### 릴리스 스크립트 무결성 규칙
- **5개 버전 파일 일치 강제**: `package.json` · `src-tauri/tauri.conf.json` · `src-tauri/Cargo.toml` · `packages/budu-mcp/Cargo.toml` · `packages/budu-shared/Cargo.toml`
- **깨끗한 커밋 트리만 빌드**: 작업 트리가 수정되어 있거나 빌드 도중 `HEAD`가 바뀌면 산출물을 폐기합니다.
- **자격증명 격리**: 컴파일 단계(`npm` · `cargo`)는 서명 자격증명 없이 먼저 완료하고, `tauri bundle`과 `notarytool` 단계에만 자격증명을 주입합니다.
- **하드닝 런타임**: 별도 entitlements 없이 hardened runtime + 보안 타임스탬프로 앱과 사이드카를 서명하고, `stapler validate` 및 `spctl` 통과를 확인합니다.

---

## 3. Windows 배포본 (NSIS · GitHub Actions · 코드 서명 정책)

Windows 설치본(`Budu-<버전>-x64-setup.exe`)과 체크섬(`.sha256`)은 [`.github/workflows/build-windows.yml`](https://github.com/dinggi5/budu/blob/main/.github/workflows/build-windows.yml)이 `windows-latest` 러너에서 [`src-tauri/tauri.windows.conf.json`](https://github.com/dinggi5/budu/blob/main/src-tauri/tauri.windows.conf.json) 설정으로 빌드합니다(현재 사용자 범위 `%LOCALAPPDATA%\Budu\` 설치 · 관리자 권한 불필요 · WebView2 부트스트래퍼 포함).

- **자동 릴리스 첨부**: macOS `scripts/release.sh --publish`로 `v<버전>` 릴리스가 게시되면 워크플로가 자동 실행되어 SHA-256 해시 대조 후 비파괴 방식으로 에셋을 첨부합니다.
- **로컬 Windows 빌드**:
  ```powershell
  npm ci
  npm run check
  npx tauri build --bundles nsis
  ```
- **무결성 검증 및 코드 서명 정책**: 현재 Windows 공식 릴리스는 GitHub Actions `release` 환경 수동 승인을 거쳐 `.sha256` 체크섬과 앱 내 업데이터용 Ed25519 서명(`.sig`)을 함께 배포합니다. 설치 전 PowerShell에서 `Get-FileHash .\Budu-<버전>-x64-setup.exe -Algorithm SHA256`으로 릴리스의 `.sha256` 파일과 대조할 수 있으며, 공식 Windows Authenticode 코드 서명(Azure Artifact Signing 등)은 Phase 2에서 도입할 예정입니다([코드 서명 정책](https://github.com/dinggi5/budu/blob/main/docs/CODE-SIGNING-POLICY.md)).

---

## 4. `budu-port` x402 데이터 게이트웨이 배포

부산항 공공 원본 3종(`/wave`, `/tide`, `/congestion` · 무료 `0 USDC`)과 가공 입항·체선 브리핑(`/busan-arrival-brief` · `0.06 USDC`)을 제공하는 게이트웨이([`packages/budu-port/`](https://github.com/dinggi5/budu/tree/main/packages/budu-port))는 Docker 컨테이너 및 Google Cloud Run 상시 HTTPS 환경으로 배포할 수 있습니다.

```bash
docker build -t budu-port ./packages/budu-port
docker run -p 4021:4021 \
  -e NETWORK=mainnet \
  -e PAY_TO=<수취_솔라나_지갑_주소> \
  -e PUBLIC_URL=https://port.example.com \
  -e KMA_AUTH_KEY=<기상청_인증키> \
  -e DATA_GO_KR_KEY=<공공데이터포털_인증키> \
  budu-port
```

| 주요 환경변수 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `NETWORK` | `devnet` | `devnet` 또는 `mainnet` |
| `PAY_TO` | (devnet 자동 생성) | USDC 수취 솔라나 주소 (**mainnet 필수**, 사전 USDC ATA 생성 필요) |
| `FACILITATOR_URL` | devnet `x402.org/facilitator`<br>mainnet `facilitator.payai.network` | x402 검증·정산 페이실리테이터 HTTPS URL |
| `PAYAI_API_KEY_ID` / `PAYAI_API_KEY_SECRET` | 없음 | PayAI 머천트 키(120초 단기 Ed25519 JWT 자동 서명) |
| `PUBLIC_URL` / `TRUST_PROXY` | 없음 | 리버스 프록시 뒤 공개 HTTPS 오리진 및 프록시 신뢰 설정 |
| `KMA_AUTH_KEY` / `DATA_GO_KR_KEY` | 없음(샘플 폴백) | 기상청 API허브(`/wave`) · 공공데이터포털(`/tide`, `/congestion`) 인증키 |

- **운영 확인 엔드포인트(무료)**: `GET /health`(생존 확인), `GET /ready`(페이실리테이터·네트워크·`feePayer` 확인), `GET /`(카탈로그), `GET /stats`(판매 통계).

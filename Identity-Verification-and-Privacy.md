# 위임장 · 원천 증빙 · X25519 기밀 첨부 · 웹 검증기

기업 회계·감사 단계에서 <strong>«어느 회사의 어떤 AI가, 허가받은 예산 안에서, 어떤 원천 데이터를 언제 구매했고, 어느 선박·B/L 업무용이었는지»</strong>를 중앙 서버 없이 온체인 기록과 서명된 영수증만으로 검증할 수 있게 설계한 신원·감사·프라이버시 계층입니다.

---

## 1. 에이전트 키 · AI 예산(위임장) · 조달 영수증

AI를 연결할 때(`Antigravity` · `Claude Code` · `Codex`)마다 독립된 **에이전트 Ed25519 키**를 발급합니다. 개인키는 `~/.budu/agents/<이름>.key`(`0600`)에, 공개키는 설정 보호(`seal.json`) 대상인 `agents.json`에 저장하며, MCP 등록에 `BUDU_AGENT=<이름>`을 싣습니다. 이 키는 자금을 옮길 수 없으며 결제 트랜잭션 서명은 언제나 `Budu.app`의 지갑 키만 수행합니다.

| 서명 문서 | 서명 주체 | 내용 및 역할 |
| :--- | :--- | :--- |
| **요청 서명** | 에이전트 키 | 결제 요청의 모든 필드(`biz_meta`·`taint_checked`·`tainted_from` 포함, 임대 제외)를 길이 접두 바이트로 서명. GUI가 `없음 / 등록 / 미등록 / 위조` 4분류로 판정해 위조는 즉시 거절하고 자율 결제·프로젝트 예산은 등록 키에만 허용 |
| **AI 예산 (위임장 · Mandate)** | **지갑 키** | 이 AI의 상한(총예산 · 일일 한도 · 허용 판매자 · 유효 기간). 상한을 넘으면 승인 창 없이 거절하고 알림·감사 로그에 «막힘» 기록. `mandates[-<체인>].jsonl`에 추가 전용 체인(`prev`)으로 보관 |
| **조달 영수증 (Receipt)** | 에이전트 키 | 판매자 응답 수신 완료 후 사이드카가 서명 — `payment_sig`, `settle_tx`, 판매자, 금액, URL, 수신 시각, **응답 SHA-256**, 바이트 수, 위임장 ID, 원천 API 증빙(`source_evidence`) |

- **표준 서명 형식**: 위임장과 조달 영수증 모두 **Solana Offchain Message v0**(`\xffsolana offchain` ‖ `0` ‖ 형식 ‖ 길이 ‖ 본문)를 사용해 제3자 도구에서도 그대로 검증할 수 있습니다.
- **판매자 프라이버시 보호**: 위임장 전문에는 회사의 총예산과 다른 허용 거래처 목록이 담기므로 결제 재요청 HTTP 헤더(`X-Budu-Mandate`)로 판매자에게 전송하지 않습니다. 사후 감사는 온체인 `SPL Memo`의 위임장 해시와 사용자가 감사자에게 직접 공유하는 검증 링크(`#` fragment)로 연결합니다.

---

## 2. 원천 API 메타 영수증 (`source_hash` · `verify_url`)

부두 게이트웨이([`packages/budu-port/lib/meta-receipt.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/meta-receipt.mjs))는 정산 완료 응답에 `meta_receipt`와 HTTP 헤더(`X-Budu-Source-Hash`, `X-Budu-Verify-Url`)를 함께 실어 보냅니다.

- **원천 바이트 해시 (`source_hash`)**: 기상청(KMA)·국립해양조사원(KHOA)·해양수산부(MOF) 원천 API로부터 수신한 원문 바이트의 SHA-256입니다. 복합 브리핑(`/busan-arrival-brief`)처럼 여러 원천을 묶을 때는 길이 접두 정규화 포맷(`budu-source-bundle-v1` / `budu-source-composite-v1`)으로 단일 해시를 산출하고 하위 출처 목록(`sources[]`)과 샘플 혼입 여부(`has_sample`), 원문 캡처 여부(`raw_captured`)를 투명하게 표시합니다.
- **엄격한 `verify_url` 고정**: `budu-mcp`([`packages/budu-shared/src/agent_shared/source.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-shared/src/agent_shared/source.rs))는 `meta_receipt.verify_url`이 실제 정산 `settle_tx` 및 `chain_id`로 재구성한 공식 `https://dinggi5.github.io/budu/#tx=<sig>[&net=devnet]`과 **추가 파라미터 없이 정확히 일치**할 때만 에이전트 서명 영수증에 고정합니다.
- **향후 증명 확장 훅 (`attestations`)**: 추후 `zktls` 또는 `official-signature`(공공기관 전자서명) 증빙을 그대로 담을 수 있는 확장 스키마를 미리 포함했으며, `Budu Verify`에서는 <strong>«게이트웨이 보고»</strong>와 <strong>«원천 기관 암호학적 검증»</strong>을 명확히 구분해 표시합니다.

---

## 3. 기밀 비즈니스 데이터 암호화 첨부 (SHA-256 · X25519)

선박명, B/L 번호, 인보이스 번호 같은 기업 기밀을 온체인 평문 메모에 남기면 퍼블릭 블록체인에 영구 노출됩니다. 부두는 `biz_meta`(최대 2,048 UTF-8 바이트 · 제어/BiDi/`\r` 거절 · 원문 바이트 보존)를 에이전트 서명에 묶고, 온체인에는 평문 대신 **난수 솔트 SHA-256 해시** 또는 **X25519 공개키 암호문**만 기록합니다([`packages/budu-shared/src/biz_memo.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-shared/src/biz_memo.rs) · [`src-tauri/src/biz_privacy.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/biz_privacy.rs)).

### 온체인 `budu:` SPL Memo 규격

| 형식 | 용도 |
| :--- | :--- |
| `budu:<m32>:<nonce32>` | 기존 위임장 해시 약속(`m32` = 위임장 원문 SHA-256 앞 16바이트 hex, `nonce32` = 16바이트 난수 hex) |
| `budu:<m32\|->:<nonce32>:h:<sha256_64>` | **SHA-256 모드** — `SHA256("budu.biz.v1:" ‖ nonce ‖ ":" ‖ plaintext)` (솔트 포함으로 동일 선박명 상관관계 추론 차단) |
| `budu:<m32\|->:<nonce32>:x:<enc_b64>` | **X25519 인라인 모드** — 256B 이내 암호문 전체를 온체인 메모에 직접 기록 |
| `budu:<m32\|->:<nonce32>:xh:<sha256_64>` | **X25519 해시 앵커링 모드** — 256B 초과 암호문은 온체인에 `SHA256("budu.biz.x25519.ct.v1:" ‖ enc_b64)`만 기록하고 암호문 본문은 검증 링크 번들(`b`)로 전달 |

### X25519 암호화 파이프라인 (Rust ↔ WebCrypto 바이트 일치)
- **키 규격**: 공개키 `budu-x25519-pub:<base64url>` · 개인키 `budu-x25519-sec:<base64url>`. Curve25519 비정규 필드 원소(`>= 2^255 - 19` 또는 상위 비트 설정), 0 키, 저위수(low-order) 점은 저장·서명 전 거절합니다.
- **개인키 기기 미저장 정책**: 앱에서 감사 키 쌍을 생성할 때 **개인키는 기기에 절대 저장하지 않고 1회만 표시**해 재무·감사 담당자가 별도 보관하게 합니다.
- **암호화 구성**: 호출마다 OS CSPRNG로 새 임시 키(`epk`, 32B)와 IV(12B)를 생성 → RFC 7748 `X25519(esk, recipient_pk)` 공유 비밀 → RFC 5869 `HKDF-SHA256`(salt = `epk ‖ recipient_pk`, info = `"budu.biz.x25519.v1:" ‖ nonce`) → `AES-256-GCM`(AAD = `"budu.biz.x25519.v1:" ‖ nonce ‖ ":" ‖ mandate_tag`). 최종 봉투는 `base64url(epk[32] ‖ iv[12] ‖ ciphertext_with_tag)`.
- **다운그레이드 차단**: 설정 파일이 손상됐거나 보호 모드가 불명확하면 X25519가 SHA-256으로 조용히 내려가지 않도록 서명 전 fail-closed 차단합니다.

---

## 4. 회사 신원 증명 (`did:web` 방식)

[`src-tauri/src/identity.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/identity.rs)는 회사가 소유한 도메인의 `https://<도메인>/.well-known/budu.json`에 아래 JSON을 게시하는 방식으로 «도메인 → 결제 지갑» 신원을 연결합니다.

```json
{
  "v": 1,
  "name": "회사명",
  "wallets": ["7cPEkoicB4Ads1PqZzJ9xUWnJZczUPC6JqNrsNcECoP1"]
}
```

- 브라우저 검증기가 직접 조회하므로 CORS 허용과 10초·64 KiB 제한, 리다이렉트 금지, 사설 IP/SSRF 차단(`169.254.169.254` 등)을 적용합니다.

---

## 5. 무서버 웹 검증기 (`Budu Verify` · 9항목)

[`docs/index.html`](https://github.com/dinggi5/budu/blob/main/docs/index.html) · [`docs/verifier/verify.js`](https://github.com/dinggi5/budu/blob/main/docs/verifier/verify.js) · [`docs/verifier/codec.js`](https://github.com/dinggi5/budu/blob/main/docs/verifier/codec.js) · [`docs/verifier/biz.js`](https://github.com/dinggi5/budu/blob/main/docs/verifier/biz.js) · [`docs/verifier/source.js`](https://github.com/dinggi5/budu/blob/main/docs/verifier/source.js)로 구성된 정적 웹 페이지([`https://dinggi5.github.io/budu/`](https://dinggi5.github.io/budu/))입니다.

- **Zero-Server · Zero-External-Script**: 별도 백엔드 없이 브라우저가 솔라나 RPC(`getGenesisHash`로 네트워크 먼저 확인, 메인넷 기본 PublicNode CORS 지원)와 회사 도메인을 직접 조회하며, CSP `script-src 'self'`로 외부 스크립트를 차단합니다.
- **URL Fragment 전달**: 앱이 생성하는 검증 링크는 위임장·영수증·도메인·암호문 번들을 `#` 뒤 `base64url`로 담아 서버 로그로 전송되지 않습니다.
- **브라우저 로컬 복호화**: X25519 복호화는 네이티브 WebCrypto `X25519`(상수 시간 구현)로 브라우저 안에서만 수행하며 완료 즉시 키·공유 비밀 버퍼를 `0`으로 지웁니다.

### 9항목 자동 판정 기준 (`verify.js judge`)

| # | 항목 | 판정 내용 |
| :---: | :--- | :--- |
| 1 | **정산 (`settled`)** | 온체인 실패 여부 및 `finalized` / `confirmed` 확정 상태 |
| 2 | **결제 모양 (`payment`)** | 닫힌 x402 v0 명령 구조 여부 및 링크의 `s`(부분 서명) 일치 |
| 3 | **AI 예산 서명 (`mandate`)** | 위임장 Offchain Message Ed25519 서명 유효성 및 서명자 = 실제 결제 지갑 |
| 4 | **조달 영수증 (`receipt`)** | 에이전트 키 서명, `payment_sig`·금액·수취인·체인·위임장 ID 일치 |
| 5 | **결제 ↔ AI 예산 끈 (`link`)** | 온체인 `budu:` 메모 해시 일치 또는 판매자 메모 존재 시 영수증 연결 확인 |
| 6 | **예산 범위 (`scope`)** | 위임장 폐기 여부, 체인, 허용 판매자, 유효 기간, 건당 금액 상한 대조 |
| 7 | **회사 신원 (`org`)** | `https://<도메인>/.well-known/budu.json`에 결제 지갑 등재 여부 |
| 8 | **원천 API 증빙 (`source`)** | `source_hash`·출처·수집 시각·`verify_url` 대조 및 게이트웨이 보고 vs 원천 증빙 구분 |
| 9 | **비즈니스 데이터 보호 (`biz`)** | 온체인 `:h:` 해시 대조 또는 `:x:`/`:xh:` X25519 로컬 복호화·AAD/GCM 검증 |

Rust 정답 생성기(`docs/test/vector.json`)와 JS 검증기가 모든 항목에서 동일한 결론을 내는지 `docs/test/verify.test.mjs` **23건**의 교차 테스트로 CI에서 매 커밋 검증합니다.

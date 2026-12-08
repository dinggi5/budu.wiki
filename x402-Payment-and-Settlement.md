# x402 결제 · 서명 전 시뮬레이션 · 성공 후 정산

이 문서는 부두가 **x402 V2 결제 트랜잭션을 조립·시뮬레이션·서명·정산 확정**하는 내부 파이프라인과, 부두 게이트웨이(`budu-port`)의 **성공 후 정산(Pay-on-Success)** 및 **응답 캐시** 설계를 설명합니다.

---

## 1. 닫힌 4명령 v0 트랜잭션 조립과 자체 검증

부두는 판매자나 MCP 프로세스가 내려준 트랜잭션 바이트에 그대로 서명(블라인드 서명)하지 않습니다. 지갑 코어([`src-tauri/src/svm_x402/mod.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/svm_x402/mod.rs))가 **정확히 4개의 허용 명령으로만 구성된 Solana v0 메시지**를 직접 직렬화합니다.

| 순서 | 프로그램 | 명령 | 역할 |
| :---: | :--- | :--- | :--- |
| 1 | `ComputeBudget` | `SetComputeUnitLimit` | 컴퓨트 유닛 상한 고정 |
| 2 | `ComputeBudget` | `SetComputeUnitPrice` | 우선순위 수수료 고정 |
| 3 | `SPL Token` | `TransferChecked` | 정확히 승인된 금액·민트·소수점(6)으로 USDC 전송 |
| 4 | `SPL Memo` | `Memo` | 판매자 메모 또는 부두 위임장·기밀 첨부 약속(`budu:...`) |

- **독립 역파서 자체 검증 (`verify_message`)**: 직렬화가 끝난 v0 메시지 바이트를 다시 역파싱해 계정 겹침, 임의 명령(`Approve`, `SetAuthority`, `CloseAccount` 등) 삽입, 금액·수취인·민트 변조가 단 1비트라도 있으면 서명하지 않습니다.
- **공식 `@x402/svm` 골든 벡터 100% 일치**: [`packages/budu-port/golden.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/golden.mjs)가 공식 `@x402/svm` 클라이언트로 생성한 기준 트랜잭션([`svm_x402_golden.json`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/svm_x402_golden.json))과 1바이트 단위 일치를 CI 테스트(`matches_official_client_byte_for_byte`)로 보장합니다.
- **구매자 0 SOL 수수료 구조**: 페이실리테이터가 `signatures[0]`(수수료 대납자 `feePayer`)로 서명하고, 부두 지갑은 `signatures[1]`(USDC 출금 소유자)에 부분 서명합니다.

---

## 2. 서명 전 트랜잭션 시뮬레이션 (`simulateTransaction`)

부두는 v0 트랜잭션을 조립·역파서 검증한 직후, 실제 개인키 서명을 수행하기 전에 솔라나 RPC 노드에 `simulateTransaction`을 실행해 <strong>같은 슬롯의 실행 전·후 계정 잔액 변화(delta)</strong>를 직접 대조합니다([`packages/budu-shared/src/solana/simulate.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-shared/src/solana/simulate.rs) · [`src-tauri/src/simulate/eval.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/simulate/eval.rs)).

### 원시 바이트(base64) 직접 파싱
RPC 노드마다 `jsonParsed` 출력이 달라지거나 위조될 가능성을 배제하기 위해, `getMultipleAccounts`(전)와 `simulateTransaction(..., accounts)`(후) 모두 **raw `base64`** 인코딩으로 수신해 SPL Token / Token-2022 기본 165바이트 헤더(`[0..32]` mint · `[32..64]` owner · `[64..72]` amount LE · `[108]` state = `1` Initialized)와 프로그램 소유자를 직접 검증합니다. 시뮬레이션 후 토큰 계좌가 `null`(계좌 폐쇄·누락)이면 즉시 fail-closed 차단합니다.

### 작업별 잔액 변화 검증 규칙 (Fail-Closed)

| 작업 | 감시 대상 계정 | 통과 조건 (어긋나면 서명 차단) |
| :--- | :--- | :--- |
| **x402 결제** | `[내 SOL, 내 USDC ATA, 판매자 USDC ATA]` | 내 SOL 변화 `== 0`(수수료는 페이실리테이터 부담), 내 USDC `== -amount`, 판매자 USDC `== +amount` |
| **Squads v4 금고 충전** | `[내 SOL, 금고 USDC ATA, 내 USDC ATA]` | 금고 USDC `== -units`, 내 USDC `== +units`, 내 SOL 차감 `<= max_sol_debit` |
| **직접 송금 (SOL · SPL · Token-2022)** | `[내 SOL, 송신/수신 토큰 ATA]` | 승인된 금액·예상 수수료/ATA 임대료 상한과 정확히 일치 |

승인 창에도 동일한 시뮬레이션 결과를 미리보기로 표시해 사용자가 서명 전 실제 잔액 변화를 눈으로 확인할 수 있습니다.

---

## 3. 성공 후 정산 (Pay-on-Success · `budu-port`)

공공 API나 원천 데이터 서버가 장애·지연 상태일 때 빈 응답이나 오류 JSON에 USDC가 먼저 빠져나가는 문제를 막기 위해, 부두 게이트웨이([`packages/budu-port/lib/pay-on-success.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/pay-on-success.mjs))는 **«사전 검증 → 원천 데이터 획득·스키마 검증 → 성공 시에만 온체인 정산»** 순서를 강제합니다.

```text
1. PAYMENT-SIGNATURE 사전 verify (아직 온체인 출금 안 함)
2. 업스트림 공공 API 호출 (엄격한 9.5초 마감 시간 가드 · AbortSignal 전파)
3. 응답 검증: HTTP 2xx + JSON 객체 + 명시적 에러 필드 부재 + 엔드포인트별 필수 스키마 통과
   ├─ 실패 / 타임아웃 → facilitator.settle() 미호출, 0 USDC 미정산 (HTTP 502 / 504 반환)
   └─ 통과 → facilitator.settle() 온체인 정산 → 200 OK + PAYMENT-RESPONSE + meta_receipt 반환
```

### 보안 설계 포인트
- **9.5초 마감 시간 가드**: Solana 블록해시 만료 전에 안전하게 정산되도록 업스트림 대기 상한을 9.5초(`ROUTE_DEADLINE_MS`)로 제한하고, 초과 시 즉시 `AbortController`로 소켓을 정리해 미정산 `504`를 반환합니다.
- **무료 우회 차단**: 단순 본문 문자열 `"error"` 포함 여부로 실패를 판정하지 않습니다(정상 해운 데이터에 `"error"` 문구가 들어가도 무료 우회 불가). 오직 HTTP 상태, JSON 객체 구조, 최상위 명시적 에러 필드(`error`, `ok: false`, `success: false`, `status: "error"|"failed"|"fail"`, `code: UPSTREAM_*|ERR_*|TIMEOUT...`), 그리고 엔드포인트별 필수 스키마(유료 가공 브리핑 `/busan-arrival-brief` 3종 전체 및 각 원천 구조)로만 판정합니다. 참고로 공공 원본 3종(`/wave` · `/tide` · `/congestion`)은 무료(`0 USDC`)로 분리 제공하며 가공 브리핑(`/busan-arrival-brief`, `0.06 USDC`)에 x402 성공 후 정산이 적용됩니다.
- **적용 범위 명시**: Pay-on-Success 보장은 `budu-port` 및 부두 x402 게이트웨이 응답 헤더(`X-Budu-Pay-On-Success: budu-gateway-pay-on-success-v1`)가 적용된 서버에서 보장됩니다.

---

## 4. 응답 캐시와 중복 지출 절약 (`budu-mcp`)

[`packages/budu-mcp/src/saving.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-mcp/src/saving.rs)는 판매자가 허락한 신선도 범위 안에서 같은 데이터를 반복 결제하지 않도록 보호합니다.

- **캐시 조건**: 인자 없는 `GET` 결제가 끝까지 완료된 텍스트 응답이며, 판매자가 `Cache-Control: max-age=<초>`를 명시한 경우에만 최대 24시간 보관합니다(`no-store`·`no-cache`·리다이렉트 경유 응답은 캐시하지 않음).
- **격리 키**: `(체인, 지갑 계정, AI 에이전트, 정규화 URL)` 조합으로 격리합니다. 다른 AI가 구매한 캐시는 공유하지 않으며, AI가 `fresh: true`를 명시하면 캐시를 건너뜁니다.
- **절약 기록**: 캐시 적중 시 판매자 호출·결제 없이 `status: "cached"`, `payment: "none"`을 반환하고 `~/.budu/savings[-<체인>].jsonl`에 절약 금액을 기록합니다.
- **판매자별 빈도 한도**: 동일 판매자에게 1분간 10건을 초과해 요청하면 승인 창 진입 전 차단합니다.
- **토큰 계정 존재 캐시**: 판매자 USDC ATA 존재 여부는 «존재함» 결과만 사이드카 메모리에 10분간 캐시하며, «없음»이나 RPC 오류는 매번 재확인합니다.

---

## 5. 정산 확정과 환불 불변식 (`confirm/mod.rs`)

- **서명 = 지출 선예약**: 부분 서명된 트랜잭션은 페이실리테이터가 언제든 제출할 수 있는 출금 권한이므로, 서명 순간 즉시 일일 한도와 프로젝트 예산에 차감 기록합니다.
- **판매자의 TX ID를 맹신하지 않음**: 판매자가 돌려준 `settle_tx`를 조회할 때 반드시 해당 온체인 트랜잭션의 `signatures[1]`이 지갑이 방금 만든 부분 서명과 일치하는지 검증합니다.
- **«안 나감»은 `finalized` 이후에만 확정**: 블록해시의 마지막 유효 높이(`lastValidBlockHeight`)가 `finalized`로 지나고 원장 목록을 끝까지 확인했을 때만 `expired`로 판정합니다. 판정이 불확실하면 보수적으로 대기 상태를 유지하며, 미정산이 확정된 기록에 대해서만 `limits::refund_once`로 기록당 정확히 1회 한도를 복원합니다.
- **3상태 안내**: MCP는 AI에게 결과를 `안 나감` / `나감` / `나갔을 수 있음` 세 갈래로 돌려주며, 뒤의 두 상태에서는 중복 재결제를 막기 위한 경고 문구를 함께 전달합니다.

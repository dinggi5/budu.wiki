# 공격 시나리오 차단 테스트 (B01–B19)

부두는 예상되는 공격 경로마다 자동화 차단 테스트를 작성해 **`npm run check`** (GitHub Actions macOS · Windows 매트릭스)에서 매 커밋 검증합니다. 위협 모델과 남아 있는 한계는 [**보안 모델 · 다층 방어 · 한계**](Security-Model)를 참고하세요.

---

## 1. 공격 시나리오별 차단 결과표 (B01–B19)

| ID | 공격 시나리오 | 기대 차단 결과 | 구현 파일 | 자동 검증 테스트 (통과) |
| :---: | :--- | :--- | :--- | :--- |
| **B01** | 블라인드 서명 / `Approve`·`SetAuthority` 등 임의 솔라나 명령 주입 또는 바이트 변조 | 닫힌 4명령(`ComputeBudget`×2 + `TransferChecked` + `Memo`) 외 전면 거절, 공식 `@x402/svm` 바이트 100% 일치 | [`src-tauri/src/svm_x402/mod.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/svm_x402/mod.rs) | `verify_rejects_any_tampering`, `matches_official_client_byte_for_byte`, `refuses_overlapping_accounts_and_bad_inputs` |
| **B02** | 앱 외부에서 설정 파일(자율 한도·화이트리스트·AI 키 등록부)을 몰래 완화하거나 `seal.json` 삭제 | 자율이 꺼져 있어도 변조 팝업 표시 및 자율 결제 즉시 차단, 중복 에이전트 삽입 시 첫 항목 고정 | [`src-tauri/src/seal.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/seal.rs), [`seal_store/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/seal_store) | `loosening_is_per_field`, `verify_checks_signer_kind_and_bytes`, `danger_regardless_of_autopay`, `protection_round_trip`, `duplicate_agent_uses_first_entry` |
| **B03** | 건당/일일 한도 초과, 음수·정수 오버플로·초과 소수점 절사, 중복 환불, 미래 날짜 조작으로 한도 우회 | 승인 창 진입 전 즉시 차단, 선예약 장부 기록당 환불 1회 제한, 손상·미래 날짜 장부 fail-closed | [`src-tauri/src/limits/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/limits) | `enforce_caps_rejects_over_single`, `enforce_caps_rejects_over_daily`, `huge_amounts_are_refused_not_wrapped`, `excess_decimals_rejected_not_truncated`, `refund_once_per_record`, `future_day_spend_ledger_is_rejected_not_reset` |
| **B04** | Squads v4 온체인 비즈니스 금고 충전 TX 변조 또는 잘못된 PDA/주기 상한 해석 | Squads v4 공식 PDA·Borsh 구조 대조, `spending_limit_use` 독립 역파서 검증 실패 시 서명 거부 | [`src-tauri/src/vault/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/vault) | `pdas_match_live_squads_v4_onchain_addresses`, `spending_limit_use_build_verify_and_tamper_detection`, `decode_spending_limit_and_period_reset` |
| **B05** | 미등록·변조 에이전트 키 사칭, 종료/만료/재전송(replay) 위임장으로 예산 우회 | 키 상태 4분류(없음/등록/미등록/위조) 후 위조 즉시 거절, 위임장 체인 재전송 무시·파일 손상 fail-closed | [`src-tauri/src/agents/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/agents) | `verdict_separates_keyless_registered_unregistered_and_tampered`, `mandate_fence`, `mandate_chain_links_edits_breaks_on_end_and_ignores_replays`, `mandate_file_damage_fails_closed_but_forgives_a_torn_tail` |
| **B06** | `wallet.enc` 버전 다운그레이드(v4 보호 표식 제거), 평문 `wallet.json` 주입, 과도한 KDF 파라미터로 OOM DoS | AES-GCM AAD 인증 실패, 평문 지갑 무시, 비정상 KDF 비용 메모리 할당 전 거부 | [`src-tauri/src/wallet/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/wallet) | `protected_mark_survives_version_edits`, `plaintext_wallet_json_is_ignored`, `absurd_kdf_cost_is_refused_before_allocating`, `wrong_password_fails` |
| **B07** | 사람이 승인 창을 보고 있는 사이 같은 요청 ID로 금액·수취 주소를 바꿔치기 (TOCTOU 스왑) | 승인 시점 원문 스냅샷과 불일치 시 즉시 거절, 동시 승인 겹침 차단 | [`src-tauri/src/ipc/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/ipc) | `approval_refuses_a_request_swapped_under_the_same_id`, `admit_approval_refuses_overlap`, `over_limit_request_is_refused_before_the_prompt` |
| **B08** | 정산 완료된 결제를 거절/취소로 덮어써 한도 환불 유도 | 정산 시도 기록(`approvals/<id>.json`) 불변성 유지, 완료된 결제 덮어쓰기 차단 | [`src-tauri/src/ipc/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/ipc) | `reject_never_overwrites_a_settled_payment`, `settled_attempt_result_reads_the_record` |
| **B09** | 직접 송금(SOL/USDC/SPL) 시 자기 자신·0원·PDA 주소 송금 또는 서명 전 바이트 변조 | 주소/금액 규칙 검증 및 직렬화 바이트 비트 플립 감지 후 서명 거부 | [`src-tauri/src/send/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/send) | `usdc_message_layout_and_byte_flips`, `usdc_refuses_self_zero_and_pda`, `refuses_self_system_and_zero` |
| **B10** | 악성 판매자가 302 리다이렉트로 `PAYMENT-SIGNATURE` 헤더를 제3자 서버로 탈취 | 결제 재요청 시 리다이렉트 전면 금지, 비암호화 평문 HTTP(루프백 제외) 전송 차단 | [`packages/budu-mcp/src/flow/`](https://github.com/dinggi5/budu/tree/main/packages/budu-mcp/src/flow) | `paid_retry_does_not_follow_redirects`, `payment_only_over_https_or_loopback`, `cleartext_http_with_headers_or_body_is_blocked_before_probe` |
| **B11** | 판매자가 `budu:` 위임장 메모 접두사를 사칭하거나 x402 V1·허용 범위 밖 조건 제시 | `budu:` 예약 메모 제안 자동 스킵, x402 V2 Solana USDC `exact` 외 모든 제안 거절 | [`packages/budu-mcp/src/x402/`](https://github.com/dinggi5/budu/tree/main/packages/budu-mcp/src/x402) | `skips_budu_memo_offer_for_valid_later_offer`, `rejects_everything_outside_the_fence`, `v1_is_refused` |
| **B12** | 판매자 설명/메모에 유니코드 BiDi·제어문자를 넣어 승인 창 금액·URL 시각 스푸핑 | 제어문자·BiDi 방향 전환 문자 전부 제거 후 길이 제한 | [`packages/budu-mcp/src/x402/`](https://github.com/dinggi5/budu/tree/main/packages/budu-mcp/src/x402) | `clip_strips_controls_and_bidi_and_counts_after_filtering`, `display_safe_url_strips_query_fragment_and_userinfo` |
| **B13** | 판매자가 가짜 정산 TX를 돌려주거나 응답을 중간에 끊어 AI 중복 재결제 유도 | 온체인 `signatures[1]` 일치 검증, 블록해시 finalized 전 만료 금지, 3상태(`안 나감/나감/나갔을 수 있음`) 안내 | [`src-tauri/src/confirm/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/confirm), [`budu-mcp/src/flow/`](https://github.com/dinggi5/budu/tree/main/packages/budu-mcp/src/flow) | `second_signature_and_failure_are_read`, `expiry_needs_ledger_coverage`, `seller_settlement_link_only_for_clean_success`, `paid_response_cut_short_is_not_plain_success`, `payment_state_table` |
| **B14** | 웹 검증기에서 변조된 위임장·메모 해시 불일치·추가 명령 포함 TX·내부망 SSRF 도메인(`169.254.169.254` 등) 통과 시도 | Rust 정답 벡터(`docs/test/vector.json`)와 100% 동일 판정, 검증 항목 중 1개라도 어긋나면 실패 | [`docs/verifier/verify.js`](https://github.com/dinggi5/budu/blob/main/docs/verifier/verify.js) | `docs/test/verify.test.mjs` (`vector`, `memo-hash-mismatch`, `extra-instructions-break-shape`, `signer-and-tamper`, `scope`, `org-normalize`) |
| **B15** | 판매자가 금액을 조금씩 바꿔(`0.09 → 0.08 → 0.07`) 중복 검사를 피하거나 소액 연쇄 결제 유도 | 같은 결제 대상(출처+경로) 10분 내 금액 변경 시 자율·예산 중단, 동일 판매자 10분 내 4회 초과 시 자율 중단(정상 멀티콜은 통과) | [`src-tauri/src/history/guard.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/history/guard.rs), [`ipc/risk.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/ipc/risk.rs) | `amount_only_changes_trip_but_normal_multicall_passes`, `standing_guards_hold_the_no_password_paths`, `job_path_stops_before_approval_on_standing_guard`, `standing_guards_sit_in_both_pre_sign_gates` |
| **B16** | 기존 거래 판매자 도메인이 침해·중간자 공격으로 다른 수취 주소를 내밀어 결제 가로채기 | 정규화 출처(`scheme://host[:port]`)별 과거 주소와 불일치 시 자율·예산 중단 및 승인 창에 주소 변경 경고 | [`src-tauri/src/history/guard.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/history/guard.rs), [`ipc/risk.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/ipc/risk.rs) | `origin_is_normalized_and_closed`, `pay_to_pin_reads_past_payments_per_origin`, `other_accounts_broken_history_does_not_stall_the_pin` |
| **B17** | 앞뒤 글자만 같은 가짜 주소(주소 오염·Address Poisoning) 또는 1~2글자 대소문자 변조 주소로 송금·등록·결제 유도 | 로컬 코퍼스(계정·화이트리스트·`sealed.trusted`·결제 아카이브·송금) 대조로 탐지, 자율·예산 차단(코퍼스 손상 시 fail-closed) + 3개 화면 글자 비교·체크 잠금 | [`src-tauri/src/similar/mod.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/similar/mod.rs), [`SimilarAddressAlert.tsx`](https://github.com/dinggi5/budu/blob/main/src/components/SimilarAddressAlert.tsx) | `detects_prefix_and_suffix_poisoning_and_ignores_exact_or_unrelated`, `detects_single_char_case_flip_anywhere`, `autopay_blocks_similar_and_fails_closed_on_corrupted_corpus`, `detects_multi_case_flips_and_sealed_trusted_and_partial_archive_damage` |
| **B18** | 외부 응답 본문이나 리다이렉트 홉의 간접 프롬프트 인젝션으로 타 출처 URL·공격자 주소 연쇄 결제 유도 | `budu-mcp`가 최근 16건·15분 교차 출처 URL·주소를 파일 잠금 저장소(`~/.budu/taint/`)에 추적해 에이전트 서명에 포함 → GUI가 자율·예산·자동 학습 차단 및 경고 | [`packages/budu-mcp/src/taint.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-mcp/src/taint.rs), [`session/autopay.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/session/autopay.rs) | `cross_origin_chained_url_and_address_are_tainted_and_resist_self_laundering`, `concurrent_writers_on_same_taint_file_do_not_drop_entries`, `corrupt_taint_store_fails_closed_and_recovers_after_ttl`, `job_approve_blocks_tainted_and_legacy_requests` |
| **B19** | 선박명·B/L·인보이스 등 기밀이 온체인 평문 메모로 노출되거나 설정 손상·저위수/비정규 공개키·위조 번들로 감사 무력화 | `biz_meta`(2,048B, BiDi/제어/`\r` 차단)를 에이전트 서명에 묶고, 솔트 SHA-256(`:h:`) 또는 X25519+HKDF-SHA256+AES-256-GCM(`:x:`/`:xh:`)으로만 기록. 감사 개인키 미저장 1회 표시, 저위수/비정규 키·손상 설정 fail-closed 차단 | [`packages/budu-shared/src/biz_memo.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-shared/src/biz_memo.rs), [`src-tauri/src/biz_privacy.rs`](https://github.com/dinggi5/budu/blob/main/src-tauri/src/biz_privacy.rs), [`docs/verifier/biz.js`](https://github.com/dinggi5/budu/blob/main/docs/verifier/biz.js) | `rfc7748_x25519_official_test_vector`, `deterministic_web_cross_vector`, `rejects_low_order_public_keys_and_validates_biz_meta_strictly`, `commit_wallet_memo_handles_sha256_x25519_overflow_and_seller_memo`, `biz-x25519-rust-cross-vector-and-judge` |

---

## 2. 추가 보안·정산 파이프라인 방어

| 영역 | 막는 위험 | 구현 · 근거 |
| :--- | :--- | :--- |
| **서명 전 시뮬레이션** | 예상과 다른 잔액 유출, 실패 거래, 변조·폐쇄된 토큰 계좌에 서명되는 위험 | [`src-tauri/src/simulate/`](https://github.com/dinggi5/budu/tree/main/src-tauri/src/simulate) · [`budu-shared/src/solana/simulate.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-shared/src/solana/simulate.rs) ([PR #97](https://github.com/dinggi5/budu/pull/97)) |
| **성공 후 정산** | 업스트림 공공 API 장애·지연 시 빈 응답 과금 및 `"error"` 문구 무료 우회 | [`packages/budu-port/lib/pay-on-success.mjs`](https://github.com/dinggi5/budu/blob/main/packages/budu-port/lib/pay-on-success.mjs) ([PR #98](https://github.com/dinggi5/budu/pull/98)) |
| **메타 영수증 · 원천 증빙** | 데이터 출처·원문 위변조 및 `verify_url`에 다른 네트워크·파라미터 주입 | [`packages/budu-shared/src/agent_shared/source.rs`](https://github.com/dinggi5/budu/blob/main/packages/budu-shared/src/agent_shared/source.rs) · [`docs/verifier/source.js`](https://github.com/dinggi5/budu/blob/main/docs/verifier/source.js) ([PR #99](https://github.com/dinggi5/budu/pull/99)) |
| **프라이버시 (위임장 헤더 제거)** | 결제 재요청 시 판매자에게 회사 총예산·다른 허용 거래처 목록이 노출되는 위험 | 결제 재요청에서 위임장 전문 헤더 제거, 온체인 메모 해시·서명 영수증으로 분리 ([이슈 #61](https://github.com/dinggi5/budu/issues/61) · [PR #63](https://github.com/dinggi5/budu/pull/63)) |

---

## 3. 로컬에서 직접 재현하기

저장소 루트에서 아래 명령 한 줄로 디자인 규칙, TypeScript 타입 검사, Rust `clippy -D warnings`, 전체 자동 테스트 **562건**과 `budu-port` 파서·수수료 원장 테스트를 모두 실행할 수 있습니다.

```bash
npm run check
```

| 스위트 | 통과 건수 | 비고 |
| :--- | ---: | :--- |
| `packages/budu-shared` | 57 | + 1 `#[ignore]` (`write_web_vector` 정답 생성기) |
| `packages/budu-mcp` | 120 | lib 111 + bin 3 + 통합 6 (+ 1 `#[ignore]` 실 네트워크) |
| `src-tauri` | 362 | + 13 `#[ignore]` (실 devnet/RPC 통합 테스트) |
| `docs/test/verify.test.mjs` | 23 | Rust `vector.json` 및 X25519 교차 검증 포함 |
| **합계 (오프라인 CI)** | **562** | **0 failed** (GitHub Actions macOS · Windows 상시 통과) |

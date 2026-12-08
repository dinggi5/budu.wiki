# Mainnet · Devnet 온체인 실행 기록

앱을 설치하지 않아도 브라우저의 **부두 웹 검증기**나 터미널 `curl` 한 줄로 부두가 실제로 Solana Mainnet과 Devnet에서 실행한 트랜잭션을 직접 확인할 수 있습니다.

---

## 1. Solana Mainnet — x402 AI 에이전트 실결제

AI 에이전트(`antigravity`)가 부산항 입항 준비 묶음 브리핑(`/busan-arrival-brief`)을 요청하고, 부두 지갑이 AI 예산(위임장) 해시를 실은 v0 트랜잭션을 직접 조립·부분 서명해 PayAI x402 페이실리테이터(`https://facilitator.payai.network`, SOL 수수료 대납 · 구매자 0 SOL)를 거쳐 **Solana mainnet-beta**에 정산한 실제 트랜잭션입니다.

| 항목 | 값 |
| :--- | :--- |
| **정산 TX** | [`3ehsuMkZ8j31HbCqQGsonXpbNhXUbfXVDnggf7Z6qwMTwzKZ4Bm3AiiH4YvyTcK74SkKV4TN3qFSbJ6Y3dPwBZHu`](https://explorer.solana.com/tx/3ehsuMkZ8j31HbCqQGsonXpbNhXUbfXVDnggf7Z6qwMTwzKZ4Bm3AiiH4YvyTcK74SkKV4TN3qFSbJ6Y3dPwBZHu) |
| **원클릭 웹 검증** | [**부두 웹 검증기에서 바로 확인 →**](https://dinggi5.github.io/budu/#tx=3ehsuMkZ8j31HbCqQGsonXpbNhXUbfXVDnggf7Z6qwMTwzKZ4Bm3AiiH4YvyTcK74SkKV4TN3qFSbJ6Y3dPwBZHu&net=mainnet&p=eyJtIjp7Im1lc3NhZ2UiOiJ7XCJ2XCI6MSxcImtpbmRcIjpcImJ1ZHUubWFuZGF0ZVwiLFwiaWRcIjpcIm0tMTc5NjcxMTY0NS1lOWZjYjE3NFwiLFwiY2hhaW5faWRcIjoxMDEsXCJmcm9tXCI6XCI3Y1BFa29pY0I0QWRzMVBxWnpKOXhVV25KWmN6VVBDNkpxTnJzTmNFQ29QMVwiLFwic2lnbmVyX3JvbGVcIjpcIndhbGxldFwiLFwiYWdlbnRcIjpcImFudGlncmF2aXR5XCIsXCJhZ2VudF9rZXlcIjpcIjRkeVFHWjRCUnRmYTdBcTZwOXRuUUNURlM2UlhISlBtZGpZSEtTTVBEOW5kXCIsXCJidWRnZXRcIjpcIjUwMDAwMDBcIixcImRhaWx5XCI6XCI1MDAwMDAwXCIsXCJzZWxsZXJzXCI6W10sXCJleHBpcmVzX2F0XCI6MTc5OTMwMzY0NSxcImlzc3VlZF9hdFwiOjE3OTY3MTE2NDUsXCJwcmV2XCI6XCJcIixcInJldm9rZWRcIjpmYWxzZX0iLCJzaWduZXIiOiI3Y1BFa29pY0I0QWRzMVBxWnpKOXhVV25KWmN6VVBDNkpxTnJzTmNFQ29QMSIsInNpZyI6Ikd3RThoRzFETGNkQWp5ZUdhTVBOMnZaVWlHMkJoQmtqMXgzNUNYdkpiV1pEVXQ1TnQ5bU0zcGFhZmdmcHNiRjNIMjR3dmp1cDlxQ05VMzVpY3JQRDg1MSJ9LCJyIjp7Im1lc3NhZ2UiOiJ7XCJ2XCI6MSxcImtpbmRcIjpcImJ1ZHUucmVjZWlwdFwiLFwiY2hhaW5faWRcIjoxMDEsXCJwYXltZW50X3NpZ1wiOlwiNjNzOVpwQXB0M1NlQlJINGFLY3lxekFQbmROZ2pNZExHMmk4Zk5mZzkxaTNhZFY5dmd5YjVmUGZqcE04RGlrUHhmR2I1SGRZVVREampzdzd4V3VUdDJ2Q1wiLFwic2V0dGxlX3R4XCI6XCIzZWhzdU1rWjhqMzFIYkNxUUdzb25YcGJOaFhVYmZYVkRuZ2dmN1o2cXdNVHd6S1o0Qm0zQWlpSDRZdnlUY0s3NFNrS1Y0VE4zcUZTYko2WTNkUHdCWkh1XCIsXCJwYXlfdG9cIjpcIkZUSnYyMTZtM1R4Z1NwVkpLNXNyN0pmb1hDdVVCOFdzbm15YjREN0JjaXd3XCIsXCJhbW91bnRcIjpcIjYwMDAwXCIsXCJtZXRob2RcIjpcIkdFVFwiLFwidXJsXCI6XCJodHRwOi8vMTI3LjAuMC4xOjQwMjEvYnVzYW4tYXJyaXZhbC1icmllZlwiLFwicmVjZWl2ZWRfYXRcIjoxNzk2NzE1ODI0LFwic2hhMjU2XCI6XCJjNWM0NzRhZjQ2YWI3MWRiNzI0M2FlMWZiNTNlYmM4YjZlOWRmZWVhYmE0MDY4YWIzZmRlZDNmMmRmNjQzOWMxXCIsXCJieXRlc1wiOjExNDAsXCJjb250ZW50X3R5cGVcIjpcImFwcGxpY2F0aW9uL2pzb25cIixcImpvYlwiOlwiSE1NIOqwgOyYqO2YuCDrtoDsgrDtla0g7J6F7ZWtIOykgOu5hFwiLFwibWFuZGF0ZVwiOlwibS0xNzk2NzExNjQ1LWU5ZmNiMTc0XCIsXCJhZ2VudFwiOlwiYW50aWdyYXZpdHlcIn0iLCJzaWduZXIiOiI0ZHlRR1o0QlJ0ZmE3QXE2cDl0blFDVEZTNlJYSEpQbWRqWUhLU01QRDluZCIsInNpZyI6IjVteXNDUGlpYWdXMktaNDE1djhUc2haa1M1RER6SFV1N3J6Vlc5WmV1SjZGRmJpUEJ5QWVxQ0xZb04zM3lWZk5ZMkVNM2ZxcWJTQVdYTjFIZVlKQlFDQmYifSwibyI6ImRpbmdnaTUuZ2l0aHViLmlvL2J1ZHUiLCJzIjoiNjNzOVpwQXB0M1NlQlJINGFLY3lxekFQbmROZ2pNZExHMmk4Zk5mZzkxaTNhZFY5dmd5YjVmUGZqcE04RGlrUHhmR2I1SGRZVVREampzdzd4V3VUdDJ2QyJ9) |
| **지갑 주소 (서명자)** | `7cPEkoicB4Ads1PqZzJ9xUWnJZczUPC6JqNrsNcECoP1` (`dinggi5.github.io/budu/.well-known/budu.json` 등록) |
| **수신자 (판매자)** | `FTJv216m3TxgSpVJK5sr7JfoXCuUB8Wsnmyb4D7Bciww` |
| **금액 / 민트** | `0.06 USDC` (`60,000` base units) · Circle mainnet USDC (`EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`) |
| **온체인 명령 구성** | `ComputeBudget` (`37,500 CU`, `1 µL/CU`) → `SPL Token TransferChecked` → `SPL Memo` (`budu:32cb3ee7352b92c4eff5e8d957f58717:f56452b29998a3b5c7b752affeebb76b`) |
| **조달 영수증 SHA-256** | `c5c474af46ab71db7243ae1fb53ebc8b6e9dfeeaba4068ab3fded3f2df6439c1` (`GET /busan-arrival-brief`, `1,140 bytes`, `antigravity` Ed25519 서명) |
| **온체인 상태** | `finalized`, `err: null`, `26,812 CU`, `slot 478911760` |

### 터미널에서 직접 확인 (`curl`)

```bash
curl -s https://api.mainnet-beta.solana.com -X POST -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"getTransaction","params":["3ehsuMkZ8j31HbCqQGsonXpbNhXUbfXVDnggf7Z6qwMTwzKZ4Bm3AiiH4YvyTcK74SkKV4TN3qFSbJ6Y3dPwBZHu",{"encoding":"jsonParsed","maxSupportedTransactionVersion":0}]}'
```

---

## 2. Solana Mainnet Squads v4 비즈니스 금고 및 온체인 SpendingLimit 실충전

회사 본체 자금을 외부 관리자 지갑(`9N2gLkr…YFt`, 1 of 1 멀티시그)이 통제하는 **Squads v4 온체인 Vault PDA**에 분리 보관하고, 부두 운영 지갑(`7cPEkoi…oP1`)에는 멀티시그 권한 없이 **`0.5 USDC / Day` 온체인 `SpendingLimit`만 부여**한 뒤, 부두 앱(Mainnet)에서 직접 서명·시뮬레이션·충전(`SpendingLimitUse`)을 완료한 실제 Solana Mainnet 기록입니다(상세 설계는 [**Squads v4 온체인 금고**](Squads-v4-Vault)).

| 항목 | 값 |
| :--- | :--- |
| **부두 앱 실충전 TX (`SpendingLimitUse`)** | [`4gpUn2avAM2npiy4rNQRumuj45dnsY9DUdQjsTWdPjjEbMtcLHg7NU3XgaAie4SiqdffPE6xnH9XQAf2sh4ZdDbf`](https://explorer.solana.com/tx/4gpUn2avAM2npiy4rNQRumuj45dnsY9DUdQjsTWdPjjEbMtcLHg7NU3XgaAie4SiqdffPE6xnH9XQAf2sh4ZdDbf) (`0.1 USDC` 충전 · 금고 `0.5 → 0.4` · 부두 `1.94 → 2.04` · `69,175 CU` · `slot 479000239` · `finalized`) |
| **금고 생성 TX (`MultisigCreateV2`)** | [`3BKVFeZ5mF6HNXEyKnPaozi64A9Ncsem4nVWgptDK3gDJDBx6o4gzdi1kim7LD1DZXJzcL7z4UyhSX6NPPtdyung`](https://explorer.solana.com/tx/3BKVFeZ5mF6HNXEyKnPaozi64A9Ncsem4nVWgptDK3gDJDBx6o4gzdi1kim7LD1DZXJzcL7z4UyhSX6NPPtdyung) (`slot 478995998` · `finalized`) |
| **한도 등록 TX (`AddSpendingLimit`)** | [`LD2ztXAtFkz6LSQcfD12dgjdjVa4JQRgKPdeTSM43W4qFzuxbWPE7D4Qu4DfPfHEkA7XRoWAkAYcCYGuRUNSVEL`](https://explorer.solana.com/tx/LD2ztXAtFkz6LSQcfD12dgjdjVa4JQRgKPdeTSM43W4qFzuxbWPE7D4Qu4DfPfHEkA7XRoWAkAYcCYGuRUNSVEL) (`0.5 USDC / Day` · `finalized`) |
| **Squads v4 프로그램** | `SQDS4ep65T869zMMBKyuUq6aD6EgTu8psMjkvj52pCf` |
| **Multisig PDA** | [`FpsmqbghEtSAy6dmm3XsWVgrBDgYGnXL7L6kQh9VaHTn`](https://explorer.solana.com/address/FpsmqbghEtSAy6dmm3XsWVgrBDgYGnXL7L6kQh9VaHTn) (외부 관리자: `9N2gLkr2U7QMh5NVgxkjkNeHUmNzu49Anvnx4FEtkYFt`) |
| **Vault PDA (입금 주소)** | [`ABMXiL9YVVg6k9HN29Qdin9qba9YpTfU66zfExeuoqSB`](https://explorer.solana.com/address/ABMXiL9YVVg6k9HN29Qdin9qba9YpTfU66zfExeuoqSB) |
| **SpendingLimit PDA** | [`APqu4VAUTSwc8osQieHJfT8K7A7ifaXWkvgSidkbTV3z`](https://explorer.solana.com/address/APqu4VAUTSwc8osQieHJfT8K7A7ifaXWkvgSidkbTV3z) (Member & Destination: `7cPEkoicB4Ads1PqZzJ9xUWnJZczUPC6JqNrsNcECoP1`) |

### 터미널에서 직접 확인 (`curl`)

```bash
curl -s https://api.mainnet-beta.solana.com -X POST -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"getTransaction","params":["4gpUn2avAM2npiy4rNQRumuj45dnsY9DUdQjsTWdPjjEbMtcLHg7NU3XgaAie4SiqdffPE6xnH9XQAf2sh4ZdDbf",{"encoding":"jsonParsed","maxSupportedTransactionVersion":0}]}'
```

---

## 3. Devnet Squads v4 비즈니스 금고 및 온체인 SpendingLimit (테스트 기록)

부두 앱의 1클릭 데브넷 테스트 금고 생성 기능으로 실행한 Devnet 기록입니다.

| 항목 | 값 |
| :--- | :--- |
| **생성 · 한도 등록 TX** | [`2AeZpThyMu74ryLdB8c2ydEkbHyUvDSnKm1BSEw7gsw7FjqyVqN69CZa13a8SXg9uhta7xWC8nsbfcz3p57PRop`](https://explorer.solana.com/tx/2AeZpThyMu74ryLdB8c2ydEkbHyUvDSnKm1BSEw7gsw7FjqyVqN69CZa13a8SXg9uhta7xWC8nsbfcz3p57PRop?cluster=devnet) |
| **Squads v4 프로그램** | `SQDS4ep65T869zMMBKyuUq6aD6EgTu8psMjkvj52pCf` |
| **Multisig PDA** | [`GaPH3eSthHPPdZ55btQdq9nWHirM2Q54oXGnhWVQqwuX`](https://explorer.solana.com/address/GaPH3eSthHPPdZ55btQdq9nWHirM2Q54oXGnhWVQqwuX?cluster=devnet) |
| **SpendingLimit PDA** | [`EJVckJ7KQbwbWmVfB1xjUCQ1qvkESbf324SYHE3wFrUq`](https://explorer.solana.com/address/EJVckJ7KQbwbWmVfB1xjUCQ1qvkESbf324SYHE3wFrUq?cluster=devnet) |
| **Vault PDA (입금 주소)** | [`BYkkY28iBHgR1uPkEexWaytn9y8o2uq3CrW1ecz2gaN4`](https://explorer.solana.com/address/BYkkY28iBHgR1uPkEexWaytn9y8o2uq3CrW1ecz2gaN4?cluster=devnet) |
| **온체인 실행 로그** | `MultisigCreateV2` → `MultisigAddSpendingLimit` → Vault USDC ATA `CreateIdempotent` (`err: null`, `finalized`) |

---

## 4. Devnet — x402 AI 에이전트 결제 기록

| 항목 | 값 |
| :--- | :--- |
| **대표 정산 TX** | [`5uBETEMXneBiEx5Qj29Cg8zoR7cMpVg7WAK3Lag3aApygmCrsV7dGmMWWnwxZirp6jVUKcikt21j3Z2qTSNKGdPW`](https://explorer.solana.com/tx/5uBETEMXneBiEx5Qj29Cg8zoR7cMpVg7WAK3Lag3aApygmCrsV7dGmMWWnwxZirp6jVUKcikt21j3Z2qTSNKGdPW?cluster=devnet) |
| **원클릭 웹 검증** | [**부두 웹 검증기에서 확인 →**](https://dinggi5.github.io/budu/#tx=5uBETEMXneBiEx5Qj29Cg8zoR7cMpVg7WAK3Lag3aApygmCrsV7dGmMWWnwxZirp6jVUKcikt21j3Z2qTSNKGdPW&net=devnet&p=eyJtIjp7Im1lc3NhZ2UiOiJ7XCJ2XCI6MSxcImtpbmRcIjpcImJ1ZHUubWFuZGF0ZVwiLFwiaWRcIjpcIm0tMTc5NjY3MDk2Ni1iM2I1YWNmNVwiLFwiY2hhaW5faWRcIjoxMDMsXCJmcm9tXCI6XCI3Y1BFa29pY0I0QWRzMVBxWnpKOXhVV25KWmN6VVBDNkpxTnJzTmNFQ29QMVwiLFwic2lnbmVyX3JvbGVcIjpcIndhbGxldFwiLFwiYWdlbnRcIjpcImFudGlncmF2aXR5XCIsXCJhZ2VudF9rZXlcIjpcIjRkeVFHWjRCUnRmYTdBcTZwOXRuUUNURlM2UlhISlBtZGpZSEtTTVBEOW5kXCIsXCJidWRnZXRcIjpcIjEwMDAwMDAwXCIsXCJkYWlseVwiOlwiNTAwMDAwMFwiLFwic2VsbGVyc1wiOltdLFwiZXhwaXJlc19hdFwiOjE3OTg4MzA5NjYsXCJpc3N1ZWRfYXRcIjoxNzk2NjcwOTY2LFwicHJldlwiOlwibS0xNzk2MjMwNTUzLTk5YWU3YmUwXCIsXCJyZXZva2VkXCI6ZmFsc2V9Iiwic2lnbmVyIjoiN2NQRWtvaWNCNEFkczFQcVp6Sjl4VVduSlpjelVQQzZKcU5yc05jRUNvUDEiLCJzaWciOiIzR213d3BDWWJWcDZGdHJ0TFpFdWtIY1hjOEdOZ203WlhUdDdWUThtUExwMmNINTkzVm9KTnp6cHRwSlVhOVRMVDVwTDhITnloRGRjbUF6UHhvZWlCZUNLIn0sInIiOnsibWVzc2FnZSI6IntcInZcIjoxLFwia2luZFwiOlwiYnVkdS5yZWNlaXB0XCIsXCJjaGFpbl9pZFwiOjEwMyxcInBheW1lbnRfc2lnXCI6XCIzR0FlS05Nd2t1bUVoZE1BeXNOVmpjOVBaUTMzSkxMQ1hFZTN1a3hzNTI2bTlvTFlUblJVeU1WcnlyTGdvQ29CZXBVVk5NODFxazNVWUFGZU5wMjQyVEV3XCIsXCJzZXR0bGVfdHhcIjpcIjV1QkVURU1YbmVCaUV4NVFqMjlDZzh6b1I3Y01wVmc3V0FLM0xhZzNhQXB5Z21DcnNWN2RHbU1XV253eFppcnA2alZVS2Npa3QyMWozWjJxVFNOS0dkUFdcIixcInBheV90b1wiOlwiRnUzRVcyNXFKRVFQcG1DdDk3VXFqQnVFWWRra2tmbXhxVk44UlhKeHE2ZWlcIixcImFtb3VudFwiOlwiNjAwMDBcIixcIm1ldGhvZFwiOlwiR0VUXCIsXCJ1cmxcIjpcImh0dHA6Ly8xMjcuMC4wLjE6NDAyMS9idXNhbi1hcnJpdmFsLWJyaWVmXCIsXCJyZWNlaXZlZF9hdFwiOjE3OTY2NzI0ODUsXCJzaGEyNTZcIjpcIjRkNzgxNDliZjJhZWZmZjFjZDJkNGNjMTlkYjRlZDY2YmYyY2RkY2VmMTU4ZjNiZTYyMzk4NGVkN2I5MTA1NWRcIixcImJ5dGVzXCI6MTE0MCxcImNvbnRlbnRfdHlwZVwiOlwiYXBwbGljYXRpb24vanNvblwiLFwiam9iXCI6XCJITU0g6rCA7Jio7Zi4IOu2gOyCsCDsnoXtla0g7KSA67mEXCIsXCJtYW5kYXRlXCI6XCJtLTE3OTY2NzA5NjYtYjNiNWFjZjVcIixcImFnZW50XCI6XCJhbnRpZ3Jhdml0eVwifSIsInNpZ25lciI6IjRkeVFHWjRCUnRmYTdBcTZwOXRuUUNURlM2UlhISlBtZGpZSEtTTVBEOW5kIiwic2lnIjoiMzJMVXM3YkQ3cjFKYkJUWkszRXh3R21WeDdxdTVWQUE2b0FLVHQzdkgxUjJrVVR1VGdnZUVjRms1dVJFUG1QSmtWa2VZZ0Rlbm1kVlpxSEREVmRuYzJLMSJ9LCJvIjoiZGluZ2dpNS5naXRodWIuaW8vYnVkdSIsInMiOiIzR0FlS05Nd2t1bUVoZE1BeXNOVmpjOVBaUTMzSkxMQ1hFZTN1a3hzNTI2bTlvTFlUblJVeU1WcnlyTGdvQ29CZXBVVk5NODFxazNVWUFGZU5wMjQyVEV3In0) |
| **금액 / 민트** | `0.06 USDC` · Circle devnet USDC (`4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`) |
| **온체인 명령 구성** | `ComputeBudget` → `SPL Token TransferChecked` → `SPL Memo` (`budu:46a255f833d842d2252bb6006cd867de:192f6fdb85a4e9da09e9ad1d0e689197`) |

### 추가 Devnet 결제 기록

| 금액 | 정산 TX (Solana Explorer) | 웹 검증기 |
| :--- | :--- | :--- |
| `0.01 USDC` | [`7sBRWTYe…gffs`](https://explorer.solana.com/tx/7sBRWTYekFK9H3gLKpbZvnE4DMko3nSwuyJs2SQXigSo6fFUwGCxjZvXcDx8o4xKiibn7NVSYnxXFbntYSpgffs?cluster=devnet) | [검증하기](https://dinggi5.github.io/budu/#tx=7sBRWTYekFK9H3gLKpbZvnE4DMko3nSwuyJs2SQXigSo6fFUwGCxjZvXcDx8o4xKiibn7NVSYnxXFbntYSpgffs&net=devnet&p=eyJvIjoiZGluZ2dpNS5naXRodWIuaW8vYnVkdSJ9) |
| `0.01 USDC` | [`a6oSTyKJ…8Cc`](https://explorer.solana.com/tx/a6oSTyKJhnH28tC7FchWqGEH95gSYWyFFbvfHtw8eWQxZeo52Nkx2eQJcSP5PCx3N59NFzPu5PJYYxzF8vVK8Cc?cluster=devnet) | [검증하기](https://dinggi5.github.io/budu/#tx=a6oSTyKJhnH28tC7FchWqGEH95gSYWyFFbvfHtw8eWQxZeo52Nkx2eQJcSP5PCx3N59NFzPu5PJYYxzF8vVK8Cc&net=devnet&p=eyJvIjoiZGluZ2dpNS5naXRodWIuaW8vYnVkdSJ9) |
| `0.05 USDC` | [`24iHeMPx…gMS`](https://explorer.solana.com/tx/24iHeMPxvTbSCX3tyW7dKrCkHN3qLtT1BsyAeNiFKJE3zTCTmiztG91HVRWgfKv7ypugC2RbrZLHQDKtU6JDKgMS?cluster=devnet) | [검증하기](https://dinggi5.github.io/budu/#tx=24iHeMPxvTbSCX3tyW7dKrCkHN3qLtT1BsyAeNiFKJE3zTCTmiztG91HVRWgfKv7ypugC2RbrZLHQDKtU6JDKgMS&net=devnet&p=eyJvIjoiZGluZ2dpNS5naXRodWIuaW8vYnVkdSJ9) |

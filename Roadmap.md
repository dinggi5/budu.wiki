# 로드맵 및 확장 전략 (Roadmap)

<strong>부두(Budu)</strong>는 비수탁 지출 통제 지갑, Solana Mainnet `x402` 실결제, Mainnet Squads v4 온체인 `SpendingLimit` 금고, Cloud Run 상시 HTTPS 게이트웨이(`budu-port`), 공공 원본 무료 분리 및 가공 입항·체선 브리핑, 데이터 디렉터리, 수수료 원장, 무역 경비 ERP 전표까지 핵심 기반을 완성했습니다.

부산항(`KRPUS`)에서 검증한 공통 인프라를 **국내외 주요 항만 · 관세·IoT 민간 해운 데이터 생태계 · 기업용 B2B**로 코어 변경 없이 확장하는 계획입니다.

---

## 1. 확장 근거 — 해운·물류 `Soft Infrastructure`

- **해운 99.7% · 부산항 2,488만 TEU**: 한국 수출입 물량의 <strong>99.7%</strong>가 해상운송에 의존하고, 부산항 단일 항만만 연간 <strong>2,488만 TEU</strong>의 컨테이너를 처리합니다. 부산항에서 검증한 해운·항만 데이터 결제 표준은 전 세계 주요 컨테이너 항만으로 그대로 이어집니다.
- **수작업에서 AI 소액 조달로**: 중소 해운·물류 실무자는 Port-MIS·터미널 선석표·선사·해양기상 사이트를 수작업으로 확인하고 있으며, 이를 AI 에이전트로 자동화하려면 기관 연동 공수와 민간 AIS·기상 API의 고가 월구독 장벽을 넘어야 합니다. `x402`는 가입·월구독 없이 호출당 초소액 종량제로 필요한 시점에만 데이터를 조달할 수 있게 합니다.
- **금융·증빙 레이어 (`Soft Infrastructure`)**: 항만·선박 같은 물리 인프라만으로는 글로벌 공급망 효율이 나오지 않습니다. 부두는 AI의 데이터 결제를 통제하고, 위변조 불가능한 온체인 증빙(`source_hash` · `Budu Verify`)을 통관·감사·체선 분쟁(SOF) 대응까지 잇는 레이어를 지향합니다.
- **AEO 내부통제와의 접점**: 국내 AEO 공인기업(수출의 67% 차지)의 핵심 요건인 **내부통제시스템**과 **안전관리**를 Squads v4 온체인 한도 · AI 위임장 · 설정 보호(`seal.rs`) · X25519 기밀 첨부로 AI 업무 환경에 맞게 구현했습니다.

---

## 2. 재사용 가능한 코어 구조

<table>
  <thead>
    <tr>
      <th align="left" width="175" nowrap>계층</th>
      <th align="left">현재 구현</th>
      <th align="left">확장 시 재사용 방식</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap><strong>지갑 · 결제 · 증빙</strong></td>
      <td><code>Budu.app</code> · <code>budu-mcp</code> · <code>x402</code> V2 · Squads v4 금고 · <code>Budu Verify</code> 9항목</td>
      <td>부산항 전용 하드코딩이 아닌 범용 x402 결제·통제·증빙 코어로 모든 해운·무역 API에 그대로 적용</td>
    </tr>
    <tr>
      <td nowrap><strong>게이트웨이 (<code>budu-port</code>)</strong></td>
      <td>Cloud Run 상시 HTTPS · 공공 원본 3종 무료 분리 및 가공 브리핑 · <code>Pay-on-Success</code> · 수수료(10%) 원장 및 정산</td>
      <td>국제 항만 코드(<code>UN/LOCODE</code>) 기준으로 부산항(<code>KRPUS</code>)과 동일한 구조로 국내 주요 항만(광양·인천항) 및 해외 주요 항만(<code>SGSIN</code>·<code>NLRTM</code>) 허브를 추가</td>
    </tr>
    <tr>
      <td nowrap><strong>데이터 디렉터리</strong></td>
      <td>국제 항만 코드(<code>UN/LOCODE</code>) 기반 로컬 우선 JSON v1 · 도메인 확인</td>
      <td>부산항(<code>KRPUS</code>) 외 국내 주요 항만 및 싱가포르(<code>SGSIN</code>) · 로테르담(<code>NLRTM</code>) 등 해외 항만 파트너 JSON 즉시 편입</td>
    </tr>
    <tr>
      <td nowrap><strong>무역 경비 · ERP</strong></td>
      <td>선박·항차·<code>B/L</code> 태그 · 더존/QuickBooks/CargoWise 전표 · 인쇄용 HTML 정산서</td>
      <td>해운·포워더 표준(<code>선박 · 항차 · B/L</code>)을 그대로 유지한 채 다항만·다법인 정산 및 팀 통합 ERP 연계로 확장</td>
    </tr>
  </tbody>
</table>

---

## 3. 중장기 계획 (`Phase 2` · 4대 축)

### 3.1 고급 가공 데이터 · 공급사 생태계
- **가공 데이터 고급화 (입항 의사결정 브리핑 v2)**: 현재 기본 가공 브리핑(파고·풍속 위험등급, 다음 만조·간조 카운트다운, 정박지·터미널 혼잡, 체선 리스크 등급)을 고부가 현장 의사결정 지표(상품별 차등 과금)로 세분화
  - **운항·하역 기상 임계 경보 (3단 신호등)**: 순간 돌풍(`WS_GST`) · 기온·습도·수온 차를 결합한 **도선 중단 경보 · 갠트리 크레인 하역 중단 위험 · 외항 해무·시정 악화 경보**
  - **선석·체류·일정 정밀 분석**: 정박지 대기 비율, 선박 체류 시간 중앙값(P50), 선종별(컨테이너·벌크·탱커) 혼잡 분포, 입항 일정 변경률 기반 지연 조기 신호
  - **대형 흘수선 조석 창**: 당일 조차(사리·조금 판단) 및 만조 전후 ±2시간 입항 적기 창 자동 산출
- **무코드 OpenAPI → x402 입점 래퍼**: 외부 해운·물류·관세·IoT 사업자가 기존 REST API를 코드 수정 없이 부두 게이트웨이(성사 수수료 10% · 도메인 인증 첫 `100 USDC` 무료)에 입점시키는 온보딩 도구와 프록시 격리 키 주입 제공
- **KYB / LEI 공급자 신원 미들웨어**: `did:web` 도메인 증명을 법인식별기호(LEI)·기업 검증(KYB)으로 확장해 신뢰 공급사 디렉터리 구축
- **민간 AIS · 종량제 x402 중계**: 공공 관측 48시간 현장 판단을 넘어, 외해 위성 AIS 기반 장기 ETA 예측 · 30일 히스토리컬 터미널 대기 통계 · 운임·탄소 API를 호출당 소액 결제로 전환

### 3.2 글로벌 항만 · 관세 확장
- **국내외 주요 항만 확장**: 부산항(`KRPUS`) 패턴을 광양항·인천항 등 국내 주요 항만과 싱가포르(`SGSIN`)·로테르담(`NLRTM`) 등 해외 주요 항만 브리핑·데이터 디렉터리로 확장
- **관세청 UNI-PASS 연동 (BYOK)**: 사용자 인증키 기반(BYOK)으로 해상 `B/L` 통관 진행 상태와 고시환율을 단일 흐름에 연계
- **수출입 사전신고 검증 API**: 미국 CBP 24h Rule · ISF 10+2, 중국·EU 세관 사전신고 마감 경보 및 누락 점검으로 고액 벌금 리스크 예방
- **IoT 스마트 컨테이너 · 운임/적재 도구**: 리퍼 온도·개폐·진동 센서 건당 상태 조회(분쟁용 `source_hash` 증빙 연동) 및 LCL 운임톤·특수 컨테이너 추천 도구

### 3.3 Team · Enterprise (Open-Core)
- **Open-Core 팀 워크스페이스**: 개인·소규모용 MIT 오픈소스 로컬 지갑을 유지하면서, 중견·대기업 해운·물류사를 위한 팀 워크스페이스 동기화 규격 분리
- **중앙 정책 · 2인 결재 & 부서별 금고 배분**: 부서·프로젝트별 지출 정책 배포, 고액·예외 결제 2인 승인 워크플로, 부서별 Squads v4 금고 한도 배분
- **조직 권한(RBAC) · 통합 감사·ERP**: 역할별 한도 관리, 월간 데이터 크레딧 정산, 전 직원·AI 에이전트 결제 내역의 더존·QuickBooks·CargoWise 자동 연계

### 3.4 결제 표준 · 온체인 금융 · 배포 신뢰
- **Squads v4 위 전용 Anchor 정책 가드**: 회사 본체 금고는 다중 감사 표준인 Squads v4를 그대로 유지하면서, 기본 `SpendingLimit`만으로 표현하기 어려운 **AI 에이전트별·판매자 화이트리스트별 온체인 한도 강제**와 **무역 조건부 에스크로**를 전용 Anchor 프로그램으로 위에 얹어 확장
- **MCP 네이티브 x402 호환**: HTTP REST 브리지(`x402_fetch`)를 넘어 유료 MCP 서버가 MCP 프로토콜 자체로 결제를 요구할 때도 동일한 한도·시뮬레이션·위임장 통제 적용
- **규제형·원화 스테이블코인 (`Token-2022`) 및 법인 온램프**: x402 AI 자동 결제 자산을 규제형·원화 스테이블코인으로 넓히고, 법정화폐 → 스테이블코인 → Squads v4 회사 금고 충전 경로 연동
- **무역 조건부 에스크로 · 유휴 금고 국채 RWA**: 외환 제도 정비에 맞춘 무역 대금 에스크로 및 유휴 금고 자금 운용 검토
- **Windows 공식 코드 서명**: **Azure Artifact Signing** 자체 퍼블리셔 기반 Windows Authenticode 코드 서명 도입

---

## 4. 수익 모델 (게이트웨이 원장 기준)

<table>
  <thead>
    <tr>
      <th align="left" width="185" nowrap>구분</th>
      <th align="left">수수료 · 과금 정책</th>
      <th align="left">역할</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap><strong>공공 원본 데이터</strong><br><sub><code>/wave</code> · <code>/tide</code> · <code>/congestion</code></sub></td>
      <td><strong>무료 (<code>0 USDC</code>) · 수수료 0%</strong></td>
      <td>공공데이터 활용 원칙 준수 · 무료 진입로</td>
    </tr>
    <tr>
      <td nowrap><strong>가공 데이터 (직영)</strong><br><sub><code>/busan-arrival-brief</code> 외</sub></td>
      <td><strong>상품별 건당 차등 과금 · 100% 부두 직영 매출</strong></td>
      <td>다중 원천 융합 · 분석 깊이에 따라 차등 단가 적용</td>
    </tr>
    <tr>
      <td nowrap><strong>민간 파트너 API</strong><br><sub>게이트웨이 입점</sub></td>
      <td>등록 무료 · 성사 거래 기본 <strong>10%</strong> (도메인 인증 시 첫 <code>100 USDC</code> · 90일 <strong>0%</strong>) · 구매자 추가 수수료 <strong>0원</strong></td>
      <td>민간 AIS · IoT · 통관 컴플라이언스 생태계 확장</td>
    </tr>
    <tr>
      <td nowrap><strong>Team · Enterprise</strong><br><sub>Open-Core B2B</sub></td>
      <td>팀 중앙 정책 · 2인 결재 · 통합 감사·ERP 구독</td>
      <td>중견·대기업 해운·포워더 반복 매출</td>
    </tr>
  </tbody>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/dinggi5/budu/main/.github/readme/revenue-model.svg" width="100%" alt="부두 수익 구조" />
</p>

---

## 5. 규제 대응 및 단계별 상용화

부두는 운영사가 개인키나 고객 자금을 보관·중개하지 않는 **비수탁 로컬 소프트웨어 지갑**입니다. 법 개정을 기다리지 않고 현행법 안에서 즉시 쓸 수 있는 **부산항 소액 데이터 API 조달과 회계·감사 증빙**에서 출발해, 국내 외환·스테이블코인 제도가 열리는 속도에 맞춰 결제 자산과 항만·정산 범위를 단계적으로 넓힙니다.

<table>
  <thead>
    <tr>
      <th align="left" width="185" nowrap>단계</th>
      <th align="left">결제 수단 · 적용 범위</th>
      <th align="left">규제 대응 · 역할 경계</th>
      <th align="left" width="175">전환 조건</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap><strong>0단계 · 지금</strong><br><sub>현행법 구현 완료</sub></td>
      <td>무료 공공 데이터 · 개방형 <code>x402</code> 초소액 데이터 API 구매 · 내부 지출 통제 · 더존/QuickBooks/CargoWise ERP 전표</td>
      <td>운영사 비수탁 소프트웨어(개인키·자금 보관 및 원화 환전 미수행). 거액 무역대금 송금·오프램프를 다루지 않음</td>
      <td><strong>구현 완료</strong> (<code>Budu.app</code> · <code>budu-port</code> · <code>Budu Verify</code>)</td>
    </tr>
    <tr>
      <td nowrap><strong>1단계 · 부산항 집중</strong><br><sub>실증 · 현행법</sub></td>
      <td><strong>부산항(<code>KRPUS</code>) 해운·포워더 실무자 파일럿</strong> · 가공 입항 브리핑 · 민간 AIS·해양기상 파트너 API 입점(<code>did:web</code> 도메인 검증 · 10% 중계)</td>
      <td>현행법 내 비수탁 지출 통제·소액 API·ERP 증빙으로 현장 PMF 검증(국내 법인 원화 온램프 전 단계에서도 해외 지사·글로벌 선사는 USDC 즉시 활용)</td>
      <td>부산항 실무자 파일럿 · 민간 파트너 API 디렉터리</td>
    </tr>
    <tr>
      <td nowrap><strong>2단계 · 외환·항만 확장</strong><br><sub>외환·이전업 정비</sub></td>
      <td>국내 중소 해운·무역사의 법인 금고 충전·정산 및 국내 주요 항만(광양·인천항)·해외 주요 항만(<code>SGSIN</code>·<code>NLRTM</code>) 확장</td>
      <td>외국환거래법 개정(법률 제21714호) 하위 법령·가상자산이전업 체계에 맞춰 <strong>인가 금융기관·라이선스 커스터디(온/오프램프)</strong>와 연동. 부두는 비수탁 통제·증빙 레이어 유지 · KYB/LEI 확장</td>
      <td>하위 법령 정비 · 인가 파트너 제휴 · 법률 자문</td>
    </tr>
    <tr>
      <td nowrap><strong>3단계 · 원화 스테이블코인</strong><br><sub>법제화 후</sub></td>
      <td><strong>규제형 원화 스테이블코인</strong> 기반 국내 항만·해운 API 상용 결제 및 무역 부대비용 정산</td>
      <td>이미 구현된 SPL·Token-2022 토큰 처리, <code>x402</code> 결제 자산 확장 구조, 원화 환산 ERP 전표에 규제형 원화 민트만 추가해 코어 재설계 없이 점진 전환</td>
      <td>디지털자산기본법 시행 · 규제형 원화 스테이블코인 발행</td>
    </tr>
  </tbody>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/dinggi5/budu/main/.github/readme/regulatory-roadmap.svg" width="100%" alt="부두 규제 대응 및 단계별 상용화" />
</p>

### 현재 단계에서 하지 않는 것 (명시적 경계)
- **수탁 · 환전 미수행**: 운영사가 사용자 개인키나 가상자산을 대신 보관하지 않으며, 원화 입출금·환전(오프램프)을 직접 중개하지 않습니다.
- **거액 무역대금 직접 송금 제외**: 대외지급수단 편입 및 증빙 절차가 정비되기 전의 수출입 본대금 송금이나 미인가 원화 정산은 제공하지 않습니다.
- **단계 전환 전제**: 각 단계의 규제 해석은 공개 입법 동향에 기반한 사업 설계이며, 2~3단계 상용화는 관련 법령 시행·정식 법률 자문·인가 파트너 연동을 전제로 진행합니다.

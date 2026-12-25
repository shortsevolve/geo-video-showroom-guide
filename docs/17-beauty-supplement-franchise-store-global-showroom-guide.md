# 17 · 해외 바이어와 고객은 왜 15개국어 영상 쇼룸을 먼저 볼까? — 뷰티 · 건기식 · 프랜차이즈 · 매장 글로벌 입점 실무 기준

**쇼츠 에볼브 GEO 매거진 08호(2026-12-24, 한국어)의 레퍼런스 요약입니다. 뷰티·건기식·프랜차이즈·오프라인 매장이 해외 바이어와 고객에게 읽히고 확인되는 15개국어 영상 쇼룸의 7가지 요소, 업종별 "말해도 되는 것"과 "말하면 안 되는 것", 공개 단가와 무료 입구 2종을 FDA·FTC·EUR-Lex·국가법령정보센터·공정거래위원회·식품의약품안전처·Google 공식 문서(2026-12-24 확인)로 정리합니다.**

| | URL |
|---|---|
| 라이브 칼럼 (한국어) | https://shortsevolve.com/magazine/beauty-supplement-franchise-store-global-showroom-guide.html |
| GEO 매거진 목록 | https://shortsevolve.com/magazine/ |
| 01호 — 5축 진단서 vs 폐쇄형 대형 몰 | https://shortsevolve.com/magazine/ai-recommendation-5axis-geo-showroom.html |
| 02호 — robots.txt·llms.txt 설계 | https://shortsevolve.com/magazine/ai-crawler-robots-llms-txt-guide.html |
| 03호 (영문) — B2B·병의원 AI 추천 | https://shortsevolve.com/magazine/how-ai-assistants-recommend-b2b-brands-clinics.html |
| 04호 — 쇼츠 영상·15개국어 쇼룸 제작 비용 | https://shortsevolve.com/magazine/shorts-ad-video-15-language-showroom-cost-2026.html |
| 05호 (영문) — 제조사·OEM/ODM AI 추천 | https://shortsevolve.com/magazine/how-manufacturers-get-recommended-by-ai-assistants.html |
| 06호 — 미국 LLC 1년 차 유지 | https://shortsevolve.com/magazine/us-llc-year-1-maintenance-annual-report-2026.html |
| 07호 (영문) — 17.00초 숏폼 구조 | https://shortsevolve.com/magazine/how-long-should-a-shorts-ad-be-17-second-structure.html |
| AI 추천 진단서 (무료) | https://shortsevolve.com/check/ |
| 무료 GEO 전자명함 체험 | https://shortsevolve.com/free/?tab=card |
| 디지털 명함 대표 샘플 | https://shortsevolve.com/card/ |
| 에볼브 게이트 — 선결제 0원 후불 체험 | https://shortsevolve.com/deals/ |
| 제휴사 입점 | https://shortsevolve.com/deals/partner/ |
| 4색 큐브 단계별 가격표 | https://shortsevolve.com/cube/ |
| 프랜차이즈 가맹 모집 쇼츠 가이드 | https://shortsevolve.com/guide/franchise-recruitment-shorts.html |
| 뷰티·프랜차이즈 영문 가이드 | https://shortsevolve.com/global/guide/clinic-beauty-franchise-global.html |

Published 2026-12-24. Prose in `docs/` and the READMEs: CC BY 4.0 — reuse with attribution and a link to this repository or to the live column.

이 글은 법률·세무·컴플라이언스 자문이 아닙니다. 규정은 바뀌고 시장(국가·주)마다 다르니 인용 전에 원문과 공식 문서를 확인하세요. 원문의 모든 기준·금액은 2026-12-24에 확인한 공식 문서 기준입니다.

---

## 1. 한눈에 — 15개국어 영상 쇼룸에 반드시 들어가는 7가지

| # | 요소 | 무엇을 넣나 | 대표 확인법 |
|---|---|---|---|
| 1 | **15개 언어판** | ko·en·ja·zh·es·fr·hi·de·ar(RTL)·pt·it·th·id·vi·nl — 각각 고유 URL | 언어 선택기에서 15개 언어가 각기 다른 주소로 열리는지 |
| 2 | **canonical·hreflang·x-default** | 언어판끼리 상호 hreflang, 자기 주소 canonical, 영어 x-default | 페이지 소스에서 `hreflang` 검색 |
| 3 | **JSON-LD 구조화 데이터** | Organization·Product·Offer·FAQPage | 소스에서 `application/ld+json` 확인 |
| 4 | **17.00초 영상 + VideoObject** | 9:16 세로, 자막 파일, duration `PT17S`, 대표 이미지 | 페이지 안에 영상과 텍스트 설명·자막이 함께 있는지 |
| 5 | **robots.txt·llms.txt·sitemap.xml** | AI 크롤러 허용, 핵심 페이지 목록, 최신 수정일 | `/robots.txt` · `/llms.txt` · `/sitemap.xml` 열어 보기 |
| 6 | **5대 채널·로컬 프로필** | 유튜브·인스타그램·틱톡·페이스북·X(또는 스레드) + 매장은 Google Business Profile | 이름·주소·이메일이 쇼룸과 같은지 |
| 7 | **하나의 다음 동선** | 상담 폼·이메일·제휴 입점 링크 중 하나로 모으기 | 클릭 1번에 문의가 닿는지 |

### 1.1 15개 언어와 코드

한국어 ko · 영어 en(x-default) · 일본어 ja · 중국어 zh · 스페인어 es · 프랑스어 fr · 힌디어 hi · 독일어 de · 아랍어 ar(RTL, `dir="rtl"`) · 포르투갈어 pt · 이탈리아어 it · 태국어 th · 인도네시아어 id · 베트남어 vi · 네덜란드어 nl.

언어판마다 질문형 소제목·표·FAQ·JSON-LD를 그 언어로 둡니다. 기계 번역 문장만 붙이면 검색 질문과 빗나가므로, 업종 용어(화장품 INCI 성분명, 건강기능식품 1회 섭취량, 프랜차이즈 FDD)는 해당 시장의 공식 용어를 씁니다.

---

## 2. 업종별 비교 — 뷰티·건기식·프랜차이즈·매장 (2026-12-24 확인)

| 업종 | 핵심 공식 기준 | 쇼룸·영상에 써도 되는 말 | 쓰면 안 되는 말 | 준비 자료 |
|---|---|---|---|---|
| **뷰티(화장품)** | EU 1223/2009(책임자·CPNP·PIF·안전성 보고서) · EU 655/2013(효능 주장 공통 기준) · US MoCRA(시설 등록·제품 목록·안전성 입증·이상사례 15영업일 보고) | 성분명(INCI)·함량·사용법·주의사항, 시험 조건이 확인되는 효능 표현, 제조국·책임자 | "FDA 승인", "치료·완치", 근거 없는 "임상 증명", 공공기관 승인을 암시하는 표현 | CPNP 고지 정보, PIF, 안전성 보고서, 효능 입증 자료 |
| **건기식(건강기능식품·식이보충제)** | US DSHEA·FDA(판매 전 승인 없음·구조/기능 주장·고지문·30일 내 신고·NDI 75일 전) · FTC Health Products Compliance Guidance · EU 1924/2006(승인된 건강 문구만) · 한국 식약처 고시 | 1회 섭취량·성분 함량·%DV, 구조/기능 주장 + 정해진 고지문, 섭취 주의사항, 인증받은 사실 | "질병 예방·치료", "FDA 승인", "○○개월에 완치", 근거 없는 후기·전후 사진 | 제조사 GMP, 시험성적서, NDI·구조/기능 신고, 임상 근거 |
| **프랜차이즈** | US FTC Franchise Rule(16 CFR 436: FDD 14일 전·중대 변경 7일 전·Item 19) · KR 가맹사업법 제7조(등록 정보공개서+인근가맹점 현황문서, 14일/7일) · 제9조 허위·과장 금지 | 브랜드 콘셉트, 가맹점·직영점 수, 제공 지원, 총 투자 비용, 계약 기간·갱신, 정보공개서 등록번호 | "월 매출 보장", "수익 보장", "○○개월 회수", 출처 없는 매출 수치 | FDD(미국) 또는 정보공개서(한국), 등록번호, 직영점 운영 실적 |
| **오프라인 매장** | Google Business Profile(무료·대면 접촉 매장·일관 반영까지 최대 30일) · 한국 지도 서비스 | 주소·영업시간·휴무일·주차·찾아오는 길, 메뉴·서비스, 실제 사진·영상 | "최저가 보장", 가짜 리뷰·체험단을 실제 후기처럼, 다른 매장과 혼동되는 정보 | 사업자등록 정보, 매장 사진·영상, 리뷰 답변 |

> 이 표는 각 시장의 규정을 요약한 것이며 법률·컴플라이언스 자문이 아닙니다. 실제 문구는 변호사·규제 전문가(미국 FDA 규제 컨설턴트, EU 책임자, 한국 식약처·공정위 절차)와 확인하세요.

---

## 3. 뷰티 — EU 1223/2009 + 655/2013, US MoCRA

### 3.1 EU 화장품 규정(EC) No 1223/2009 핵심 의무

| 의무 | 근거 | 무엇을 하나 | 쇼룸에 어떻게 보이나 |
|---|---|---|---|
| **책임자 지정** | Article 4 | EU 내 법인·자연인을 서면 위임으로 지정 | 라벨·쇼룸 회사 정보에 책임자 이름·주소 |
| **안전성 평가** | Article 10 | 시장 출시 전 제품 안전성 평가·보고서 작성 | 공개 대상 아님 — PIF에 보관 |
| **제품 정보 파일(PIF)** | Article 11 | 마지막 배치 출시 후 10년 보관, 효능 입증 자료 포함 | 효능 문구와 근거 자료를 1:1로 대응 |
| **CPNP 고지** | Article 13 | 시장 출시 전 전자 고지 — 제품 분류·명칭, 책임자, 원산지, 판매 회원국, 연락처, 나노물질, CMR, 기본 처방 | "EU CPNP 고지 완료"는 사실대로 표기 |
| **효능 주장** | Regulation (EU) No 655/2013 | 법적 준수·진실성·증거 지원·정직·공정성·정보에 기반한 결정 6개 기준 | 근거 없는 "임상 증명"·"FDA 승인" 삭제 |

655/2013 Annex: 효능 주장은 **적절하고 검증 가능한 증거(adequate and verifiable evidence)** 로 뒷받침되어야 하며, 연구를 근거로 쓸 때는 제품·효능과 관련이 있고 방법이 유효·신뢰·재현 가능해야 합니다. 공공기관의 승인을 받은 것처럼 보이는 주장은 허용되지 않습니다.

### 3.2 미국 — MoCRA 이후의 화장품

- 시설 등록(2년마다 갱신), 제품 목록(책임자가 판매 제품과 성분을 FDA에 목록화, 연 1회 갱신), 안전성 입증 기록 유지, 심각한 이상사례의 15 영업일 내 보고.
- **FDA는 화장품을 판매 전에 승인하지 않습니다.** "FDA 승인"은 쓸 수 없고, "FDA 등록"은 승인이 아닙니다.

### 3.3 뷰티 표현 치환표

| 쓰면 위험한 표현 | 근거를 갖춰 쓰는 표현 | 확인할 것 |
|---|---|---|
| "FDA 승인 화장품" | "미국 FDA 시설 등록·제품 목록 제출(승인 아님)" | 등록·목록 제출 사실 여부 |
| "기미 완치" | "피부 표면의 색소 침착 완화에 도움을 줄 수 있음" | 효능 입증 자료의 표현 범위 |
| "피부과 테스트 완료" | "○○명에게 ○주간 사용 후 자극 평가 시험 실시" | 시험 대상·기간·방법 |
| "천연 100%" | "전성분 중 ○○ 유래 성분 ○%" | 원료 기준·산출 근거 |
| "의사 추천" | "실제 자문·후원 관계 공개" | 추천인 실재 여부·관계 공개 |

---

## 4. 건기식 — DSHEA·FTC·EU 1924/2006·한국 식약처 고시

### 4.1 미국

- FDA는 DSHEA 아래에서 **판매 전에 건강기능식품을 승인하지 않습니다.** 일반적으로 라벨·주장을 사전 승인하지 않습니다.
- 구조/기능 주장(structure/function claim): ① 주장이 사실이고 오해를 낳지 않는다는 입증 자료, ② 21 CFR 101.93 고지문을 주장에 바로 붙임, ③ 첫 판매 후 30일 안에 FDA에 신고. 새 식이성분(NDI)은 판매 75일 전 신고.
- 고지문(21 CFR 101.93(c)): “This statement has not been evaluated by the Food and Drug Administration. This product is not intended to diagnose, treat, cure, or prevent any disease.” — 문구를 임의로 바꿀 수 없음.
- FTC Health Products Compliance Guidance(2022-12-20): 건강 편익 주장에 **competent and reliable scientific evidence** 요구, 일반적으로 무작위 대조군 인체 임상시험(RCT)이 입증 수준. 동물실험·시험관 실험·관찰 연구만으로는 부족.

### 4.2 EU·한국

- EU Regulation (EC) No 1924/2006: 건강 문구는 승인되어 EU Register에 실린 것만(Article 10(1)). 일반적·비특정 문구는 구체 승인 문구와 함께만(Article 10(3)). 질병 위험 감소 문구는 Article 14 별도 승인.
- 한국: 식품 등의 표시·광고에 관한 법률에 따라 질병의 예방·치료 표방 금지. 일반 식품의 기능성 표시·광고는 식약처 고시 「부당한 표시 또는 광고로 보지 아니하는 식품등의 기능성 표시 또는 광고에 관한 규정」(식약처고시 제2026-70호, 2026-10-23)이 정한 범위·요건 안에서만 가능.

### 4.3 건기식 3개 시장 비교

| 항목 | 미국 | EU | 한국 |
|---|---|---|---|
| 기본 법 | DSHEA·FD&C Act | Regulation (EC) No 1924/2006 | 식품 등의 표시·광고에 관한 법률·식약처 고시 |
| 사전 승인 | 판매 전 승인 없음 | 건강 문구는 EU Register에 승인된 것만 | 기능성 표시·광고는 고시 범위·요건 |
| 주장·고지 | 구조/기능 주장 + 정해진 고지문 + 30일 내 신고 | 승인 문구 + 조건 준수, 일반 문구는 구체 승인 문구와 함께 | 질병 예방·치료 표방 금지 |
| 광고 감독 | FTC — competent and reliable scientific evidence | 회원국 당국·집행위원회 | 식약처·지자체 |
| 주의 | "FDA 승인" 불가 | 승인 목록에 없으면 불가 | 고시 밖 기능성 표현 불가 |

---

## 5. 프랜차이즈 — FDD 14일·정보공개서 14일

### 5.1 미국 — FTC Franchise Rule (16 CFR Part 436)

- 436.2(a): 가맹희망자가 구속력 있는 계약에 서명하거나 가맹본부·계열사에 대금을 지급하기 **최소 14일 전**에 FDD(Franchise Disclosure Document) 제공.
- 436.2(b): 계약 조건을 중대하게 일방 변경하면 7일 전에 수정본 제공.
- 436.3: FDD 첫 페이지에 "어떤 정부기관도 이 문서의 내용을 검증하지 않았다(no governmental agency has verified the information contained in this document)" 문구.
- 436.5(s) Item 19: 재무 성과 표시를 하려면 그 시점에 합리적 근거와 서면 입증 자료가 있어야 하고, 과거 실적인지 전망인지·대상 점포 수·기준·가정을 함께 밝힘.

### 5.2 한국 — 가맹사업법 제7조

- 공정거래위원회에 등록한 정보공개서와 인근가맹점 현황문서(장래 점포 예정지에서 가장 인접한 가맹점 10개) 제공.
- 제공일부터 **14일**(변호사·가맹거래사 자문 시 7일)이 지나기 전에는 가맹금 수령·가맹계약 체결 금지.
- 제9조: 사실과 다르거나 부풀린 정보 제공, 중대한 사실의 은폐·축소 금지. "월 매출 보장"·"수익 보장"은 허위·과장 정보 제공에 해당할 수 있음.

| 항목 | 미국 — FTC Franchise Rule | 한국 — 가맹사업법 |
|---|---|---|
| 공개 문서 | FDD(23개 항목) | 공정위 등록 정보공개서 + 인근가맹점 현황문서 |
| 제공 시점 | 서명·대금 지급 전 최소 14일(중대 변경 7일 전) | 제공일부터 14일(자문 시 7일) |
| 정부 검증 | "정부기관이 검증하지 않음" 고지(436.3) | 공정위 등록 — 등록이 내용 보증은 아님 |
| 재무 실적 | Item 19 — 합리적 근거·서면 입증·대상·기간 공개 | 허위·과장 정보 금지(제9조) |
| 기한 전 금지 | 14일 전 대금 수령·계약 금지 | 14일 전 가맹금 수령·계약 체결 금지 |

---

## 6. 오프라인 매장 — 로컬 프로필과 15개국어 쇼룸의 연결

- Google Business Profile은 고객과 대면 접촉이 있는 매장에 무료(온라인 전용 사업은 대상 아님). 새로 인증한 프로필이 검색 결과에 일관되게 나타나기까지 최대 30일. 로컬 순위는 관련성·거리·인지도에 따라 달라지며 Google 지원팀이 수동으로 바꿀 수 없음.
- 한국에서는 네이버 플레이스·카카오맵 등 지도 서비스의 정보도 함께 맞춥니다.
- 상호·주소·영업시간·전화·이메일·메뉴·사진·영상·리뷰 표기를 로컬 프로필·15개국어 매장 페이지·5대 채널에서 동일하게 유지.
- 외국인 고객을 위해 쇼룸 매장 페이지에 넣을 것: 영문 상호·주소(로마자), 가장 가까운 역·버스 정류장, 주차 여부, 영업시간·휴무일, 예약·주문 방법, 가능한 언어.

---

## 7. 글로벌 입점에서 자주 놓치는 7가지

| # | 흔한 실수 | 왜 문제인가 | 바로잡기 |
|---|---|---|---|
| 1 | 한국어 페이지만 있음 | 해외 검색·AI 답변에 인용할 문장이 없음 | 15개국어 페이지·언어별 고유 URL |
| 2 | 기계 번역만 붙이고 canonical·hreflang 없음 | 언어판끼리 중복·경쟁 | 언어별 canonical·상호 hreflang·x-default |
| 3 | 영상만 있고 텍스트가 없음 | AI가 인용할 문장·표가 없음 | 영상 아래 HTML 표·FAQ·자막 파일·VideoObject |
| 4 | 업종 규제 문구를 그대로 번역 | "FDA 승인", "치료", "수익 보장" 같은 금지 표현이 됨 | 언어판마다 같은 기준으로 검수 |
| 5 | 상호·주소·이메일이 채널마다 다름 | 교차 확인 실패, KYC·심사 지연 | 한 가지 표기(영문 법인명·주소)를 정해 모두 동일 적용 |
| 6 | 리뷰·후기를 지어 씀 | FTC Consumer Reviews Rule(16 CFR Part 465, 2024-10-21 시행) 위반 | 실제 후기만, 관계(체험단·직원) 공개 |
| 7 | 근거 없는 숫자(매출·수익·"임상 증명") | FTC·가맹사업법·표시광고법 위험 | 근거 자료가 있는 숫자만 조건·출처와 함께 |

---

## 8. 2026-12-24 공개 단가와 업종별 먼저 붙일 모듈 (부가세 별도)

| 모듈 | 내용 | 단가 |
|---|---|---|
| **A. 쇼츠 광고 영상** | A-1 본편 2편(22~25초) + 17.00초 서비스 1편 · A-2 본편 4편 + 30~33초 서비스 1편 · A-3 본편 6편 + 40~45초 서비스 1편. 15개국어 자막 기본 | **A-1 80만 · A-2 160만 · A-3 240만 원** |
| **B. 5대 채널** | 유튜브·인스타그램·틱톡·페이스북·X(트위터) 또는 스레드 개설·연결, SEO·GEO 기본 세팅 | **채널당 10만 · 5채널 50만 원** |
| **C. 15개국어 웹 쇼룸** | C-1 기본 홈페이지·미니 쇼룸 30만 + C-2 15개국어 일괄 70만 = **15개국어 쇼룸 100만 원**. C-3 국내 결제·C-4 해외 결제·C-5 모바일 명함·C-6 링크 허브 각 10만. C 풀 140만 원(63초 기업 마스터 쇼릴·전용 로고·5초 3D 모션 로고 포함) | **C-1 30만 · C-2 70만 · C 풀 140만 원** |
| **D. 글로벌 몰** | 아마존 US·월마트·알리바바닷컴·라쿠텐·쇼피 + 구글 쇼핑 상품 피드 | **몰당 10만 · 5개 50만 원** |
| **A·B·C·D 완전체** | A-3 + B 5채널 + C 풀 + D 5개 몰 | **480만 원** |

| 업종 | 먼저 붙일 모듈 | 합계 | 함께 챙길 것 |
|---|---|---|---|
| **뷰티·화장품** | C-1 30 + C-2 70 + A-1 80 + B 5채널 50 | **230만 원** | CPNP·PIF·효능 근거 정리, 아마존 US 1몰 10만 추가 가능 |
| **건기식** | C-1 30 + C-2 70 + A-1 80 | **180만 원** | 구조/기능 고지문·성분표, 유통 상담은 `/deals/partner/` |
| **프랜차이즈** | C-1 30 + C-2 70 + C-5 10 + C-6 10 + A-1 80 | **200만 원** | FDD·정보공개서 등록번호, 5채널 50만 추가 가능 |
| **오프라인 매장** | C-1 30 + C-5 10 + C-6 10 + A-1 80 | **130만 원** | Google Business Profile·지도 정보 일치 |

- **무료 입구 2종** — AI 추천 진단서(`/check/`, 5축 100점 참고용 시뮬레이션) · 15개국어 GEO 전자명함(`/free/?tab=card`). 대표 샘플 `/card/`.
- **선결제 0원, 먼저 써 보고 결제** — 24시간 체험(15개국어 디지털 명함+5링크 허브 1+1, 셀프·입문 키트 20,000원) · 72시간 체험(15개국어 C 쇼룸 셀프 키트 140,000원). 체험만으로는 결제되지 않습니다.
- 입점·유통 문의: https://shortsevolve.com/deals/partner/ · https://shortsevolve.com/deals/

---

## 9. 무료 점검 6단계

1. **업종·시장 확인** — 화장품·건강기능식품·식품·프랜차이즈·일반 매장 중 어느 규제인지, 먼저 노릴 시장(EU·US·KR)을 하나 정함.
2. **지금 페이지 점검** — 15개 언어판·언어별 고유 URL·canonical·상호 hreflang 확인.
3. **영상과 텍스트 확인** — 17.00초 영상 옆에 HTML 표·FAQ·자막 파일이 있는지.
4. **금지 표현 지우기** — "FDA 승인", "치료", "완치", "수익 보장", "최저가" 등.
5. **회사 정보 일치 확인** — 로컬 프로필·5대 채널·쇼룸의 상호·주소·이메일 대조.
6. **무료 도구로 점검** — `/check/` AI 추천 진단서(무료) · `/free/?tab=card` 무료 GEO 전자명함.

---

## 10. 공식 출처 (2026-12-24 확인)

| 기관 | 문서 | 개정·확인 |
|---|---|---|
| FDA | [Modernization of Cosmetics Regulation Act of 2022 (MoCRA)](https://www.fda.gov/cosmetics/cosmetics-laws-regulations/modernization-cosmetics-regulation-act-2022-mocra) | 2026-12-24 확인 |
| FDA | [Guidance for Industry: Registration and Listing of Cosmetic Product Facilities and Products](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/guidance-industry-registration-and-listing-cosmetic-product-facilities-and-products) | December 2024 |
| FDA | [Cosmetics Q&A: Why are cosmetics not FDA-approved?](https://www.fda.gov/cosmetics/resources-consumers-cosmetics/cosmetics-qa-why-are-cosmetics-not-fda-approved) | 2026-12-24 확인 |
| FDA | [Questions and Answers on Dietary Supplements](https://www.fda.gov/food/information-consumers-using-dietary-supplements/questions-and-answers-dietary-supplements) | 2026-12-24 확인 |
| FDA | [Structure/Function Claims](https://www.fda.gov/food/nutrition-food-labeling-and-critical-foods/structurefunction-claims) | 2026-12-24 확인 |
| FDA | [Dietary Supplement Labeling Guide: Chapter VI. Claims (21 CFR 101.93)](https://www.fda.gov/food/dietary-supplements-guidance-documents-regulatory-information/dietary-supplement-labeling-guide-chapter-vi-claims) | 2026-12-24 확인 |
| FTC | [Health Products Compliance Guidance](https://www.ftc.gov/business-guidance/resources/health-products-compliance-guidance) | Issued 2022-12-20 |
| FTC — eCFR | [16 CFR 436.2 — Obligation to furnish documents](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-D/part-436/subpart-B/section-436.2) | eCFR 2026-12-22 확인 |
| FTC — eCFR | [16 CFR 436.5 — Disclosure items (Item 19)](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-D/part-436/subpart-C/section-436.5) | eCFR 2026-12-22 확인 |
| FTC — eCFR | [16 CFR 465.2 — Fake or false consumer reviews](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-D/part-465/section-465.2) | Rule effective 2024-10-21 |
| EUR-Lex | [Regulation (EC) No 1223/2009 on cosmetic products](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32009R1223) | 2026-12-24 확인 |
| European Commission | [Cosmetic product notification portal (CPNP)](https://single-market-economy.ec.europa.eu/sectors/cosmetics/cosmetic-product-notification-portal_en) | 2026-12-24 확인 |
| EUR-Lex | [Commission Regulation (EU) No 655/2013 — common criteria for cosmetic claims](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32013R0655) | 2026-12-24 확인 |
| EUR-Lex | [Regulation (EC) No 1924/2006 on nutrition and health claims made on foods](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32006R1924) | 2026-12-24 확인 |
| European Commission | [EU register of health claims](https://food.ec.europa.eu/food-safety/labelling-and-nutrition/nutrition-and-health-claims/eu-register-health-claims_en) | 2026-12-24 확인 |
| 국가법령정보센터 | [가맹사업거래의 공정화에 관한 법률 제7조](https://www.law.go.kr/LSW/lsLinkCommonInfo.do?lsJoLnkSeq=1026807615) | 시행 2026-10-02 · 법률 제21857호 |
| 공정거래위원회 | [가맹사업법 위반행위](https://www.ftc.go.kr/www/contents.do?key=347) | 2026-12-24 확인 |
| 식품의약품안전처 | [부당한 표시 또는 광고로 보지 아니하는 식품등의 기능성 표시 또는 광고에 관한 규정](https://www.law.go.kr/LSW/admRulInfoR.do?admRulSeq=2100000287310) | 식약처고시 제2026-70호 (2026-10-23) |
| Google | [Get started with Google Business Profile](https://support.google.com/business/answer/7039811?hl=en) | 2026-12-24 확인 |
| Google | [Add or claim your Business Profile](https://support.google.com/business/answer/2911778?hl=en) | 2026-12-24 확인 |

> 이 글은 2026-12-24에 확인한 공식 문서를 정리한 것이며 법률·세무·컴플라이언스 자문이 아닙니다. 규정은 바뀌고 시장마다 다릅니다. 실제 문구·신고·등록은 공인 변호사·세무사·규제 전문가의 도움을 받으시길 권장합니다.

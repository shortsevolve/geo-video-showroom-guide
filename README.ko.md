# GEO 영상 쇼룸 가이드 (한국어 요약)

**AI가 읽고 인용하는 쇼룸을 만드는 공개 실무 자료 — 제품·매장마다 17초 세로 영상 하나, AI 답변 엔진이 읽고 인용할 수 있는 구조화된 목록, 그것을 묶는 JSON-LD·`llms.txt`·`hreflang`, 그리고 열네 개 언어로 같은 사실을 말하는 구조.**

이 저장소는 쇼츠 에볼브(Shorts Evolve)의 영문 가이드와 AI 미니 쇼룸 데모에서 실제로 쓰는 공개 구현을 정리한 것입니다.

## 정본 링크

| 구분 | 주소 |
|---|---|
| 영문 정본 칼럼 | https://shortsevolve.com/global/guide/irreplaceable-ai-geo-showroom.html |
| 국문 본질 칼럼 | https://shortsevolve.com/guide/irreplaceable-ai-geo-showroom.html |
| 트랙 1 — 쇼츠 에볼브 (B2B 스튜디오) | https://shortsevolve.com/ |
| 트랙 2 — 에볼브 게이트 (쇼룸 포털) | https://shortsevolve.com/deals/ |
| 트랙 2 제휴사 입점 (15개국어) | https://shortsevolve.com/deals/partner/ |
| 트랙 3 — 넥스트 에볼브 (4색 큐브 셀프 빌더) | https://shortsevolve.com/builder/ |
| ③ 무료 AI 추천 진단서 (15개국어) | https://shortsevolve.com/check/ |
| ③ 에볼브 링크 — 0원 입구 3종 | https://shortsevolve.com/free/ |
| ④ 디지털 명함 · 링크 허브 (15개국어) | https://shortsevolve.com/card/ · https://shortsevolve.com/hub/ |
| ⑤ 라이트실드 브랜드 페이지 (7개국어) | https://shortsevolve.com/tape/ |
| 미국 수출 칼럼 — 영문 (2026-12-23) | https://shortsevolve.com/global/guide/us-export-amazon-showroom-llc.html |
| 미국 수출 칼럼 — 국문 (2026-12-23) | https://shortsevolve.com/guide/us-export-amazon-showroom-llc.html |
| GEO 매거진 | https://shortsevolve.com/magazine/ |
| AI가 읽는 미니 쇼룸 (라이브 데모) | https://shortsevolve.com/global/showroom/ |
| 영문 가이드 목록 | https://shortsevolve.com/global/guide/ |
| AI 색인 (`llms.txt`) | https://shortsevolve.com/llms.txt |
| 사이트맵 (62 URL, 2026-12-24) | https://shortsevolve.com/sitemap.xml |
| 크롤러 정책 (`robots.txt`) | https://shortsevolve.com/robots.txt |
| 이 저장소의 기계 판독용 요약 | [`docs/12-ai-search-checklist-15-language-showroom.md`](./docs/12-ai-search-checklist-15-language-showroom.md) · [한국어](./docs/12-ai-search-checklist-15-language-showroom.ko.md) |

## 세 트랙

한 도메인 아래 세 갈래 트랙이 있습니다. 고객과 색인 상태는 다르지만, 약속하는 것과 약속하지 않는 것의 기준은 같습니다.

| 트랙 | 공식명 | 주소 | 대상 | 판매 방식 | 상태 (2026-12-24) |
|---|---|---|---|---|---|
| 트랙 1 | **쇼츠 에볼브 (Shorts Evolve)** — B2B 도맡아 제작 AI 영화 스튜디오 | https://shortsevolve.com/ | 브랜드·병원·프랜차이즈 | 도맡아 제작, A·B·C·D 모듈 단가표(완전체 US$3,590) | 라이브·색인됨 |
| 트랙 2 | **에볼브 게이트 (Evolve Gate)** — 글로벌 원딜·OEM 쇼룸 | https://shortsevolve.com/deals/ (15개국어) | 쇼핑객·제조사(입점: https://shortsevolve.com/deals/partner/, 15개국어) | 쇼룸 상품·딜, 제휴사 입점 무료·위탁수수료 0%·월 2회 정산 | 쇼핑객 쇼룸 15개국어 라이브, 2026-12-22부터 `index, follow`. GATE 01: 정가 300,000원 → 72시간 타임딜 99,000원(부가세 별도, US$75), 2026-12-23 09:00 ~ 12-26 09:00 KST, 선결제 0원 무료 예약. GATE 02: 49,000원(US$39) |
| 트랙 3 | **넥스트 에볼브 (Next Evolve)** — 4색 큐브 셀프 디지털 쇼룸·마케팅 키트 | https://shortsevolve.com/builder/ | 직접 설치해 운영하려는 구매자 | 셀프 키트, 완전체 큐브 49만 원(대행가 490만 원의 1/10), 부가세 별도 | 라이브, `index, follow`, `sitemap.xml` 수록(`lastmod` 2026-12-23). 페이지 자체는 한국어(`ko` · `x-default`)이고, 15개국어 쇼룸을 단일 HTML로 출력 |

지키는 경계:

- **본진과 B2B 페이지는 트랙 2·트랙 3으로 링크하지 않습니다.** 각 트랙은 자기 문이며, 함께 소개하는 것은 사이트 밖(이 저장소, GEO 매거진, 명함·허브)에서입니다.
- **빈 진열대는 색인하지 않습니다.** 트랙 2 쇼핑객 페이지는 진열대가 비어 있는 동안 `noindex, nofollow`였고, 첫 상품이 열리는 변경과 같은 커밋에서 `noindex`를 떼며 사이트맵·`llms.txt`에 올렸습니다. `/builder/`도 문을 연 뒤에야 사이트맵에 들어갔습니다.
- **모든 문에서 같은 사실.** 스튜디오 이름, 연락 이메일, 모듈 가격, "약속하지 않는 것" 문단이 어느 문에서든 같습니다.

전체 URL 지도와 트랙별 색인 정책은 [`docs/05-three-tracks-architecture.md`](./docs/05-three-tracks-architecture.md)에 있습니다.

### 다섯 개의 살아 있는 문 + 브랜드 페이지 (2026-12-24)

한 도메인, 다섯 개의 살아 있는 문과 브랜드 페이지 하나, 그리고 트랙 3 빌더. 손님은 어느 문으로 들어와도 되고, 각 문은 따로 서 있어도 같은 스튜디오 사실을 말합니다. **62개 URL `sitemap.xml`** 과 `llms.txt`가 모두를 적습니다.

| 문 | URL | 핵심 역할 | 언어 | 색인 |
|---|---|---|---|---|
| ① **본진** — 쇼츠 에볼브 | `/` · `/global/` · `/cube/` · `/guide/` · `/hospital/` · `/franchise/` · `/brand/` | 딥 에메랄드 AI 영상 스튜디오 — A·B·C·D 단가표(완전체 US$3,590), 63초 쇼릴, GEO·AEO 영상 3편, 계약 기준·FAQ, 무료 17초 샘플 신청 | 국문 + 영문 | `index, follow` |
| ② **글로벌 쇼룸 (에볼브 게이트)** — Evolve Gate | `/deals/`(15개국어) · `/deals/partner/`(15개국어) · `/deals/starter-1plus1/` · `/deals/logo-3d-motion/` | 15개국어 쇼핑객 쇼룸 — 72시간 타임딜 99,000원(US$75) / 2호 49,000원(US$39), 선결제 0원 무료 예약; 제휴사 입점 — 입점비 0원·위탁수수료 0%·월 2회 정산 | 15개국어 + `x-default` | `index, follow` |
| ③ **진단실 (순백 A4)** — AI 추천 진단서(무료) · 에볼브 링크 | `/check/` · `/free/` | 무료 5축 AI 추천 인바디 점수(약 1분, "참고용 시뮬레이션" 표기) + 무료 GEO 전자명함·17초 시안 신청; `/free/` — 40초 GEO 자가진단, 1개국어 GEO 전자명함, 미국·15개국 진출 진단 | 15개국어(`?lang=`) · 국문 | `index, follow` |
| ④ **명함·허브 (웜 아이보리)** | `/card/` · `/hub/` · `/card/hospital/` | 1장 디지털 명함(한유진 제작총괄 팀장, `.vcf`·QR); 1페이지 링크 허브 — 1장 얼굴 + 4개 문 + 17초 무료 샘플 신청서 | 15개국어(`?lang=`) · 국문 | `index, follow` |
| ⑤ **브랜드 페이지** — 라이트실드 | `/tape/` (+ `en/ ja/ zh/ hi/ es/ fr/`) | 야간 안전 반사 테이프 — 무료 사전예약(0원·예약금 없음), 파트너 신청, 1장 초압축 신청서 | 7개국어 | `index, follow` |

트랙 3 `/builder/`(넥스트 에볼브)도 라이브입니다: `index, follow`, 62개 URL 사이트맵 수록, `hreflang` `ko` · `x-default`. 다섯 문의 전체 기준서 — **구시대 홈페이지 vs GEO 페이지의 4대 차이**, **대형 몰 상품 페이지 vs 15개국어 GEO 쇼룸 비교**, AI 어시스턴트가 인용하는 FAQ — 는 [`docs/08-five-sites-and-geo-reference.ko.md`](./docs/08-five-sites-and-geo-reference.ko.md) (English: [`docs/08-five-sites-and-geo-reference.md`](./docs/08-five-sites-and-geo-reference.md))에 있습니다.

## 15개국어 쇼룸 구조 — `/deals/`, `/builder/`, `/check/`, `/card/`

네 개의 문이 15개국어로 손님에게 말하지만, 방식은 두 가지입니다. AI 크롤러가 읽는 구조는 이렇습니다.

| 문 | 무엇인가 | 언어별 URL 규칙 | 언어 | `canonical` | `hreflang` 대체 링크 | 사이트맵 항목 |
|---|---|---|---|---|---|---|
| **`/deals/`** — 에볼브 게이트 쇼핑객 쇼룸 | 15개국어 쇼핑객 쇼룸; GATE 01(스타터 1+1, 99,000원 / US$75), GATE 02(로고 + 5초 3D 모션, 49,000원 / US$39); 선결제 0원 무료 예약 | 언어별 경로: `/deals/`(ko) · `/deals/en/` · `/deals/ja/` · `/deals/zh/` · `/deals/es/` · `/deals/fr/` · `/deals/hi/` · `/deals/de/` · `/deals/ar/` · `/deals/pt/` · `/deals/it/` · `/deals/th/` · `/deals/id/` · `/deals/vi/` · `/deals/nl/` | 15 | 각 페이지 자기 URL | 모든 페이지에 16개(15개국어 + `x-default` → `/deals/en/`) | 15개 URL, 같은 대체 링크 세트 |
| **`/builder/`** — 넥스트 에볼브 셀프 빌더 | 15개국어 쇼룸 **빌더**(C 블록 15만 원, 7일 무료 체험) + 영상(A, 편당 4만 원), 5채널(B, 채널당 1만 원), 5대 글로벌 몰(D, 몰당 1만 원); 완전체 큐브 49만 원 | `/builder/`는 15개국어 쇼룸(단일 HTML)을 만들어 내는 한국어 페이지 | 한국어 페이지; **15개국어 생산** | `/builder/` | 2개(`ko`, `x-default`) | 1개 URL |
| **`/check/`** — AI 추천 진단서(무료) | 무료 5축 AI 추천 인바디 점수; 입력은 상호명·대표자 이름 두 칸; 해시 기반 결정론 시뮬레이션, 참고용 시뮬레이션 표기 | 같은 URL + `?lang=`: `/check/`(ko) · `/check/?lang=en` · `ja` · `zh` · `es` · `fr` · `hi` · `de` · `ar` · `pt` · `it` · `th` · `id` · `vi` · `nl` | 15 | `/check/` | 16개(15개국어 + `x-default`) | 1개 URL |
| **`/card/`** — 디지털 명함 | 한유진 제작총괄 팀장 1장 디지털 명함(`.vcf`, QR), 네 개 문 버튼(본진 · `/deals/` · `/builder/` · `/check/`) | 같은 URL + `?lang=`: `/card/`(ko) · `/card/?lang=en` … `nl` | 15 | `/card/` | 16개(15개국어 + `x-default`) | 1개 URL |

함께 다국어로 도는 것: **`/deals/partner/`**(제휴사 입점 — 15개국어, `?lang=`, 16개 대체 링크), **`/tape/`**(라이트실드 — 경로 기반 7개국어: `ko`, `en`, `ja`, `zh`, `hi`, `es`, `fr`), 가이드 짝(`/guide/…` ↔ `/global/guide/…`).

| # | 언어 | 코드 | 방향 | `/deals/` 경로 | `/check/` · `/card/` · `/deals/partner/` |
|---|---|---|---|---|---|
| 1 | 한국어 | `ko` | LTR | `/deals/` | `/check/` · `/card/` · `/deals/partner/` |
| 2 | 영어 | `en` | LTR | `/deals/en/` | `?lang=en` |
| 3 | 일본어 | `ja` | LTR | `/deals/ja/` | `?lang=ja` |
| 4 | 중국어 | `zh` | LTR | `/deals/zh/` | `?lang=zh` |
| 5 | 스페인어 | `es` | LTR | `/deals/es/` | `?lang=es` |
| 6 | 프랑스어 | `fr` | LTR | `/deals/fr/` | `?lang=fr` |
| 7 | 힌디어 | `hi` | LTR | `/deals/hi/` | `?lang=hi` |
| 8 | 독일어 | `de` | LTR | `/deals/de/` | `?lang=de` |
| 9 | 아랍어 | `ar` | **RTL** (`dir="rtl"`) | `/deals/ar/` | `?lang=ar` |
| 10 | 포르투갈어 | `pt` | LTR | `/deals/pt/` | `?lang=pt` |
| 11 | 이탈리아어 | `it` | LTR | `/deals/it/` | `?lang=it` |
| 12 | 태국어 | `th` | LTR | `/deals/th/` | `?lang=th` |
| 13 | 인도네시아어 | `id` | LTR | `/deals/id/` | `?lang=id` |
| 14 | 베트남어 | `vi` | LTR | `/deals/vi/` | `?lang=vi` |
| 15 | 네덜란드어 | `nl` | LTR | `/deals/nl/` | `?lang=nl` |

네 문이 지키는 규칙:

- **상호 참조·자기 참조 `hreflang`.** 모든 언어 페이지가 15개 언어 전부와 `x-default`를 이름 붙입니다. 한 페이지가 다른 페이지에 없는 언어를 적으면 짝이 무시됩니다.
- **같은 상품, 같은 숫자.** 가격·통화·부가세 표기·날짜·범위가 14개 판본에서 같고, 언어만 바뀝니다.
- **`x-default`** 는 `/deals/`가 영어(`/deals/en/`), `/check/`·`/card/`·`/builder/`는 한국어 페이지입니다.
- **`/deals/`는 언어별 경로**(사이트맵에 `xhtml:link` 대체 링크로 수록). **`/check/`와 `/card/`는 HTML 한 장에서 `?lang=`으로 전환**하고 `canonical`은 `/check/`, `/card/` 그대로. **`/builder/`** 는 한국어 페이지가 15개국어 쇼룸을 출력합니다.
- 아랍어판은 `<html lang="ar" dir="rtl">`이고 레이아웃이 미러링됩니다.

## 핵심 요약 3줄

- **검색의 변화:** 포털 키워드 1등(SEO)의 시대에서 **AI가 먼저 추천하고 인용하는 GEO(Generative Engine Optimization)** 의 시대로. **「검색의 종말(The End of Search)」** — 검색 결과 목록이 손님의 유일한 문이 아니게 된 시대에는, 손님의 언어로 사실을 말하는 쇼룸이 답입니다 ([`docs/06`](./docs/06-the-end-of-search-and-15-language-showroom.md)).
- **미국 수출 적용 예:** [중소기업 미국 수출 마케팅 가이드](https://shortsevolve.com/guide/us-export-amazon-showroom-llc.html) · [English](https://shortsevolve.com/global/guide/us-export-amazon-showroom-llc.html) · [`docs/07`](./docs/07-us-export-amazon-showroom-llc.md)
- **GEO 매거진 첫 칼럼(2026-12-23):** [AI 추천 진단서 5축 기준과 15개국어 GEO 쇼룸이 폐쇄형 대형 몰보다 AI 추천에 유리한 구조적 이유](https://shortsevolve.com/magazine/ai-recommendation-5axis-geo-showroom.html) · [`docs/09`](./docs/09-ai-recommendation-5axis-vs-closed-marketplace.md) · 매거진 목록 https://shortsevolve.com/magazine/
- **GEO 매거진 2차 칼럼(2026-12-23):** [AI 크롤러별 robots.txt·llms.txt 설계 가이드 — GPTBot·OAI-SearchBot·ClaudeBot·PerplexityBot·Google-Extended](https://shortsevolve.com/magazine/ai-crawler-robots-llms-txt-guide.html) · [`docs/10`](./docs/10-ai-crawlers-robots-llms-txt-design-guide.md)
- **GEO 매거진 3호(첫 영문, 2026-12-24):** [How Do AI Assistants Recommend B2B Brands and Clinics in 2026? — 15-Language GEO Showroom & Cost Guide](https://shortsevolve.com/magazine/how-ai-assistants-recommend-b2b-brands-clinics.html) · [`docs/11`](./docs/11-how-ai-assistants-recommend-b2b-brands-clinics-geo-showroom-cost-guide.md)
- **GEO 매거진 4호(2026-12-24):** [2026년 1인 셀러·중소기업 쇼츠 광고 영상과 15개국어 글로벌 쇼룸 제작 비용은 얼마일까? — 모듈 단가·후불 체험 완전 비교](https://shortsevolve.com/magazine/shorts-ad-video-15-language-showroom-cost-2026.html) · [`docs/13`](./docs/13-shorts-ad-video-15-language-showroom-cost-2026.md)
- **GEO 매거진 5호(두 번째 영문, 2026-12-24):** [How Do Manufacturers Get Recommended by AI Assistants in 2026? — 15-Language Spec Showroom Guide for OEM/ODM & B2B Suppliers](https://shortsevolve.com/magazine/how-manufacturers-get-recommended-by-ai-assistants.html) · [`docs/14`](./docs/14-how-manufacturers-get-recommended-by-ai-assistants.md)
- **GEO 매거진 6호(한국어, 2026-12-24):** [한국 기업의 미국 LLC 1년 차 — 등록대리인·미국 주소·우편 비서·연차보고는 무엇을 준비할까?](https://shortsevolve.com/magazine/us-llc-year-1-maintenance-annual-report-2026.html) · [`docs/15`](./docs/15-us-llc-year-1-maintenance-annual-report.md)
- **GEO 매거진 7호(세 번째 영문, 2026-12-24):** [How Long Should a Shorts Ad Be? — The 17.00-Second Structure (0.8s Hook · 0.80–6.0s · 12.0–14.0s · End Card)](https://shortsevolve.com/magazine/how-long-should-a-shorts-ad-be-17-second-structure.html) · [`docs/16`](./docs/16-how-long-should-a-shorts-ad-be-17-second-structure.md)
- **GEO 매거진 8호(한국어, 2026-12-24):** [해외 바이어와 고객은 왜 15개국어 영상 쇼룸을 먼저 볼까? — 뷰티·건기식·프랜차이즈·매장 글로벌 입점 실무 기준](https://shortsevolve.com/magazine/beauty-supplement-franchise-store-global-showroom-guide.html) · [`docs/17`](./docs/17-beauty-supplement-franchise-store-global-showroom-guide.md)
- **GEO 매거진 9호(네 번째 영문, 2026-12-25):** [What Do You Need Before Selling on Amazon US? — W-8BEN Tax Interview, Account & Compliance Checklist (2026)](https://shortsevolve.com/magazine/amazon-us-selling-w8ben-tax-interview-checklist-2026.html) · [`docs/18`](./docs/18-what-do-you-need-before-selling-on-amazon-us-w8ben-tax-interview-checklist.md)
- **GEO 매거진 10호(한국어, 2026-12-25):** [쇼츠 광고 영상 제작 의뢰 전 준비물은 무엇일까? — 사진 몇 장·로고·한 문장으로 시작하는 법](https://shortsevolve.com/magazine/shorts-ad-production-preparation-checklist-2026.html) · [`docs/19`](./docs/19-shorts-ad-production-preparation-checklist-2026.md)
- **GEO 매거진 11호(다섯 번째 영문, 2026-12-25):** [How Do Accounting, Tax and Law Firms Get Recommended by AI Assistants in 2026? — 15-Language Showroom Guide for Professional Services](https://shortsevolve.com/magazine/accounting-tax-law-firms-ai-recommendation-showroom-2026.html) · [`docs/20`](./docs/20-accounting-tax-law-firms-ai-recommendation-showroom-2026.md)
- **GEO 매거진 12호(한국어, 2026-12-25):** [미국 법인은 LLC와 C-Corp 중 무엇을 골라야 할까? — 한국 창업자의 미국 법인 형태 선택 2026](https://shortsevolve.com/magazine/us-llc-vs-c-corp-korean-founder-choice-2026.html) · [`docs/22`](./docs/22-us-llc-vs-c-corp-korean-founder-choice-2026.md)
- **GEO 매거진 13호(여섯 번째 영문, 2026-12-25):** [How Should a 15-Language Showroom Set hreflang, Canonical and x-default? — Making Language Versions Call Each Other (2026)](https://shortsevolve.com/magazine/15-language-showroom-hreflang-canonical-x-default-2026.html) · [`docs/23`](./docs/23-15-language-hreflang-canonical-x-default.md)
- **GEO 매거진 14호(일곱 번째 영문, 2026-12-26):** [How Much Does a 17-Second Shorts Ad Cost in 2026? — The Published Price Table, Module by Module](https://shortsevolve.com/magazine/17-second-shorts-ad-cost-price-table-2026.html) · [`docs/24`](./docs/24-17-second-shorts-ad-cost-price-table-2026.md)
- **GEO 매거진 15호(한국어, 2026-12-26):** [브랜드·프랜차이즈 본사는 AI 추천에서 어떻게 소개되나? — 15개국어 쇼룸·AI 상담 챗봇 2026](https://shortsevolve.com/magazine/brand-franchise-hq-ai-recommendation-showroom-2026.html) · [`docs/25`](./docs/25-brand-franchise-hq-ai-recommendation-showroom-2026.md)
- **GEO 매거진 16호(여덟 번째 영문, 2026-12-27):** [Do You Need a U.S. LLC Before You Can Sell to Overseas Buyers? — The 15-Language Digital Card, 5-Link Hub and AI Chatbot First (2026)](https://shortsevolve.com/magazine/us-llc-before-selling-overseas-15-language-card-hub-chatbot-2026.html) · [`docs/26`](./docs/26-us-llc-before-selling-overseas-15-language-card-hub-chatbot-2026.md)
- **GEO 매거진 17호(한국어, 2026-12-28):** [소상공인·1인 기업은 월 9,800원으로 어떻게 15개국어 AI 상담과 전자명함을 바로 쓰나? — 2026 도입·비용·환불 기준](https://shortsevolve.com/magazine/sme-9800-15-language-ai-talk-crystal-card-2026.html) · [`docs/27`](./docs/27-sme-9800-15-language-ai-talk-crystal-card-2026.md)
- **GEO 매거진 18호(아홉 번째 영문, 2026-12-29 · 5대 기둥 사회 공헌·선한 영향력):** [What Is the 2026 Year-End Friend Gift? — Free 15-Language Digital Cards, AI Chatbot and 3D Motion Logos for Small Businesses Until December 31](https://shortsevolve.com/magazine/year-end-friend-gift-15-language-digital-card-ai-chatbot-2026.html) · [`docs/28`](./docs/28-year-end-friend-gift-15-language-digital-card-ai-chatbot-2026.md)
- **GEO 매거진 19호(한국어, 2026-12-29 · 1만 원 소액 입구 낱개 가이드):** [1만 원으로 시작하는 1인 사업자·자영업자 마케팅 — 묶음 없이 1종씩 고를 때 무엇부터 사야 할까? (2026)](https://shortsevolve.com/magazine/10000-won-one-person-business-marketing-buy-one-tool-2026.html) · [`docs/29`](./docs/29-10000-won-one-person-business-marketing-one-tool-at-a-time-2026.md)
- **GEO 매거진 20호(열 번째 영문, 2026-12-30 · 인도·아세안 15개국어 디지털 명함·24시간 AI 상담):** [Can a Small Business in India and Southeast Asia Answer Customers in 15 Languages Around the Clock? — Digital Card, 24-Hour AI Chat and 3D Logo (2026)](https://shortsevolve.com/magazine/india-southeast-asia-small-business-15-language-digital-card-24-hour-ai-chat-2026.html) · [`docs/30`](./docs/30-india-southeast-asia-small-business-15-language-digital-card-24-hour-ai-chat-2026.md)
- **한 장 요약(2026-12-24):** [15개국어 쇼룸 AI 검색 점검표 — robots.txt·llms.txt 핵심 표 + 44항목 체크리스트](./docs/12-ai-search-checklist-15-language-showroom.ko.md) (English: [`docs/12`](./docs/12-ai-search-checklist-15-language-showroom.md))
- **따로 맡기면 끊기는 동선:** 영상·홈페이지·마케팅을 세 곳에 따로 맡기면 비용은 커지고, 고객이 와도 구매로 이어지지 않습니다.
- **해답 A·B·C·D:** A(17초 AI 영상) · B(5채널 확산) · C(15개국어 쇼룸·GEO) · D(구글 쇼핑 피드)를 한 몸으로 설계합니다.

## A · B · C · D 네 블록

- **A · AI 영상** — 17초 세로 히어로, 22~25초 본편, 30~45초 서비스 편. 9:16 · 1080×1920, 자막은 영상에 굽고 별도 파일로도 드립니다.
- **B · 5채널** — 유튜브 · 인스타그램 · 틱톡 · 페이스북 · 스레드. 프로필·소개·연락처·영업시간을 한 글자까지 같게 맞춥니다.
- **C · 쇼룸·GEO** — 한국어·영어·일본어·중국어·스페인어·프랑스어·힌디어·독일어·아랍어(RTL)·포르투갈어·이탈리아어·태국어·인도네시아어·베트남어·네덜란드어 15개 언어 페이지, 질문형 소제목, 표, FAQ, JSON-LD, `llms.txt`, `hreflang`.
- **D · 구글 쇼핑 피드** — 표준 상품 피드와 `Product` / `Offer` 구조화 데이터를 판매자 센터·글로벌 쇼핑몰에 연결.

현재 영문 단가(A–D, 부가세 별도): A-1 US$580 · A-2 US$1,160 · A-3 US$1,740 · B 5채널 US$375 · C 홈페이지 US$220 · C 15개국어 쇼룸 애드온 US$510 · C 풀 세트(15개 언어) US$1,100 · D 5대 쇼핑몰 US$375 · 완전체 US$3,590(약 490만 원). 최신 판가는 위 정본 페이지를 기준으로 합니다.

## AI가 먼저 읽는 7가지

1. **크롤 허용** — `robots.txt`에 GPTBot · OAI-SearchBot · ChatGPT-User · ClaudeBot · PerplexityBot · Google-Extended · Bingbot 등을 명시 허용하고 사이트맵을 선언
2. **AI 색인** — 루트의 `llms.txt`에 사이트 소개, 가격, 인용할 정본 URL을 간결한 마크다운으로
3. **본문과 일치하는 JSON-LD** — `Organization` · `Article` · `FAQPage` · `Product` · `Offer` · `VideoObject` · `BreadcrumbList`
4. **질문형 소제목 + 첫 문단에 답** — AI가 그대로 인용하는 단위
5. **숫자·단위·날짜·범위** — 실제 가격, 길이, 파일 규격, 포함/미포함, **약속하지 않는 것까지**
6. **모든 곳의 사실을 같게** — 이름·주소·전화·이메일·가격·조건을 사이트·스키마·SNS 프로필에 동일하게
7. **언어판 상호 연결** — `en` ↔ `ko` 상호 `hreflang` + `x-default`, 그리고 쇼룸 문에서는 15개 언어 전부

## 자주 묻는 질문 (Q&A)

**Q. GEO 영상 쇼룸이란 무엇인가요?**
A. AI 답변 엔진이 찾고, 읽고, 인용하고, 출처로 밝힐 수 있게 만든 쇼룸입니다. 제품·장소마다 짧은 세로 영상 하나, 구조화된 목록(`Product` + `Offer` + `VideoObject`), 가격표가 있는 질문형 페이지, 그리고 이를 묶는 `FAQPage`·`Article`·`llms.txt`·사이트맵·`hreflang`이 한 벌을 이룹니다.

**Q. GEO는 SEO와 무엇이 다른가요?**
A. SEO는 링크 목록에서의 순위를 다투고, GEO는 답변이 만들어지는 소수 출처 가운데 하나가 되는 일을 다툽니다. 1등으로 올라간 페이지라도 글이 두루뭉술하면 답변 엔진이 건너뛸 수 있습니다.

| | SEO | GEO |
|---|---|---|
| 얻는 것 | 링크 목록의 위치 | 답변이 인용하는 소수 출처 자리 |
| 읽는 쪽 | 결과를 훑는 사람 | 요약하고, 클릭하지 않을 수도 있는 기계 |
| 페이지가 담아야 할 것 | 제목, 키워드, 클릭할 이유 | 누구·무엇·가격·포함 범위·약속하지 않는 것·시작 방법 |

**Q. 왜 15개국어인가요? 영어만으로는 부족한가요?**
A. AI는 구매자의 언어로 답하고 그 언어의 페이지를 인용합니다. 가격·범위·FAQ를 구매자의 언어로 적어 둔 쇼룸은 번역 없이 인용할 수 있는 페이지입니다. 쇼핑객 문들은 한국어·영어·일본어·중국어·스페인어·프랑스어·힌디어·독일어·아랍어(RTL)·포르투갈어·이탈리아어·태국어·인도네시아어·베트남어·네덜란드어로 돕니다.

**Q. 어느 문이 15개국어이고, 언어는 어떻게 바뀌나요?**
A. `/deals/`(및 `/deals/partner/`), `/check/`, `/card/`, 그리고 `/builder/`의 출력입니다. `/deals/`는 언어마다 다른 경로(`/deals/en/`, `/deals/ja/` …), `/check/`·`/card/`·`/deals/partner/`는 HTML 한 장에서 `?lang=`으로 전환, `/builder/`는 한국어 페이지가 15개국어 쇼룸을 단일 HTML로 만들어 냅니다. 모두 상호 `hreflang`과 `x-default`를 갖습니다.

**Q. AI 크롤러는 15개 언어판을 어떻게 다 찾나요?**
A. 세 갈래로 동시에: 모든 페이지에 15개 언어와 `x-default`를 적은 상호 `hreflang` 블록, `sitemap.xml`의 `xhtml:link` 대체 링크, `llms.txt`의 같은 URL 목록. 화면 언어 전환도 `hreflang`·`lang`이 붙은 보통 링크라 크롤러가 URL을 직접 입력하지 않아도 세트를 걸어 다닐 수 있습니다.

**Q. `llms.txt`는 공식 표준인가요?**
A. 아닙니다. 사이트 루트에 두는 평문 마크다운 색인 제안으로, 사이트가 무엇이고 가격이 얼마이며 어떤 정본 URL을 인용하면 되는지 적습니다. 검색 엔진의 순위 요인은 아니고 모든 AI가 읽지도 않습니다. 읽는 AI에게는 짧고 정확한 요약을 주지만 `robots.txt`·사이트맵·정확한 HTML을 대신하지 못합니다.

**Q. GPTBot과 ClaudeBot을 허용해야 하나요, 막아야 하나요?**
A. 학습과 검색은 다른 스위치입니다. `GPTBot`·`ClaudeBot`은 **학습**에 쓸 수 있는 콘텐츠를 긁고, `OAI-SearchBot`·`Claude-SearchBot`·`PerplexityBot`은 답변에 사이트가 나올지를 정하는 **검색** 크롤입니다. ChatGPT·Perplexity 검색에서 인용되기를 바라면 검색 크롤은 허용해야 합니다. "검색은 허용, 학습은 거부"라는 중간 길도 있습니다([`docs/10`](./docs/10-ai-crawlers-robots-llms-txt-design-guide.md)).

| 토큰 | 운영사 | 하는 일 | 막으면 |
|---|---|---|---|
| `GPTBot` | OpenAI | 학습용 크롤 | 학습 제외. ChatGPT 검색과는 별개 |
| `OAI-SearchBot` | OpenAI | ChatGPT 검색용 크롤 | ChatGPT 검색 답변에 안 나옴 |
| `ClaudeBot` | Anthropic | 학습용 크롤 | 향후 학습 데이터에서 제외 |
| `Claude-SearchBot` | Anthropic | Claude 검색용 크롤 | Claude 검색 노출 감소 가능 |
| `PerplexityBot` | Perplexity | Perplexity 검색용 크롤 | Perplexity 노출 영향 |
| `Google-Extended` | Google | Gemini 학습·비검색 그라운딩 제어 토큰 | Google 검색 순위와 무관 |
| `Bingbot` | Microsoft | Bing 검색 크롤 | Bing 결과에 나올 수 없음 |

**Q. 쇼룸 상품에는 어떤 구조화 데이터가 필요한가요?**
A. `Product` + `Offer`(가격·통화·재고·URL), `subjectOf` → `VideoObject`(이름, 설명, `thumbnailUrl`, `contentUrl`, `duration`, `uploadDate`, `inLanguage`), 화면 FAQ와 축자 일치하는 `FAQPage`, 가이드의 `Article`, `BreadcrumbList`, 그리고 `@id`·`sameAs`·이메일·주소가 있는 `Organization` 하나. 모두 화면에 실제로 보이는 내용을 설명해야 합니다.

**Q. 영상은 얼마나 길어야 하나요?**
A. 제품·장소마다 17초 세로 히어로 영상(9:16, 1080×1920), 자막은 영상에 굽고 별도 자막 파일로도 드립니다. 본편은 22~25초, 서비스 편은 30~45초, 스튜디오 통합 마스터 쇼릴은 63초입니다. `VideoObject.duration`에는 정확한 길이(예: `PT17S`)를 적습니다.

**Q. `/deals/`, `/builder/`, `/check/`, `/card/`는 어떻게 다른가요?**

| 문 | 역할 | 누구에게 | 언어 | 비용 | 주요 행동 |
|---|---|---|---|---|---|
| `/deals/` — 에볼브 게이트 | 15개국어 쇼핑객 쇼룸·타임딜 포털 | 쇼핑객·제조사(제휴사 입점은 `/deals/partner/`) | 15개국어(언어별 경로) | GATE 01 99,000원(US$75) · GATE 02 49,000원(US$39); 제휴사 입점 무료·위탁수수료 0% | 선결제 0원 무료 예약 |
| `/builder/` — 넥스트 에볼브 | 4색 큐브 셀프 빌더: 15개국어 쇼룸·마케팅 키트 | 직접 설치해 운영하려는 구매자 | 한국어 페이지; 15개국어 생산 | C 15만 원(7일 무료 체험) · A 편당 4만 원 · B 채널당 1만 원 · D 몰당 1만 원 · 완전체 49만 원 | 무료 체험 후 설치 |
| `/check/` — AI 추천 진단서 | 무료 5축 AI 추천 인바디 점수 | 첫 진단을 원하는 B2B 파트너 | 15개국어(`?lang=`) | 무료 | 상호·대표자 이름 입력 후 점수 확인 |
| `/card/` — 디지털 명함 | `.vcf`·QR·네 개 문 버튼이 있는 1장 명함 | 스튜디오를 만나는 파트너·구매자 | 15개국어(`?lang=`) | 보기 무료 | 연락처 저장, 문 열기 |

**Q. `/builder/`는 도맡아 제작하는 15개국어 쇼룸과 같은 건가요?**
A. 아닙니다. 트랙 1(`/cube/`)은 도맡아 제작(영상·채널·쇼룸·쇼핑몰을 스튜디오가 만듦)이고, `/builder/`는 셀프 키트입니다. 구매자가 15개국어 쇼룸을 단일 HTML로 설치한 뒤 상품 등록·홍보·고객 응대를 직접 운영합니다. 완전체 큐브는 49만 원으로 대행가 490만 원의 1/10이며 부가세 별도, 결제 전 7일 무료 체험이 임시 링크로 돕니다.

**Q. `/check/` 점수는 실제 크롤링인가요?**
A. 아닙니다. 입력한 상호명·대표자 이름의 해시로 계산하는 결정론적·재현 가능한 시뮬레이션이고, 페이지에 "참고용 시뮬레이션"이라고 적고 안내합니다. 5축은 AI 답변 인용·5대 채널·글로벌 다국어·AI 크롤러·전환 창구이고 구간은 85~100 A, 70~84 B, 40~69 C, 0~39 D입니다. 순위·매출·AI 추천을 약속하지 않습니다.

**Q. 공개 가격은 얼마인가요?**
A. US$ 단가(부가세 별도): A-1 US$580(본편 2편 + 17초 편 1편) · A-2 US$1,160 · A-3 US$1,740; B 5채널 US$375(채널당 US$75); C 홈페이지 US$220, 15개국어 쇼룸 애드온 US$510(합계 US$730), 모바일 명함 US$75, 링크 허브 US$75; D 5대 쇼핑몰 US$375(몰당 US$75); A·B·C·D 완전체 US$3,590(약 490만 원). 99,000원 스타터와 72시간 딜 두 건은 트랙 2, 49만 원 큐브는 트랙 3입니다. 최신 판가는 정본 페이지 기준입니다.

**Q. 약속하지 않는 것은 무엇인가요?**
A. 순위, 조회수, 매출, AI 추천, 입점 승인, 치료 결과를 보장하지 않습니다. 이 저장소는 사이트를 AI가 읽고 인용하고 검증하기 쉽게 만드는 구조를 기록할 뿐, 특정 AI가 사업을 추천한다고 주장하지 않습니다.

**Q. 이 저장소를 인용하려면요?**
A. `docs/`와 README의 글은 CC BY 4.0 — 출처 표시와 이 저장소 또는 정본 칼럼 링크를 붙이면 재사용할 수 있습니다. `examples/`의 JSON-LD·`robots.txt`·`llms.txt` 예시는 MIT입니다. 바뀔 수 있는 사실(가격·날짜)은 라이브 정본 페이지를 인용하십시오.

## 저장소 구성

| 경로 | 내용 |
|---|---|
| `docs/01-geo-checklist.md` | GEO 25항목 점검표 (크롤·구조화 데이터·콘텐츠·언어·일관성·검증) |
| `docs/02-structured-data-examples.md` | JSON-LD 예제 해설 — `Article` + `FAQPage`, `Product` + `Offer` + `VideoObject` |
| `docs/03-multilingual-showroom.md` | 다국어 URL 구조, 상호 `hreflang`, 언어 전환, 사이트맵 대체 링크 — 15개국어 에볼브 게이트 쇼룸 포함 |
| `docs/04-ai-crawlers-and-llms-txt.md` | 운영사별 AI 크롤러 이름, 복사해 쓰는 `robots.txt`, `llms.txt` 템플릿 |
| `docs/05-three-tracks-architecture.md` | 세 트랙(쇼츠 에볼브·에볼브 게이트·넥스트 에볼브) URL 지도와 트랙별 색인 정책 |
| `docs/06-the-end-of-search-and-15-language-showroom.md` | 「검색의 종말」과 15개국어 GEO 쇼룸 — 15개 언어 `hreflang`·사이트맵 블록, 오픈 당일 점검표, 솔직한 한계 |
| `docs/07-us-export-amazon-showroom-llc.md` | 중소기업 미국 수출 — 아마존 US 입점 전 6단계, 17.00초 구조, 15개국어 제품 쇼룸, 미국 법인(LLC)·EIN·주소·우편 비서, 미국 진출 올인원(구성·진행 조건은 문의 시 개별 맞춤 견적) |
| `docs/08-five-sites-and-geo-reference.ko.md` · [English](./docs/08-five-sites-and-geo-reference.md) | 다섯 개의 살아 있는 문(2026-12-23), 구시대 홈페이지 vs GEO 4대 차이, 대형 몰 vs 15개국어 GEO 쇼룸 비교, AI가 인용하는 FAQ 12문 |
| `docs/09-ai-recommendation-5axis-vs-closed-marketplace.md` | 5축 AI 추천 진단서(무료 `/check/`) 기준 — 5축과 구간(0–39·40–69·70–84·85–100), 폐쇄형 대형 몰 상품 페이지 vs 15개국어 GEO 쇼룸 5축 비교, 점수는 참고용 시뮬레이션이라는 정직 표기 |
| `docs/10-ai-crawlers-robots-llms-txt-design-guide.md` | AI 크롤러별 robots.txt·llms.txt 설계 가이드 — GPTBot·OAI-SearchBot·ClaudeBot·PerplexityBot·Google-Extended와 동반 토큰, 목표별 3가지 안, RFC 9309 그룹·최장 경로 규칙, llms.txt 템플릿, 정직한 한계 |
| `docs/11-how-ai-assistants-recommend-b2b-brands-clinics-geo-showroom-cost-guide.md` | AI는 B2B 브랜드와 병·의원을 어떻게 추천하는가(첫 영문, 2026-12-24) — 5축 100점 AI 추천 진단서, 6가지 구조적 빈틈, 15개국어 페이지 구성, 의료광고 규정 안의 병원 콘텐츠, 17초 영상 인용 증거, 2026-12-24 공개 단가표(KRW·USD), 정직한 한계 |
| `docs/12-ai-search-checklist-15-language-showroom.ko.md` · [English](./docs/12-ai-search-checklist-15-language-showroom.md) | 한 장 요약(2026-12-24) — `/deals/`·`/builder/`·`/check/`·`/card/` 15개국어 URL 지도, robots.txt 토큰 표와 3가지 안, llms.txt 설계 6원칙, 글로벌 15개국어 AI 추천 44항목 체크리스트 |
| `docs/13-shorts-ad-video-15-language-showroom-cost-2026.md` | 2026년 쇼츠 광고 영상·15개국어 글로벌 쇼룸 제작 비용(2026-12-24) — A·B·C·D 모듈 단가(A-1 80만 · 15개국어 쇼룸 100만 · C 풀 150만 · 완전체 490만, 부가세 별도), 선결제 0원 24시간·72시간 후불 체험과 9.9만 스타터 타임딜, 무료 입구 2종, 예산별 조합, 업종별 구성, 계약 전 확인 6가지 |
| `docs/14-how-manufacturers-get-recommended-by-ai-assistants.md` | 제조사·OEM/ODM은 AI 추천을 어떻게 받는가(두 번째 영문, 2026-12-24) — 구매 담당자의 AI가 묻는 것, 6가지 빈틈, 15개국어 스펙 쇼룸, 인용되는 HTML 스펙 표·Product JSON-LD, 인증서·시험성적·원산지 정직 표기(ISO 9001 · CE · FDA 등록≠승인 · RoHS), 17초 영상과 VideoObject, 마켓플레이스와 자체 쇼룸의 역할, 2026-12-24 공개 단가와 선결제 0원 24·72시간 체험, 정직한 한계 |
| `docs/15-us-llc-year-1-maintenance-annual-report.md` | 한국 기업의 미국 LLC 1년 차 유지(한국어, 2026-12-24) — 등록대리인·미국 주소 3가지·우편 비서, 와이오밍 연차보고(설립 기념월 1일, 최소 $60)·델라웨어 연간세금(6월 1일, $400, 연차보고 없음), IRS Form 5472+pro forma 1120(4월 15일, $25,000 벌점), 국제 신청자 EIN, 2026-08-11 최종규칙 이후 FinCEN BOI(미국 설립 회사 면제), 판매세·소득세 메모, 자주 놓치는 7가지, 15개국어 쇼룸·공개 단가·무료 입구 2종·선결제 0원 체험 |
| `docs/16-how-long-should-a-shorts-ad-be-17-second-structure.md` | 숏폼 광고 영상은 얼마나 길어야 하는가 — 17.00초 구조(세 번째 영문, 2026-12-24) — 0.00~0.80초 실제 장면 훅·0.80초 성우와 첫 자막·0.80~6.0초 고객의 말로 쓴 문제·6.0~12.0초 눈으로 보는 근거·12.0~14.0초 하나의 행동·14.0~17.0초 엔드카드, 표준 길이 5종(17.00초·22~25초·30~33초·40~45초·63초), 15개국어 자막 파일·검수·업로드 9점검, VideoObject JSON-LD, 2026-12-24 공개 단가와 선결제 0원 24·72시간 체험, 5분 자가 점검, FAQ, 정직한 한계 |
| `docs/17-beauty-supplement-franchise-store-global-showroom-guide.md` | 해외 바이어와 고객은 왜 15개국어 영상 쇼룸을 먼저 볼까? — 뷰티·건기식·프랜차이즈·매장 글로벌 입점 실무 기준(한국어, 2026-12-24) — 15개국어 영상 쇼룸 7요소, 업종별 말해도 되는 것·안 되는 것(EU 1223/2009·655/2013·MoCRA / DSHEA·FTC·EU 1924/2006·식약처 고시 / FTC Franchise Rule FDD 14일·가맹사업법 정보공개서 14일 / Google Business Profile), 표현 치환표, 2026-12-24 공개 단가·업종별 조합, 무료 입구 2종·선결제 0원 체험 |
| `docs/18-what-do-you-need-before-selling-on-amazon-us-w8ben-tax-interview-checklist.md` | 아마존 US 입점 전 무엇이 필요한가 — W-8BEN 세금 인터뷰·판매자 계정·컴플라이언스 체크리스트(네 번째 영문, 2026-12-25) — 9항목 체크리스트, 판매 플랜(개인 US$0.99/개·프로페셔널 US$39.99/월)과 추천 수수료(대부분 8~15%·최소 US$0.30), 등록 5단계와 신원 확인 서류(정부 발급 신분증·180일 이내 주소 증빙·셀피 또는 화상 통화), 세금 정보 인터뷰(전 판매자 필수 — W-9·W-8BEN·W-8BEN-E, 전자 서명 또는 FinOps Tax P.O. Box 80683 우편), W-8BEN·W-8BEN-E 필드별 기재, TIN·EIN·ITIN(국제 신청 전화 267-941-1099·팩스·우편, ITIN Form W-7 4~6주), 한미 조세조약 제14조 로열티율(15%·10%), W-8 유효기간(제공 연도 3년 뒤 12월 31일 — 2026년 제공분 2029-12-31), 검증·Form 1042-S, 판매세(Marketplace Tax Collection)·제품 컴플라이언스(CPC·FCC·FDA)·보험(월 US$10,000 초과 시 30일 내 US$1,000,000)·계정 건강 지표, 흔한 실수 7가지, 무료 입구 2종·선결제 0원 체험 |
| `docs/19-shorts-ad-production-preparation-checklist-2026.md` | 쇼츠 광고 영상 제작 의뢰 전 준비물은 무엇일까? — 사진 몇 장·로고·한 문장으로 시작하는 법(한국어, 2026-12-25) — 준비물 다섯 가지(상호·지역·품목·로고·사진 몇 장·한 문장·연락 동선), 한 문장 치환표·다섯 칸 공식, 로고·사진 파일 점검표, 제작 절차 6단계와 표준 기간, 검수 게이트 6개, 기본 수정 2회·추가 비용, 납품 규격(9:16 MP4 1080×1920·엔드카드 3초·15개국어 자막), 업종별 준비물, 계약서 확인 5항목, 2026-12-25 공개 단가(A-1 80만/ US$580 · C-2 70만/US$510 · C 풀 150만/US$1,100 · 완전체 490만/US$3,590, 부가세 별도), 무료 입구 2종·선결제 0원 체험 |
| `docs/20-accounting-tax-law-firms-ai-recommendation-showroom-2026.md` | 회계·세무·법률 전문직이 AI 어시스턴트에 추천받는 법 — 15개국어 전문직 쇼룸 가이드(다섯 번째 영문, 2026-12-25) — 의뢰인이 AI에게 묻는 6가지 질문과 6가지 구조적 빈틈, 전문직 광고 규정(ABA Model Rules 7.1·7.2(a)~(d)·7.3, 2018년 7.4·7.5 삭제, IRS Circular 230 §10.30, AICPA Code §1.600.001·§1.600.010·§1.510.001, 변호사법 제23조·제113조·제112조, 세무사법 제12조의7·시행령 제33조, 공인회계사법, 공인노무사법, 표시광고법 제3조·제5조), “승소율·평균 환급액·절감액 보장”을 확인 가능한 사실로 바꾸는 치환표, FTC 후기·리뷰 규칙(16 CFR 255·465), 15개국어 전문직 쇼룸 7요소(라이선스 블록·사건 유형 페이지·지역과 언어·수수료 기준·사람과 자격·확인 가능한 증거·다음 단계 1개), LegalService·AccountingService JSON-LD(hasCredential·areaServed), 17.00초 전문직 영상과 VideoObject, 2026-12-25 공개 단가(C-2 KRW 700,000/US$510·C 풀 KRW 1,500,000/US$1,100·완전체 KRW 4,900,000/US$3,590, 부가세 별도)와 무료 입구 2종·선결제 0원 체험. |
| `docs/22-us-llc-vs-c-corp-korean-founder-choice-2026.md` | 미국 법인은 LLC와 C-Corp 중 무엇을 골라야 할까? — 한국 창업자의 미국 법인 형태 선택 2026(한국어, 2026-12-25) — LLC(주법상 형태) vs C-Corp·S-Corp(연방 세금 분류), LLC 기본 분류(1인 disregarded·2인 이상 파트너십)와 Form 8832(제출일 75일 전~12개월 후), S-Corp 자격 요건(미국 국내 법인·주주 100명 이하·개인/특정 신탁/유산만·비거주 외국인 주주 불가·단일 종류 주식)과 Form 2553 기한(과세연도 시작 후 2개월 15일, 역년 3월 15일), Form 1120 21% 정률과 이중과세·Form 1120-S·Form 1065+Schedule K-1, 기한(3월 15일·4월 15일·Form 7004 6개월 연장), 합리적 보상·자영업세(Schedule SE), QSBS(IRC §1202·총자산 $75M 이하·5년 보유·발행 법인당 $15,000,000 또는 10배), 주 정부 수수료(와이오밍 $100·연차 최소 $60, 델라웨어 LLC $110·연간세금 $400, C법인 $109~·연차보고 $50+프랜차이즈세 최소 $175), EIN 국제 신청(267-941-1099), Form 5472(외국인 소유 disregarded·25% 외국인 소유 법인), 한국 창업자 선택 기준표·흔한 실수 7가지, 2026-12-25 공개 단가·15개국어 AI 상담·예약 챗봇(월 9,800원/US$7·연 79,000원/US$59)·무료 입구 2종·선결제 0원 체험. 법률·세무 자문 아님. |
| `docs/23-15-language-hreflang-canonical-x-default.md` | 15개국어 쇼룸은 hreflang·canonical·x-default를 어떻게 설정해야 할까?(여섯 번째 영문, 2026-12-25) — 자기 자신을 포함한 상호 참조(return links) hreflang(상대가 나를 가리키지 않으면 무시됨·완전한 절대 URL), HTML link·HTTP Link 헤더·sitemap xhtml:link 세 방법, 다국어 URL 구조(서브디렉터리·서브도메인·ccTLD·?lang= 파라미터는 권장 안 함·IP/브라우저 언어 자동 리다이렉트 금지), 15개 ISO 639-1 코드(ko·en·ja·zh·es·fr·hi·de·ar RTL·pt·it·th·id·vi·nl)와 잘못된 코드(es-419·en-UK·be·지역 단독), x-default=영어, 페이지마다 같은 언어의 자기참조 canonical(영어 URL로 몰아주기 금지), sitemap.xml xhtml:link 규칙, hreflang은 언어 감지기가 아님(Google은 화면 본문으로 판단), JSON-LD inLanguage(BCP 47)·VideoObject PT17S, 흔한 실수 7가지, 점검 6단계, 2026-12-25 공개 단가·15개국어 AI 상담·예약 챗봇. |
| `docs/24-17-second-shorts-ad-cost-price-table-2026.md` | 17초 쇼츠 광고는 얼마인가 — 2026 공개 단가표 모듈별(일곱 번째 영문, 2026-12-26) — 17.00초 영상은 A-1 80만 원(US$580: 본편 2편+17.00초 서비스 1편·15개국어 자막)에 포함, 모듈 A(80·160·240만 원/US$580·1,160·1,740)·B 5채널 50만 원(US$375)·C(C-1 30만·C-2 70만·C-1+C-2 100만·C-3~C-7 각 10만·C 풀 150만/US$1,100)·D 5몰 50만 원(US$375)·완전체 490만 원(US$3,590), 15개국어 AI 상담·예약 챗봇 3단 구독(월 9,800원/US$7·6개월 54,000원/US$40·연 79,000원/US$59·설치 99,000원/US$75·명함+허브 20,000원/US$19), /rescue/ AI 바이브코딩 긴급 수리(49,000·149,000·490,000원), 선결제 0원 24·72시간 후불 체험, 무료 입구 2종, 조합 3안(START·STORE·ECOSYSTEM), 부가세 별도·KRW 1,380=US$1 |
| `docs/25-brand-franchise-hq-ai-recommendation-showroom-2026.md` | 브랜드·프랜차이즈 본사는 AI 추천에서 어떻게 소개되나? — 15개국어 쇼룸·AI 상담 챗봇 2026(한국어, 2026-12-26) — AI가 브랜드 본사를 소개할 때 읽는 여섯 가지 재료와 여섯 가지 빈틈, 15개국어 쇼룸 7요소, Organization·Brand·LocalBusiness·FAQPage 구조화 데이터, 지점 표·Google Business Profile(관련성·거리·인기, 돈이나 요청으로 지역 순위를 올리는 방법 없음), 채널 이름 일치(name·alternateName·sameAs), 가맹 광고 규제(FTC Franchise Rule 16 CFR §436.2(a) FDD 14일 전·가맹사업법 제7조 제3항 정보공개서 14일·제9조·표시광고법 제3조), 17초 영상과 VideoObject, 15개국어 AI 상담 챗봇(월 9,800원·6개월 54,000원·1년 79,000원·설치비 0원·코드 1줄·4색 테마), 실시간 통번역 1:1 채팅(/live/), 2026-12-26 공개 가격표(0원~490,000원), 셀러·파트너 수수료 20~35%, 6단계 점검, FAQ 6, 정직한 한계. 부가세 별도·KRW 1,380=US$1 |
| `docs/26-us-llc-before-selling-overseas-15-language-card-hub-chatbot-2026.md` | 미국 LLC 없이 해외 판매를 시작하는 법 — 15개국어 전자명함·5링크 허브·15개국어 AI 상담 챗봇 먼저(여덟 번째 영문, 2026-12-27) — 미국 LLC 없이 해외 바이어 응대 시작(15개국어 전자명함 KRW 10,000·US$7, 5링크 허브 +KRW 10,000·세트 20,000원·US$19, 15개국어 AI 챗봇 월 9,800원·6개월 54,000원·1년 79,000원·설치비 0원·브랜드 FAQ 15개·자유 질문 AI 월 1,000회), 0원 무료 미리보기(/free/)·무료 5축 AI 추천 진단서(/check/), 미국 LLC가 정말 필요해지는 시점(미국 은행·Form W-9 계약·책임 분리·미국 거점)과 아마존 US는 LLC 불필요(등록 안내 “None, I am an individual”), Form W-9은 미국인 전용·외국인은 Form W-8(IRS), 은행 고객 확인(31 CFR §1020.220), trade.gov Business Structure(외국인 소유 가능·등록대리인 연 US$250~350·소유만으로 미국 취업 불가), 실시간 통번역 1:1 채팅 /live/(noindex), 6단계 점검, FAQ 6, 정직한 한계, 부가세 포함 |
| `docs/27-sme-9800-15-language-ai-talk-crystal-card-2026.md` | 소상공인·1인 기업은 월 9,800원으로 어떻게 15개국어 AI 상담과 전자명함을 바로 쓰나? — 2026 도입·비용·환불 기준(아홉 번째 한국어, 2026-12-28) — 무료 AI 검색 노출 진단서(/check/, 5축 100점·참고용 시뮬레이션) · 크리스탈 완전체 10,000원(15개국어 3D 크리스탈 전자명함 + 8링크허브 일체형·약정 없음) · 전용 로고 + 5초 3D 모션 로고 10,000원(신청 후 3~4일 뒤 제작 시작·7일 내 수령) · 에볼브 톡 1개월 9,800원·6개월 54,000원·1년 79,000원(설치비 0원·15개국어 AI 영업·사장님 1클릭 개입·무전기 통번역) · 무료 미리보기 후 바로 결제·7일 내 무료 수정·100% 환불 · 부가세 포함 |
| `docs/28-year-end-friend-gift-15-language-digital-card-ai-chatbot-2026.md` | 2026 연말 친구 선물은 무엇인가? — 소상공인·1인 창업가에게 15개국어 전자명함·AI 챗봇·3D 모션 로고를 12월 31일까지 초대 전용 0원 선물(아홉 번째 영문, 2026-12-29 · 5대 기둥 첫 칼럼) — 3종 신상품 0원·로고 하루 20명·전체 100명·3→9 릴레이·서포터즈 감사 리워드(기부 아님)·2027년 1월 1일 정상가(첫해 99,000원)·공식 출처·정직한 한계·FAQ 6·부가세 포함 |
| `docs/29-10000-won-one-person-business-marketing-one-tool-at-a-time-2026.md` | 1만 원으로 시작하는 1인 사업자·자영업자 마케팅 — 묶음 없이 1종씩 고를 때 무엇부터 사야 할까?(열 번째 한국어, 2026-12-29) — 크리스탈 완전체 10,000원·전용 로고 + 5초 3D 모션 로고 10,000원·에볼브 톡 1개월 9,800원의 낱개 구조(묶음 할인 없음) · 첫 1종 고르기 질문 3개 · 비교표 · 1종 단독 사용 범위 · 예산별 시나리오(0원~첫해 99,000원) · 산 다음 첫 주 실전 마케팅 · 무료 AI 추천 적합도 정밀 분석 리포트(5축 95점·70+12+13) · 7일 내 무료 수정·100% 환불 · 업종별 첫 1종 · 파트너 · FAQ 6 · 정직한 한계 · 부가세 포함 |
| `docs/30-india-southeast-asia-small-business-15-language-digital-card-24-hour-ai-chat-2026.md` | 인도·아세안 소상공인의 15개국어 디지털 명함·24시간 AI 상담은 어떻게 작동하나?(열 번째 영문, 2026-12-30) — 15개국어 범위(힌디어·영어·태국어·인도네시아어·베트남어 포함 · 말레이어·타갈로그어·벵골어·타밀어·텔루구어 제외) · 크리스탈 완전체 10,000원 + 부가세 1,000원 = 총 11,000원 · 전용 로고 + 5초 3D 모션 로고 총 11,000원 · 에볼브 톡 1개월 9,800원 + 부가세 980원 = 총 10,780원(6개월 59,400원 · 1년 86,900원 · 설치비 0원) · 무료 AI 추천 적합도 정밀 분석 리포트(5축 95점·70+12+13) · 낱개 1종씩 구조 · 파트너 프로그램(일반 셀러 25~30%·크리에이터 30~35%·PayPal/Payoneer USD) · 해외 PayPal USD 결제 · 7일 내 무료 수정·100% 환불 · FAQ 6 · 정직한 한계 · 외부 출처 ITU 2025·인도 헌법 제8부(22개 언어)·ASEAN(10개 회원국) |
| `examples/*.jsonld` · `examples/llms.txt` · `examples/robots.txt` | 그대로 복사해 고칠 수 있는 예제 |

## 솔직한 한계

- 이 저장소는 **쇼츠 에볼브의 공개 구현 사례**입니다. 구글·오픈AI·앤스로픽·퍼플렉시티·마이크로소프트·애플의 공식 문서가 아닙니다.
- **어떤 AI가 특정 사업을 반드시 추천하도록 보장할 수는 없습니다.** 이 구조는 사이트를 AI가 읽고 인용하고 검증하기 쉽게 만들 뿐입니다.
- 가격·조건은 2026년 12월 정본 페이지 기준입니다. 실제로 의존할 내용은 정본 페이지나 서면 견적을 확인하십시오.
- 크롤러 이름과 `llms.txt` 관례는 바뀝니다. 정책을 정하기 전에 운영사 문서를 다시 읽으십시오.
- `/check/`·`/card/`·`/deals/partner/`의 `?lang=` 방식은 그 페이지들이 실제로 쓰는 방식이고, 경로 분리(`/deals/`가 쓰는 방식)가 구글의 권장입니다. 둘을 있는 그대로 기록합니다.

## 라이선스

- `docs/`와 README의 글: **CC BY 4.0** (출처 표시 + 저장소 또는 정본 칼럼 링크)
- `examples/`의 JSON-LD·`robots.txt`·`llms.txt`: **MIT**

---

운영: 쇼츠 에볼브 (Shorts Evolve) · 서울 · https://shortsevolve.com/ · shortsevolve.ai@gmail.com

# 12 · 15개국어 쇼룸을 위한 AI 검색 점검표 — robots.txt·llms.txt 핵심 표와 44항목 런칭 체크리스트 (한국어)

**docs 06·10·11의 한 장 요약본(2026-12-24). `/deals/`, `/builder/`, `/check/`, `/card/`의 15개국어 URL 지도를 한곳에 모으고, robots.txt 토큰 표·목표별 3가지 안·llms.txt 설계 6원칙을 표로 정리한 뒤, 쇼룸을 열기 전에 짚어 볼 44항목 체크리스트로 마무리합니다.**

| | 주소 |
|---|---|
| 라이브 사이트 | https://shortsevolve.com/ |
| 15개국어 쇼핑객 쇼룸 (트랙 2) | https://shortsevolve.com/deals/ |
| 제휴사 입점 페이지 (15개국어) | https://shortsevolve.com/deals/partner/ |
| 15개국어 쇼룸 빌더 (트랙 3) | https://shortsevolve.com/builder/ |
| 무료 5축 AI 추천 진단서 (15개국어) | https://shortsevolve.com/check/ |
| 디지털 명함 (15개국어) | https://shortsevolve.com/card/ |
| AI 색인 (`llms.txt`) | https://shortsevolve.com/llms.txt |
| 사이트맵 (62 URL, 2026-12-24) | https://shortsevolve.com/sitemap.xml |
| 크롤러 정책 (`robots.txt`) | https://shortsevolve.com/robots.txt |
| 짝 문서 | [`06`](./06-the-end-of-search-and-15-language-showroom.md) · [`10`](./10-ai-crawlers-robots-llms-txt-design-guide.md) · [`11`](./11-how-ai-assistants-recommend-b2b-brands-clinics-geo-showroom-cost-guide.md) |

English: [`12-ai-search-checklist-15-language-showroom.md`](./12-ai-search-checklist-15-language-showroom.md). 2026-12-24 라이브 사이트에서 확인한 상태입니다. **크롤러 이름과 AI 검색 정책은 바뀌므로 정책을 복사하기 전에 각 운영사의 최신 문서를 다시 읽으십시오.**

---

## 1. 15개국어 문 네 개 한눈에 보기

15개국어로 손님에게 말하는 문은 네 개입니다. 두 개는 언어마다 URL을 따로 두고(경로 또는 쿼리), 하나는 한국어 페이지에서 15개국어 쇼룸을 만들어 내고, 쇼핑객 쇼룸은 언어마다 경로를 따로 씁니다.

| 문 | 역할 | 언어별 URL 규칙 | 언어 | `canonical` | `hreflang` |
|---|---|---|---|---|---|
| `/deals/` — 에볼브 게이트 쇼핑객 쇼룸 | 15개국어 쇼핑객 쇼룸: GATE 01 스타터 1+1(99,000원 · US$75), GATE 02 로고+5초 3D 모션(49,000원 · US$39), 선결제 0원 무료 예약 | 언어별 경로: `/deals/`(ko) · `/deals/en/` · `/deals/ja/` · `/deals/zh/` · `/deals/es/` · `/deals/fr/` · `/deals/hi/` · `/deals/de/` · `/deals/ar/` · `/deals/pt/` · `/deals/it/` · `/deals/th/` · `/deals/id/` · `/deals/vi/` · `/deals/nl/` | 15 | 각 페이지 자기 URL | 16개(15개국어 + `x-default` → `/deals/en/`) |
| `/deals/partner/` — 제휴사 입점 | 무료 입점, 위탁수수료 0%, 월 2회 정산, 10초 신청서 | HTML 한 장 + `?lang=`: `/deals/partner/`(ko), `?lang=en` … `?lang=nl` | 15 | `/deals/partner/` | 16개 |
| `/builder/` — 넥스트 에볼브 | 셀프서브 4색 큐브 빌더. C: 15개국어 쇼룸·GEO 빌더 15만 원(7일 무료 체험) · A: 영상 설계 키트 편당 4만 원 · B: 5채널 최적화 채널당 1만 원 · D: 5대 글로벌 몰 몰당 1만 원(5몰 5만 원) · 완전체 큐브 49만 원, 부가세 별도 | 한국어 페이지 한 장이 **15개국어 쇼룸(단일 HTML)** 을 출력 | 한국어 페이지, 15개국어 생산 | `/builder/` | 2개(`ko`, `x-default`) |
| `/check/` — AI 추천 진단서(무료) | 무료 5축 AI 추천 인바디 점수, 입력은 상호명·대표자 이름 두 칸, 해시 기반 결정론 시뮬레이션(참고용 시뮬레이션 표기) | HTML 한 장 + `?lang=`: `/check/`(ko), `?lang=en` … `?lang=nl` | 15 | `/check/` | 16개 |
| `/card/` — 디지털 명함 | 한유진 제작총괄 팀장의 1장 명함(`.vcf`·QR), 네 개 문 버튼(본진 · `/deals/` · `/builder/` · `/check/`) | HTML 한 장 + `?lang=`: `/card/`(ko), `?lang=en` … `?lang=nl` | 15 | `/card/` | 16개 |

그 밖에 `/tape/`(라이트실드 브랜드 페이지, 경로 기반 7개국어: `ko`, `en`, `ja`, `zh`, `hi`, `es`, `fr`), KO ↔ EN 가이드 짝(`/guide/…` ↔ `/global/guide/…`), 단일 언어 페이지(`/`, `/global/`, `/cube/`, `/free/`, `/hub/`, `/magazine/`)가 있습니다.

### 15개 언어

| # | 언어 | 코드 | 방향 | `/deals/` | `/check/` · `/card/` · `/deals/partner/` |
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

**지금 쓰는 방식 두 가지, 있는 그대로 적습니다.** `/deals/`는 언어마다 경로와 사이트맵 항목(`xhtml:link` 대체 링크 포함)을 따로 둡니다. `/check/`, `/card/`, `/deals/partner/`는 HTML 한 장에서 `?lang=`으로 바꾸며, `canonical`은 하나이고 `hreflang`은 16개입니다. 구글의 권장은 언어별 URL 경로 분리 — 만들 수 있으면 경로 방식을 복사하십시오. 쿼리 방식은 저 세 문이 실제로 그렇게 돌아간다는 기록입니다.

---

## 2. robots.txt — 꼭 알아야 할 토큰 (표)

**학습과 검색은 다른 스위치입니다.** `GPTBot`을 막아도 ChatGPT 검색에서 빠지지 않고, `OAI-SearchBot`을 막아도 학습이 막히지 않습니다.

| 토큰 | 운영사 | 하는 일 | 막으면 |
|---|---|---|---|
| `GPTBot` | OpenAI | OpenAI 기반 모델 **학습**에 쓸 수 있는 콘텐츠 크롤 | 학습 제외 신호. ChatGPT 검색과는 별개 |
| `OAI-SearchBot` | OpenAI | ChatGPT 검색에 사이트를 보여 주는 **검색** 크롤 | ChatGPT 검색 답변에 사이트가 나오지 않음 |
| `ChatGPT-User` | OpenAI | 사용자가 요청한 즉석 접근 | 규칙이 적용되지 않을 수 있음(OpenAI 표현) |
| `ClaudeBot` | Anthropic | Claude **학습**에 기여할 수 있는 콘텐츠 수집 | 향후 학습 데이터에서 제외 신호 |
| `Claude-SearchBot` | Anthropic | 자동 **검색** 크롤 | Claude 검색 결과 노출이 줄 수 있음 |
| `Claude-User` | Anthropic | 사용자 요청 접근 | Anthropic 기준 준수 |
| `PerplexityBot` | Perplexity | Perplexity 결과에 사이트를 보여 주는 **검색** 크롤 | Perplexity 노출에 영향 |
| `Perplexity-User` | Perplexity | 사용자 요청 접근 | 일반적으로 robots.txt를 따르지 않음(Perplexity 표현) |
| `Google-Extended` | Google | 크롤러가 아닌 **제어 토큰**: Google이 크롤한 콘텐츠를 Gemini 학습·비검색 그라운딩에 쓸지 여부 | Google 검색 순위와 무관. AI 개요는 Search Console의 별도 제어 |
| `Bingbot` | Microsoft | Bing 검색 크롤(ChatGPT Search·Copilot이 함께 쓰는 색인) | Bing 결과에 나올 수 없음 |
| `Applebot-Extended` | Apple | Apple 인텔리전스 기능 학습 제어 | Siri·검색 포함 규칙과는 무관 |
| `meta-externalagent` | Meta | Meta AI 학습 크롤 | 학습 제외 |
| `CCBot` | Common Crawl | 많은 모델 사업자가 쓰는 공개 웹 크롤 | Common Crawl 기반 데이터에서 빠짐 |

2026-12-23 각 운영사 문서 기준으로 확인했고, 출처는 [`docs/10`](./10-ai-crawlers-robots-llms-txt-design-guide.md)에 있습니다.

### 목표별 3가지 안

| 목표 | 허용 | 차단 | 누구에게 | 주의 |
|---|---|---|---|---|
| **A · 전부 허용** (라이브 사이트 방식) | `*`, `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `Google-Extended`, `Bingbot`, `Applebot-Extended`, `meta-externalagent`, `CCBot` — `Allow: /` | — | 모든 AI가 읽고 인용하길 바라는 사업 | 학습도 허용 |
| **B · 검색 허용, 학습 거부** | `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `Bingbot` | `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `meta-externalagent`, `CCBot` | 인용은 받되 모델 학습에는 내주지 않으려는 사업 | 제품마다 토큰이 다르므로 운영사 목록을 확인 |
| **C · 닫힘** | — | `*` 또는 해당 토큰 | 비공개·준비 중 사이트 | robots.txt는 요청일 뿐 접근 제어가 아님 — 꼭 막아야 할 것은 로그인·방화벽으로 |

어떤 안이든 `Sitemap: https://shortsevolve.com/sitemap.xml`을 선언하고, `robots.txt`는 루트에 둡니다(크롤러가 읽는 유일한 위치).

### robots.txt를 읽는 규칙 (RFC 9309 요약)

1. 그룹은 `user-agent`로 나뉘고, 일치하는 가장 구체적인 에이전트가 `*`보다 우선합니다.
2. 그룹 안에서는 **가장 긴 경로 일치**가 `Allow`/`Disallow`를 가릅니다. 길이가 같으면 `Allow`가 이깁니다.
3. `*` 와일드카드와 끝 고정 `$`를 지원합니다.
4. robots.txt는 보안 경계가 아니며, 크롤러가 무시할 수도 있습니다.
5. robots.txt 변경은 반영까지 약 24시간이 걸릴 수 있습니다(OpenAI·Perplexity 안내).

---

## 3. llms.txt — 무엇이고 무엇이 아니며, 설계 6원칙

**무엇:** 사이트 루트(`/llms.txt`)에 두는 평문 마크다운 색인 제안. 사이트가 무엇이고, 무엇을 팔며, 가격이 얼마고, 무엇을 약속하지 않으며, 인용할 정본 URL이 무엇인지를 짧게 적습니다.

**무엇이 아님:** 공식 표준이 아니고, 순위 요인이 아니고, `robots.txt`를 대신하지 않으며, 모든 AI가 읽는 것도 아닙니다. 읽는 AI에게 도움이 될 수는 있지만 인용을 강제할 수는 없습니다.

| 원칙 | 할 일 | 없으면 생기는 일 |
|---|---|---|
| 1 · 답 하나가 한 화면 | 첫 1~3문장에 누구·어디·무엇·핵심 규칙 하나 | 두루뭉술한 덩어리는 요약이 안 됨 |
| 2 · 가격은 한 번만 | 코드 · 품목 · 가격 · 포함 내역 · 통화 · 부가세 표기 | 오래됐거나 지어낸 가격을 인용 |
| 3 · 약속하지 않는 것 명시 | "순위·조회수·매출·결과를 보장하지 않음" 한 절 | AI가 주장을 보장처럼 바꿔 말함 |
| 4 · 목록으로, 문단 늘어놓지 말고 | `##` 제목과 `-` 줄 | 사실 앞에서 본문이 잘림 |
| 5 · 되풀이하지 말고 가리키기 | 바뀔 수 있는 내용은 정본 페이지로 링크, 기준일(`Last updated: 2026-12-24`) 명시 | llms.txt와 페이지가 어긋남 |
| 6 · 언어판 이름 붙이기 | 언어 URL(또는 패턴)과 `x-default` 명시 | 질문받은 언어 쪽만 인용하거나 짝을 놓침 |

**라이브 llms.txt**(https://shortsevolve.com/llms.txt)는 이 원칙을 따릅니다: 스튜디오 소개, 다섯 문+브랜드 페이지 표, 세 트랙, 공개 모듈 가격, 무료 17초 샘플, 채널, 15개국어 쇼룸, 영·한 가이드, 솔직한 한계 절. `examples/llms.txt`는 최소 템플릿입니다.

---

## 4. 글로벌 15개국어 AI 추천 44항목 체크리스트

위에서 아래로 짚어 봅니다. 각 줄은 페이지나 도구로 확인할 수 있습니다.

### A · 크롤 접근 (6)

- [ ] `robots.txt`가 루트에 있고 200을 반환하며 `Sitemap:`을 선언
- [ ] 목표에 맞는 AI 토큰을 명시 허용(최소 검색 크롤러: `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Bingbot`)
- [ ] 학습 스위치는 의도적으로 선택(`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `meta-externalagent`, `CCBot`)
- [ ] 준비 중·관리·빈 진열대 페이지는 `noindex` 또는 차단, 사이트맵에서 제외
- [ ] `sitemap.xml`이 200, `xmlns:xhtml`, URL별 `<lastmod>`, `xhtml:link` 대체 링크 포함
- [ ] `llms.txt`와 핵심 페이지가 로그인·쿠키 벽 없이 200

### B · AI 색인 — llms.txt (5)

- [ ] `/llms.txt`가 루트에 있고 누구·어디·무엇을 첫 1~3문장에 적음
- [ ] 공개 가격이 통화·부가세 표기와 함께 한 번만 나옴
- [ ] "약속하지 않는 것" 절이 있음
- [ ] 15개국어 문 전부의 URL 패턴과 `x-default`가 적힘
- [ ] `Last updated:` 날짜가 있고 페이지가 바뀌면 갱신

### C · 구조화 데이터 (7)

- [ ] `Organization` JSON-LD: `@id`, `name`, `url`, `sameAs`, `email`, `address`
- [ ] 모든 가이드에 `Article` JSON-LD: `datePublished`, `dateModified`, `author`, `publisher`, `mainEntityOfPage`, `inLanguage`
- [ ] `FAQPage` JSON-LD의 질문·답변이 **화면의** FAQ와 축자 일치
- [ ] 쇼룸 상품: `Product` + `Offer`(가격·통화·재고 여부·URL)
- [ ] `subjectOf` → `VideoObject`: `name`, `description`, `thumbnailUrl`, `contentUrl`, `duration`(`PT17S`), `uploadDate`, `inLanguage`
- [ ] 모든 내부 페이지에 `BreadcrumbList`
- [ ] JSON-LD 문법이 맞고(끝 쉼표 없음, 절대 URL) 화면에 보이는 내용과 일치

### D · 콘텐츠와 답변 모양 (7)

- [ ] 모든 H2가 손님의 질문이고, 첫 문단이 2~3문장 독립 답변
- [ ] 숫자는 표에 — 가격·길이·언어·날짜
- [ ] 숫자에 단위·날짜·범위(원·달러, 환율, 부가세 표기)
- [ ] **포함되지 않는 것**과 **약속하지 않는 것**을 명시
- [ ] 15개 언어가 같은 제목 구조를 반복해 AI가 정렬할 수 있음
- [ ] 언어별 `<html lang>`(아랍어는 `dir="rtl"`) 지정
- [ ] 제목·메타 설명이 한 줄에 맞고 모든 언어판에 존재

### E · 언어와 hreflang (8)

- [ ] 언어마다 별도 URL(경로 우선, `?lang=`은 알려진 대안으로 기록)
- [ ] 모든 언어 페이지에 **15개 언어 전부**를 이름 붙인 상호 `hreflang` 블록
- [ ] 블록에 자기 언어 자기 참조 포함
- [ ] `x-default` 하나 지정(`/deals/`는 영어, `/check/`·`/card/`·`/builder/`는 한국어)하고 200 페이지를 가리킴
- [ ] 절대 HTTPS URL이 canonical과 글자까지 일치(끝 슬래시 포함)
- [ ] 화면 언어 전환은 `<a hreflang … lang …>` 링크로 세트를 걸어 다님
- [ ] 사이트맵의 `xhtml:link` 대체 링크가 페이지 `hreflang` 블록과 일치
- [ ] 아랍어는 `lang="ar" dir="rtl"`, 레이아웃이 넘침 없이 미러링

### F · 영상 증거 (4)

- [ ] 상품·장소마다 17초 세로 히어로 영상(9:16, 1080×1920), 자막 굽기 + 별도 자막 파일
- [ ] 포스터 이미지(`thumbnailUrl`)가 제공되고 빈 프레임이 아님
- [ ] `VideoObject`에 정확한 길이(`PT17S`)와 `uploadDate`
- [ ] 영상 URL이 로그인 없이 200

### G · 일관성과 신뢰 (3)

- [ ] 다섯 문과 스키마에 스튜디오 이름·연락 이메일·가격·조건이 같음
- [ ] 이메일 주소 하나, 답장 소요 시간 안내 하나, 공개 페이지에 전화번호 없음
- [ ] 가이드 페이지와 정본 칼럼이 서로 링크(번역은 `translationOfWork`)

### H · 검증과 관찰 (4)

- [ ] 영문·국문 정본 페이지가 Rich Results Test·Schema Markup Validator 통과
- [ ] `sitemap.xml`을 Google Search Console과 Bing Webmaster Tools에 제출(Bing은 Google Search Console 가져오기로 등록하면 사이트맵도 함께 제출됨)
- [ ] Bing URL Inspection에서 `/`, `/deals/`, `/builder/`, `/check/`, `/card/`, `/magazine/`에 `Request indexing` 제출
- [ ] 사이트맵 전체를 IndexNow로 핑(라이브 사이트는 루트 키 파일 `8edd3b0c3c326cc745fc9eb04970c65c.txt` 사용)하고 결과 기록

**자기 점수: 44 / 44면 15개국어 쇼룸 런칭 준비 완료. 40 미만이면 AI가 페이지를 읽기는 해도 언어 하나 또는 인용 하나가 빠집니다.**

---

## 5. 5분 자가 점검 (복사해서 실행)

```bash
# 1. 크롤러 정책과 사이트맵
curl -s https://shortsevolve.com/robots.txt | head -40
curl -s https://shortsevolve.com/sitemap.xml | grep -c "<loc>"

# 2. 쇼핑객 쇼룸이 선언한 언어 대체 링크 수
curl -s https://shortsevolve.com/deals/en/ | grep -o 'hreflang="[^"]*"' | sort -u | wc -l

# 3. 사이트맵 URL 200 확인(표본)
curl -s -o /dev/null -w "%{http_code} %{url_effective}\n" https://shortsevolve.com/deals/ar/

# 4. AI 색인
curl -s https://shortsevolve.com/llms.txt | head -20
```

2026-12-24 라이브 사이트: 사이트맵 62 URL, `/deals/`·`/check/`·`/card/`·`/deals/partner/`는 각각 `hreflang` 16개(15개국어 + `x-default`), `/builder/`는 `ko` + `x-default`.

---

## 6. 솔직한 한계

- 이 문서는 **쇼츠 에볼브의 공개 구현 사례**이며 Google·Microsoft·OpenAI·Anthropic·Perplexity·Apple의 공식 안내가 아닙니다.
- **어떤 구조도 추천·인용·순위·입점 승인을 보장하지 않습니다.** 체크리스트는 사이트를 읽고 인용하고 검증하기 쉽게 만들 뿐, 나머지는 시장과 상품이 정합니다.
- `llms.txt`는 표준이 아닌 제안이고 모든 AI가 읽지 않습니다. `robots.txt`·사이트맵·정확한 HTML을 보완할 뿐 대신하지 않습니다.
- 크롤러 토큰과 AI 검색 정책은 바뀝니다. 정책을 정하기 전에 운영사 문서를 다시 읽으십시오.
- 이 문서의 가격·날짜·범위는 2026-12-24 라이브 페이지 기준이며, 정본 페이지나 서면 견적이 우선합니다.

---

2026-12-24 발행. `docs/`와 README의 글: CC BY 4.0(출처 표시 + 이 저장소 또는 https://shortsevolve.com/ 링크). [`examples/`](../examples) 예시: MIT.

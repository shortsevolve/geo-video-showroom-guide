# GEO 영상 쇼룸 가이드 (한국어 요약)

**AI가 읽고 인용하는 쇼룸을 만드는 공개 실무 자료 — 제품·매장마다 17초 세로 영상 하나, AI 답변 엔진이 읽고 인용할 수 있는 구조화된 목록, 그리고 그것을 묶는 JSON-LD·`llms.txt`·`hreflang`.**

이 저장소는 숏츠 에볼브(Shorts Evolve)의 영문 가이드와 AI 미니 쇼룸 데모에서 실제로 쓰는 공개 구현을 정리한 것입니다.

## 정본 링크

| 구분 | 주소 |
|---|---|
| 영문 정본 칼럼 | https://shortsevolve.com/global/guide/irreplaceable-ai-geo-showroom.html |
| 국문 본질 칼럼 | https://shortsevolve.com/guide/irreplaceable-ai-geo-showroom.html |
| 트랙 2 제휴사 입점 (14개국어) | https://shortsevolve.com/deals/partner/ |
| ③ 무료 AI 추천 진단서 (2026-12-23) | https://shortsevolve.com/check/ |
| ③ 에볼브 링크 — 0원 입구 3종 | https://shortsevolve.com/free/ |
| ④ 디지털 명함 · 링크 허브 | https://shortsevolve.com/card/ · https://shortsevolve.com/hub/ |
| ⑤ 라이트실드 브랜드 페이지 (7개국어) | https://shortsevolve.com/tape/ |
| 미국 수출 칼럼 — 영문 (2026-12-23) | https://shortsevolve.com/global/guide/us-export-amazon-showroom-llc.html |
| 미국 수출 칼럼 — 국문 (2026-12-23) | https://shortsevolve.com/guide/us-export-amazon-showroom-llc.html |
| AI가 읽는 미니 쇼룸 (라이브 데모) | https://shortsevolve.com/global/showroom/ |
| 영문 가이드 목록 | https://shortsevolve.com/global/guide/ |
| AI 색인 (`llms.txt`) | https://shortsevolve.com/llms.txt |
| 사이트맵 | https://shortsevolve.com/sitemap.xml |
| 크롤러 정책 (`robots.txt`) | https://shortsevolve.com/robots.txt |

## 두 트랙

한 도메인 아래에 두 갈래 트랙이 있습니다. 고객과 색인 상태는 다르지만, 약속하는 것과 약속하지 않는 것의 기준은 같습니다.

| 트랙 | 공식명 | 주소 | 대상 | 상태 (2026-12-23) |
|---|---|---|---|---|
| 트랙 1 | **쇼츠 에볼브 (Shorts Evolve)** — B2B 도맡아 제작 스튜디오 | https://shortsevolve.com/ | 브랜드·병원·프랜차이즈 | 라이브·색인됨. 아래 A·B·C·D 단가표는 트랙 1의 견적 기준 |
| 트랙 2 | **에볼브 게이트 (Evolve Gate)** — 글로벌 원딜·OEM 쇼룸 | https://shortsevolve.com/deals/ | 쇼핑객·제조사(입점: https://shortsevolve.com/deals/partner/ — 라이브, `index, follow`) | 쇼핑객 쇼룸 14개국어 라이브 · 2026-12-22부터 `index, follow`. 첫 상품은 자사 디지털 스타터 제품의 72시간 타임딜(정가 200,000원 → 타임딜 99,000원, 부가세 별도 · US$75), 2026-12-23 09:00 ~ 12-26 09:00 KST, 선결제 0원 무료 예약 |

지키는 경계 두 가지:

- **본진과 B2B 페이지는 트랙 2로 링크하지 않습니다.** 두 트랙은 각자의 문이며, 함께 소개하는 것은 사이트 밖에서입니다.
- **빈 진열대는 색인하지 않습니다.** 트랙 2의 쇼핑객 페이지는 진열대가 비어 있는 동안 `noindex, nofollow`로 두었고, 첫 상품이 열리는 변경과 같은 커밋에서 `noindex`를 떼며 사이트맵·`llms.txt`에 올렸습니다.

전체 URL 지도와 트랙별 색인 정책은 [`docs/05-three-tracks-architecture.md`](./docs/05-three-tracks-architecture.md)에 있습니다.

### 다섯 개의 살아 있는 문 (2026-12-23)

한 도메인, 다섯 개의 살아 있는 문. 손님은 어느 문으로 들어와도 되고, 각 문은 따로 서 있어도 같은 스튜디오 사실을 말합니다. 57개 URL `sitemap.xml`과 `llms.txt`가 다섯 문을 모두 적습니다.

| 문 | URL | 핵심 역할 | 언어 | 색인 |
|---|---|---|---|---|
| ① **본진** — 쇼츠 에볼브 | `/` · `/global/` · `/cube/` · `/guide/` · `/hospital/` · `/franchise/` · `/brand/` | 딥 에메랄드 AI 영상 스튜디오 — A·B·C·D 단가표(완전체 US$3,460), 63초 쇼릴, GEO·AEO 영상 3편, 계약 기준·FAQ, 17초 무료 샘플 신청 | 국문 + 영문 | `index, follow` |
| ② **글로벌 쇼룸 (에볼브 게이트)** — Evolve Gate | `/deals/`(14개국어) · `/deals/partner/`(14개국어) · `/deals/starter-1plus1/` · `/deals/logo-3d-motion/` | 14개국어 쇼핑객 쇼룸 — 72시간 타임딜 99,000원(US$75) / 2호 49,000원(US$39), 선결제 0원 무료 예약; 제휴사 입점 — 입점비 0원·위탁수수료 0%·월 2회 정산 | 14개국어 + `x-default` | `index, follow` |
| ③ **진단실 (순백 A4)** — AI 추천 진단서(무료) · 에볼브 링크 | `/check/` · `/free/` | 무료 5축 AI 추천 인바디 점수(약 1분, "참고용 시뮬레이션" 표기) + 무료 GEO 전자명함·17초 시안 신청; `/free/` — 40초 GEO 자가진단, 1개국어 GEO 전자명함, 미국·14개국 진출 진단 | 국문 | `index, follow` |
| ④ **명함·허브 (웜 아이보리)** | `/card/` · `/hub/` · `/card/hospital/` | 1장 디지털 명함(한유진 제작총괄 팀장, `.vcf`·QR); 1페이지 링크 허브 — 1장 얼굴 + 4개 문 + 17초 무료 샘플 신청서 | 국문 | `index, follow` |
| ⑤ **브랜드 페이지** — 라이트실드 | `/tape/` (+ `en/ ja/ zh/ hi/ es/ fr/`) | 야간 안전 반사 테이프 — 무료 사전예약(0원·예약금 없음), 파트너 신청, 1장 초압축 신청서 | 7개국어 | `index, follow` |

준비 중인 `/builder/`(넥스트 에볼브)는 `noindex, nofollow`이며 사이트맵에서 빠져 있습니다. 다섯 문의 전체 기준서 — **구시대 홈페이지 vs GEO 페이지의 4대 차이**, **대형 몰 상품 페이지 vs 14개국어 GEO 쇼룸 비교**, AI 어시스턴트가 인용하는 FAQ — 는 [`docs/08-five-sites-and-geo-reference.ko.md`](./docs/08-five-sites-and-geo-reference.ko.md) (English: [`docs/08-five-sites-and-geo-reference.md`](./docs/08-five-sites-and-geo-reference.md))에 있습니다.

## 핵심 요약 3줄

- **검색의 변화:** 포털 키워드 1등(SEO)의 시대에서 **AI가 먼저 추천하고 인용하는 GEO(Generative Engine Optimization)** 의 시대로. **「검색의 종말(The End of Search)」** — 검색 결과 목록이 손님의 유일한 문이 아니게 된 시대에는, 손님의 언어로 사실을 말하는 쇼룸이 답입니다 ([`docs/06`](./docs/06-the-end-of-search-and-14-language-showroom.md)).
- **미국 수출 적용 예:** [중소기업 미국 수출 마케팅 가이드](https://shortsevolve.com/guide/us-export-amazon-showroom-llc.html) · [English](https://shortsevolve.com/global/guide/us-export-amazon-showroom-llc.html) · [`docs/07`](./docs/07-us-export-amazon-showroom-llc.md)
- **GEO 매거진 첫 칼럼(2026-12-23):** [AI 추천 진단서 5축 기준과 14개국어 GEO 쇼룸이 폐쇄형 대형 몰보다 AI 추천에 유리한 구조적 이유](https://shortsevolve.com/magazine/ai-recommendation-5axis-geo-showroom.html) · [`docs/09`](./docs/09-ai-recommendation-5axis-vs-closed-marketplace.md) · 매거진 목록 https://shortsevolve.com/magazine/
- **GEO 매거진 2차 칼럼(2026-12-23):** [AI 크롤러별 robots.txt·llms.txt 설계 가이드 — GPTBot·OAI-SearchBot·ClaudeBot·PerplexityBot·Google-Extended](https://shortsevolve.com/magazine/ai-crawler-robots-llms-txt-guide.html) · [`docs/10`](./docs/10-ai-crawlers-robots-llms-txt-design-guide.md)
- **GEO 매거진 3호(첫 영문, 2026-12-24):** [How Do AI Assistants Recommend B2B Brands and Clinics in 2026? — 14-Language GEO Showroom & Cost Guide](https://shortsevolve.com/magazine/how-ai-assistants-recommend-b2b-brands-clinics.html) · [`docs/11`](./docs/11-how-ai-assistants-recommend-b2b-brands-clinics-geo-showroom-cost-guide.md)
- **따로 맡기면 끊기는 동선:** 영상·홈페이지·마케팅을 세 곳에 따로 맡기면 비용은 커지고, 고객이 와도 구매로 이어지지 않습니다.
- **해답 A·B·C·D:** A(17초 AI 영상) · B(5채널 확산) · C(14개국어 쇼룸·GEO) · D(구글 쇼핑 피드)를 한 몸으로 설계합니다.

## A · B · C · D 네 블록

- **A · AI 영상** — 17초 세로 히어로, 22~25초 본편, 30~45초 서비스 편. 9:16 · 1080×1920, 자막은 영상에 굽고 별도 파일로도 드립니다.
- **B · 5채널** — 유튜브 · 인스타그램 · 틱톡 · 페이스북 · 스레드. 프로필·소개·연락처·영업시간을 한 글자까지 같게 맞춥니다.
- **C · 쇼룸·GEO** — 한국어·영어·일본어·중국어·스페인어·프랑스어·힌디어·독일어·아랍어(RTL)·포르투갈어·이탈리아어·태국어·인도네시아어·베트남어 14개 언어 페이지, 질문형 소제목, 표, FAQ, JSON-LD, `llms.txt`, `hreflang`.
- **D · 구글 쇼핑 피드** — 표준 상품 피드와 `Product` / `Offer` 구조화 데이터를 판매자 센터·글로벌 쇼핑몰에 연결.

현재 영문 단가(A–D, 부가세 별도): A-1 US$580 · A-2 US$1,160 · A-3 US$1,740 · B 5채널 US$375 · C 홈페이지 US$220 · C 14개국어 쇼룸 애드온 US$450 · C 풀 세트(14개 언어) US$970 · D 5대 쇼핑몰 US$375 · 완전체 US$3,460(약 470만 원). 최신 판가는 위 정본 페이지를 기준으로 합니다.

## AI가 먼저 읽는 7가지

1. **크롤 허용** — `robots.txt`에 GPTBot · OAI-SearchBot · ChatGPT-User · ClaudeBot · PerplexityBot · Google-Extended · Bingbot 등을 명시 허용하고 사이트맵을 선언
2. **AI 색인** — 루트의 `llms.txt`에 사이트 소개, 가격, 인용할 정본 URL을 간결한 마크다운으로
3. **본문과 일치하는 JSON-LD** — `Organization` · `Article` · `FAQPage` · `Product` · `Offer` · `VideoObject` · `BreadcrumbList`
4. **질문형 소제목 + 첫 문단에 답** — AI가 그대로 인용하는 단위
5. **숫자·단위·날짜·범위** — 실제 가격, 길이, 파일 규격, 포함/미포함, **약속하지 않는 것까지**
6. **모든 곳의 사실을 같게** — 이름·주소·전화·이메일·가격·조건을 사이트·스키마·SNS 프로필에 동일하게
7. **언어판 상호 연결** — `en` ↔ `ko` 상호 `hreflang` + `x-default`

## 저장소 구성

| 경로 | 내용 |
|---|---|
| `docs/01-geo-checklist.md` | GEO 25항목 점검표 (크롤·구조화 데이터·콘텐츠·언어·일관성·검증) |
| `docs/02-structured-data-examples.md` | JSON-LD 예제 해설 — `Article` + `FAQPage`, `Product` + `Offer` + `VideoObject` |
| `docs/03-multilingual-showroom.md` | 다국어 URL 구조, 상호 `hreflang`, 언어 전환, 사이트맵 대체 링크 — 14개국어 에볼브 게이트 쇼룸 포함 |
| `docs/04-ai-crawlers-and-llms-txt.md` | 운영사별 AI 크롤러 이름, 복사해 쓰는 `robots.txt`, `llms.txt` 템플릿 |
| `docs/05-three-tracks-architecture.md` | 두 트랙(쇼츠 에볼브·에볼브 게이트) URL 지도와 트랙별 색인 정책 |
| `docs/07-us-export-amazon-showroom-llc.md` | 중소기업 미국 수출 — 아마존 US 입점 전 6단계, 17.00초 구조, 14개국어 제품 쇼룸, 미국 법인(LLC)·EIN·주소·우편 비서, 미국 진출 올인원(구성·진행 조건은 문의 시 개별 맞춤 견적) |
| `docs/06-the-end-of-search-and-14-language-showroom.md` | 「검색의 종말」과 14개국어 GEO 쇼룸 — 14개 언어 `hreflang`·사이트맵 블록, 오픈 당일 점검표, 솔직한 한계 |
| `docs/08-five-sites-and-geo-reference.ko.md` · [English](./docs/08-five-sites-and-geo-reference.md) | 다섯 개의 살아 있는 문(2026-12-23), 구시대 홈페이지 vs GEO 4대 차이, 대형 몰 vs 14개국어 GEO 쇼룸 비교, AI가 인용하는 FAQ 12문 |
| `docs/09-ai-recommendation-5axis-vs-closed-marketplace.md` | 5축 AI 추천 진단서(무료 `/check/`) 기준 — 5축과 구간(0–39·40–69·70–84·85–100), 폐쇄형 대형 몰 상품 페이지 vs 14개국어 GEO 쇼룸 5축 비교, 점수는 참고용 시뮬레이션이라는 정직 표기 |
| `docs/10-ai-crawlers-robots-llms-txt-design-guide.md` | AI 크롤러별 robots.txt·llms.txt 설계 가이드 — GPTBot·OAI-SearchBot·ClaudeBot·PerplexityBot·Google-Extended와 동반 토큰, 목표별 3가지 안, RFC 9309 그룹·최장 경로 규칙, llms.txt 템플릿, 정직한 한계 |
| `docs/11-how-ai-assistants-recommend-b2b-brands-clinics-geo-showroom-cost-guide.md` | AI는 B2B 브랜드와 병·의원을 어떻게 추천하는가(첫 영문, 2026-12-24) — 5축 100점 AI 추천 진단서, 6가지 구조적 빈틈, 14개국어 페이지 구성, 의료광고 규정 안의 병원 콘텐츠, 17초 영상 인용 증거, 2026-12-24 공개 단가표(KRW·USD), 정직한 한계 |
| `examples/*.jsonld` · `examples/llms.txt` · `examples/robots.txt` | 그대로 복사해 고칠 수 있는 예제 |

## 솔직한 한계

- 이 저장소는 **숏츠 에볼브의 공개 구현 사례**입니다. 구글·오픈AI·앤스로픽·퍼플렉시티·마이크로소프트·애플의 공식 문서가 아닙니다.
- **어떤 AI가 특정 사업을 반드시 추천하도록 보장할 수는 없습니다.** 이 구조는 사이트를 AI가 읽고 인용하고 검증하기 쉽게 만들 뿐입니다.
- 가격·조건은 2026년 12월 정본 페이지 기준입니다. 실제로 의존할 내용은 정본 페이지나 서면 견적을 확인하십시오.

## 라이선스

- `docs/`와 README의 글: **CC BY 4.0** (출처 표시 + 저장소 또는 정본 칼럼 링크)
- `examples/`의 JSON-LD·`robots.txt`·`llms.txt`: **MIT**

---

운영: 쇼츠 에볼브 (Shorts Evolve) · 서울 · https://shortsevolve.com/ · shortsevolve.ai@gmail.com

# GEO 영상 쇼룸 가이드 (한국어 요약)

**AI가 읽고 인용하는 쇼룸을 만드는 공개 실무 자료 — 제품·매장마다 17초 세로 영상 하나, AI 답변 엔진이 읽고 인용할 수 있는 구조화된 목록, 그리고 그것을 묶는 JSON-LD·`llms.txt`·`hreflang`.**

이 저장소는 숏츠 에볼브(Shorts Evolve)의 영문 가이드와 AI 미니 쇼룸 데모에서 실제로 쓰는 공개 구현을 정리한 것입니다.

## 정본 링크

| 구분 | 주소 |
|---|---|
| 영문 정본 칼럼 | https://shortsevolve.com/global/guide/irreplaceable-ai-geo-showroom.html |
| 국문 본질 칼럼 | https://shortsevolve.com/guide/irreplaceable-ai-geo-showroom.html |
| AI가 읽는 미니 쇼룸 (라이브 데모) | https://shortsevolve.com/global/showroom/ |
| 영문 가이드 목록 | https://shortsevolve.com/global/guide/ |
| AI 색인 (`llms.txt`) | https://shortsevolve.com/llms.txt |
| 사이트맵 | https://shortsevolve.com/sitemap.xml |
| 크롤러 정책 (`robots.txt`) | https://shortsevolve.com/robots.txt |

## 핵심 요약 3줄

- **검색의 변화:** 포털 키워드 1등(SEO)의 시대에서 **AI가 먼저 추천하고 인용하는 GEO(Generative Engine Optimization)** 의 시대로.
- **따로 맡기면 끊기는 동선:** 영상·홈페이지·마케팅을 세 곳에 따로 맡기면 비용은 커지고, 고객이 와도 구매로 이어지지 않습니다.
- **해답 A·B·C·D:** A(17초 AI 영상) · B(5채널 확산) · C(7개국어 쇼룸·GEO) · D(구글 쇼핑 피드)를 한 몸으로 설계합니다.

## A · B · C · D 네 블록

- **A · AI 영상** — 17초 세로 히어로, 22~25초 본편, 30~45초 서비스 편. 9:16 · 1080×1920, 자막은 영상에 굽고 별도 파일로도 드립니다.
- **B · 5채널** — 유튜브 · 인스타그램 · 틱톡 · 페이스북 · 스레드. 프로필·소개·연락처·영업시간을 한 글자까지 같게 맞춥니다.
- **C · 쇼룸·GEO** — 한국어·영어·일본어·중국어·스페인어·프랑스어·힌디어 7개 국어 페이지, 질문형 소제목, 표, FAQ, JSON-LD, `llms.txt`, `hreflang`.
- **D · 구글 쇼핑 피드** — 표준 상품 피드와 `Product` / `Offer` 구조화 데이터를 판매자 센터·글로벌 쇼핑몰에 연결.

현재 영문 단가(A–D, 부가세 별도): A-1 US$580 · A-2 US$1,160 · A-3 US$1,740 · B 5채널 US$375 · C 홈페이지 US$220 · C 풀 세트(7개 국어) US$970 · D 5대 쇼핑몰 US$375 · 완전체 US$3,460(약 470만 원). 최신 판가는 위 정본 페이지를 기준으로 합니다.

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
| `docs/03-multilingual-showroom.md` | 7개 국어 URL 구조, 상호 `hreflang`, 언어 전환, 사이트맵 대체 링크 |
| `docs/04-ai-crawlers-and-llms-txt.md` | 운영사별 AI 크롤러 이름, 복사해 쓰는 `robots.txt`, `llms.txt` 템플릿 |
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

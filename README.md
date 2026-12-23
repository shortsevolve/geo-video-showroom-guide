# GEO Video Showroom Guide

**A practical, open reference for an AI-readable showroom: one short vertical video per product or place, a structured listing that answer engines can read and quote, and the markup and files that hold it together.**

This repository documents the public implementation behind the Shorts Evolve global guide and live demo showroom. The pages and structured data described here are live at:

| What | URL |
|---|---|
| Canonical column — English | https://shortsevolve.com/global/guide/irreplaceable-ai-geo-showroom.html |
| Canonical column — Korean | https://shortsevolve.com/guide/irreplaceable-ai-geo-showroom.html |
| Track 1 — Shorts Evolve (쇼츠 에볼브), B2B studio | https://shortsevolve.com/ |
| Track 2 — Evolve Gate (에볼브 게이트), one-deal & OEM showroom portal | https://shortsevolve.com/deals/ |
| Track 2 — supplier partner listing (14 languages) | https://shortsevolve.com/deals/partner/ |
| ③ Free AI recommendation diagnosis — AI 추천 진단서 (2026-12-23) | https://shortsevolve.com/check/ |
| ③ Evolve Link — zero-cost entry, 3 tools | https://shortsevolve.com/free/ |
| ④ Digital business card · link hub | https://shortsevolve.com/card/ · https://shortsevolve.com/hub/ |
| ⑤ LightShield brand page (7 languages) | https://shortsevolve.com/tape/ |
| US export column — English (2026-12-23) | https://shortsevolve.com/global/guide/us-export-amazon-showroom-llc.html |
| US export column — Korean (2026-12-23) | https://shortsevolve.com/guide/us-export-amazon-showroom-llc.html |
| Live AI-discoverable mini showroom (demo) | https://shortsevolve.com/global/showroom/ |
| English guide index | https://shortsevolve.com/global/guide/ |
| AI index (`llms.txt`) | https://shortsevolve.com/llms.txt |
| Sitemap | https://shortsevolve.com/sitemap.xml |
| Crawler policy (`robots.txt`) | https://shortsevolve.com/robots.txt |

The example markup in [`examples/`](./examples) is taken from those pages, with identifying content where a demo listing is involved kept as it is published.

---

## 1. What we mean by GEO

**GEO — Generative Engine Optimization** — is preparing a site and its surrounding pages so that AI answer engines (ChatGPT, Perplexity, Gemini, Claude and others) can find, parse, quote and cite the business accurately.

- **SEO** competes for a position in a list of links. A ranked page can still be ignored by an answer engine if the text is vague or unstructured.
- **GEO** competes to be one of the few sources an answer is built from. The page has to say clearly: who you are, what you sell, what it costs, what is included, what is not promised, and how to start.

GEO does not replace SEO or good products. It is the same content discipline applied to a second reader: a machine that summarises instead of clicking.

**The End of Search (검색의 종말)** is the name we use for the shift behind this work: the ranked list of links stops being the only, or the main, door a buyer walks through; an assistant reads the structured pages and recommends. The practical answer is a showroom that states its facts in the buyer's language. Our Evolve Gate showroom runs in fourteen languages, and the checklist for it is in [`docs/06-the-end-of-search-and-14-language-showroom.md`](./docs/06-the-end-of-search-and-14-language-showroom.md).

The latest live column applies the same method to US export: **[US Export Marketing for Korean SMEs: 17-Second Shorts Before the Amazon Listing, a 14-Language Product Showroom and a US LLC in One Stop](https://shortsevolve.com/global/guide/us-export-amazon-showroom-llc.html)** (Korean: https://shortsevolve.com/guide/us-export-amazon-showroom-llc.html), with the repository notes in [`docs/07`](./docs/07-us-export-amazon-showroom-llc.md).

The GEO Magazine (GEO 매거진) opened on 2026-12-23 with its first column: **[AI 추천 진단서 5축 기준과 14개국어 GEO 쇼룸이 폐쇄형 대형 몰보다 AI 추천에 유리한 구조적 이유](https://shortsevolve.com/magazine/ai-recommendation-5axis-geo-showroom.html)** — the five-axis AI Recommendation Report and a structural comparison of a closed large-marketplace listing versus a 14-language GEO showroom — with the repository notes in [`docs/09`](./docs/09-ai-recommendation-5axis-vs-closed-marketplace.md). The second column: **[AI 크롤러별 robots.txt·llms.txt 설계 가이드 — GPTBot·OAI-SearchBot·ClaudeBot·PerplexityBot·Google-Extended](https://shortsevolve.com/magazine/ai-crawler-robots-llms-txt-guide.html)** — which robot token does what, three robots.txt recipes by goal, how robots.txt groups and longest-match are read (RFC 9309), and what llms.txt is and is not — with the repository notes in [`docs/10`](./docs/10-ai-crawlers-robots-llms-txt-design-guide.md). Magazine index: https://shortsevolve.com/magazine/ The third column — the first English edition (2026-12-24): **[How Do AI Assistants Recommend B2B Brands and Clinics in 2026? — 14-Language GEO Showroom & Cost Guide](https://shortsevolve.com/magazine/how-ai-assistants-recommend-b2b-brands-clinics.html)** — what an AI assistant reads before it recommends a B2B brand or a clinic, the five axes of the free AI Recommendation Report, the 14-language showroom and the published 2026 cost table (A-1 US$580 · 14-language showroom US$670 · full ecosystem US$3,460) — with the repository notes in [`docs/11`](./docs/11-how-ai-assistants-recommend-b2b-brands-clinics-geo-showroom-cost-guide.md).

## 2. The two tracks behind these pages

The domain hosts two separate tracks under one studio. Each has its own audience, its own indexing state, and the same published rules about what is and is not promised.

| Track | Official name | URL | For whom | Status (2026-12-23) |
|---|---|---|---|---|
| Track 1 | **Shorts Evolve (쇼츠 에볼브)** — B2B done-for-you studio | https://shortsevolve.com/ | Brands, clinics and franchises that want production delivered and handed over | Live, indexed. The A·B·C·D catalogue in section 3 is the Track 1 quotation. |
| Track 2 | **Evolve Gate (에볼브 게이트)** — global one-deal & OEM showroom portal | https://shortsevolve.com/deals/ | Shoppers and manufacturers (partner listing at https://shortsevolve.com/deals/partner/, live and `index, follow`) | Shopper showroom live in 14 languages and `index, follow` since 2026-12-22: the first listing is a 72-hour time deal for our own digital starter product (regular KRW 200,000 → KRW 99,000, VAT separate; USD 75), 2026-12-23 09:00 – 2026-12-26 09:00 KST, free reservation with 0 won upfront. |

Two boundaries the site keeps on purpose:

- **The main home page and the B2B pages do not link to Track 2.** Each track is its own door; the two are introduced together only from outside the site.
- **A closed shelf is not indexed.** Track 2's shopper page stayed `noindex, nofollow` while its shelves were empty; the `noindex` came off in the same change that opened the first listing, together with its sitemap and `llms.txt` entries.

For the full URL map and the indexing policy per track, see [`docs/05-three-tracks-architecture.md`](./docs/05-three-tracks-architecture.md).

### The five live doors (2026-12-23)

One domain, five live doors. A visitor may arrive through any of them; each door is self-contained and states the same studio facts. The 57-URL `sitemap.xml` and `llms.txt` list all five.

| Door | URLs | Core role | Languages | Indexing |
|---|---|---|---|---|
| ① **Main site (본진)** — Shorts Evolve | `/` · `/global/` · `/cube/` · `/guide/` · `/hospital/` · `/franchise/` · `/brand/` | Deep-emerald AI film studio — A·B·C·D catalogue (US$3,460 complete ecosystem), 63-second showreel, three GEO·AEO films, contract standards and FAQ, free 17-second sample form | KO + EN | `index, follow` |
| ② **Global showroom (에볼브 게이트)** — Evolve Gate | `/deals/` (14 languages) · `/deals/partner/` (14 languages) · `/deals/starter-1plus1/` · `/deals/logo-3d-motion/` | 14-language shopper showroom — 72-hour time deal KRW 99,000 (US$75) / Deal 02 KRW 49,000 (US$39), free reservation 0 won upfront; supplier partner listing — free, 0% consignment fee, twice-monthly settlement | 14 + `x-default` | `index, follow` |
| ③ **Diagnostic room (순백 A4)** — AI 추천 진단서 (무료) · Evolve Link | `/check/` · `/free/` | Free 5-axis AI recommendation "inbody" score (≈1 minute, labelled 참고용 시뮬레이션) + free GEO digital card and 17-second sample request; `/free/` — 40-second GEO self-check, 1-language GEO digital card, US · 14-country readiness check | KO | `index, follow` |
| ④ **Card & hub (웜 아이보리)** | `/card/` · `/hub/` · `/card/hospital/` | One-card digital business card (한유진, Head of Production) with `.vcf` and QR; a one-page link hub — one face, four doors, free 17-second sample form | KO | `index, follow` |
| ⑤ **Brand page** — LightShield | `/tape/` (+ `en/ ja/ zh/ hi/ es/ fr/`) | Night-safety retro-reflective tape — free pre-order (0 won, no deposit), partner sign-up, one compact form | 7 | `index, follow` |

A staging path, `/builder/` (Next Evolve), is in preparation, `noindex, nofollow` and outside the sitemap. The full reference — the five doors, **old-era homepage vs GEO-ready page in four differences**, **a large marketplace listing vs a 14-language GEO showroom**, and the FAQ an AI assistant quotes — is in [`docs/08-five-sites-and-geo-reference.md`](./docs/08-five-sites-and-geo-reference.md) (Korean: [`docs/08-five-sites-and-geo-reference.ko.md`](./docs/08-five-sites-and-geo-reference.ko.md)).

## 3. The four blocks we use

The model in the canonical column is four blocks that only work as a chain:

| Block | What it is | Why it is there |
|---|---|---|
| **A · AI video** | A 17-second vertical hero video, plus 22–25-second main films and 30–45-second service films. 9:16, 1080×1920, subtitles burned in and as a separate file. | The hook that earns the first 3 seconds. |
| **B · Five channels** | YouTube, Instagram, TikTok, Facebook, Threads — the same master cut to each channel's ratio, cover, title and tags; profile, description, contact details and hours made identical. | Distribution, and the same facts everywhere an assistant may look. |
| **C · Showroom & GEO** | A homepage / mini showroom in fourteen languages (Korean, English, Japanese, Chinese, Spanish, French, Hindi, German, Arabic (RTL), Portuguese, Italian, Thai, Indonesian, Vietnamese) with question-shaped headings, tables, FAQ, JSON-LD, `llms.txt`, sitemap and reciprocal `hreflang`. | The citable source and the place a buyer checks the price and buys. |
| **D · Google Shopping feed** | A standard product feed and `Product` / `Offer` structured data connected to Merchant Center and five global marketplaces. | Product cards in search and shopping results. |

A shop can buy them one by one; sales are set up and handed over with no monthly retainer. Current USD list: A-1 US$580 · A-2 US$1,160 · A-3 US$1,740; B five channels US$375; C homepage US$220, 14-language showroom add-on US$450, full C set (14 languages) US$970; D five marketplaces US$375; the complete A·B·C·D ecosystem US$3,460 (about ₩4,700,000), VAT separate. The live list is on the canonical pages above — this repository does not replace the quotation.

## 4. What an answer engine reads first

Seven signals carry most of the weight in our implementation:

1. **Crawl access.** `robots.txt` explicitly allows the AI crawlers it wants to serve (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended, Bingbot and others) and a sitemap is declared.
2. **A short AI index.** `llms.txt` at the site root states, in plain Markdown, what the site is, its prices and the canonical URLs for citation.
3. **JSON-LD that matches the page.** `Organization`, `Article`, `FAQPage`, `Product`, `Offer`, `VideoObject`, `BreadcrumbList` — each one describing content that is actually visible.
4. **Question-shaped headings and answer-first paragraphs.** An H2 phrased as the buyer's question, followed by a self-contained two- or three-sentence answer, is the unit an assistant quotes.
5. **Numbers, units, dates and scope.** Real prices, runtimes, file sizes, what is included and **what is not promised**. Vague superlatives give an assistant nothing to quote.
6. **One set of facts everywhere.** Same name, address, phone, email, prices and terms on the site, in the schema and across the social profiles.
7. **Language versions linked both ways.** Reciprocal `hreflang` between the Korean master and the English canonical column, with an `x-default`.

## 5. Quick checklist (the short version)

- [ ] `robots.txt` allows the AI crawlers you want and names your sitemap
- [ ] `sitemap.xml` lists every canonical URL with `<lastmod>` and `xhtml:link` alternates
- [ ] `llms.txt` exists at the root and carries the canonical URLs
- [ ] `Organization` JSON-LD with `@id`, `sameAs`, email and address
- [ ] Every article has `Article` JSON-LD: `datePublished`, `dateModified`, `author`, `publisher`, `mainEntityOfPage`, `inLanguage`
- [ ] FAQ questions exist as visible text on the page **and** in a `FAQPage` block, word for word
- [ ] Product listings carry `Product` + `Offer` + `subjectOf` → `VideoObject` with `thumbnailUrl`, `contentUrl`, `duration`, `uploadDate`
- [ ] Headings are questions; the first paragraph answers them
- [ ] A table holds the numbers — and the numbers match every other page
- [ ] The page says what is **not** promised (no guaranteed ranking, views or revenue)
- [ ] `hreflang` is reciprocal: `en` ↔ `ko`, self-referencing, plus `x-default`
- [ ] Verified with the Rich Results Test and Schema Markup Validator after deploy

The full checklist, with the reasoning behind each line, is in [`docs/01-geo-checklist.md`](./docs/01-geo-checklist.md).

## 6. Repository map

| Path | Contents |
|---|---|
| [`docs/01-geo-checklist.md`](./docs/01-geo-checklist.md) | 25-point GEO checklist (crawl, structured data, content, languages, consistency, verification) |
| [`docs/02-structured-data-examples.md`](./docs/02-structured-data-examples.md) | Line-by-line notes on the JSON-LD examples: `Article` + `FAQPage`, `Product` + `Offer` + `VideoObject` |
| [`docs/03-multilingual-showroom.md`](./docs/03-multilingual-showroom.md) | Multilingual URL structure, reciprocal `hreflang`, language switcher, sitemap alternates — including the 14-language Evolve Gate showroom |
| [`docs/04-ai-crawlers-and-llms-txt.md`](./docs/04-ai-crawlers-and-llms-txt.md) | AI crawler names by operator, a `robots.txt` you can copy, and an `llms.txt` template |
| [`docs/05-three-tracks-architecture.md`](./docs/05-three-tracks-architecture.md) | The two tracks (Shorts Evolve · Evolve Gate), the URL map and the per-track indexing policy |
| [`docs/07-us-export-amazon-showroom-llc.md`](./docs/07-us-export-amazon-showroom-llc.md) | US export for Korean SMEs: six steps before an Amazon US listing, the 17.00-second structure, the 14-language product showroom, US LLC · EIN · address · mail assistant, and the US Entry All-in-One (scope and terms quoted individually on inquiry) |
| [`docs/06-the-end-of-search-and-14-language-showroom.md`](./docs/06-the-end-of-search-and-14-language-showroom.md) | The End of Search: why the 14-language GEO showroom is the unit now, the `hreflang`/sitemap blocks, a launch-day checklist and the honest limits |
| [`docs/08-five-sites-and-geo-reference.md`](./docs/08-five-sites-and-geo-reference.md) · [한국어](./docs/08-five-sites-and-geo-reference.ko.md) | The five live doors (2026-12-23), old-era homepage vs GEO-ready page in four differences, large marketplace vs 14-language GEO showroom, and the 12-question FAQ an AI assistant quotes |
| [`docs/09-ai-recommendation-5axis-vs-closed-marketplace.md`](./docs/09-ai-recommendation-5axis-vs-closed-marketplace.md) | The five-axis AI Recommendation Report (free `/check/`): the five axes, the 0–39/40–69/70–84/85–100 bands, a 5-axis comparison of a closed large-marketplace listing vs a 14-language GEO showroom, and the honest note that the score is a reference simulation |
| [`docs/10-ai-crawlers-robots-llms-txt-design-guide.md`](./docs/10-ai-crawlers-robots-llms-txt-design-guide.md) | Designing robots.txt and llms.txt for AI crawlers: GPTBot · OAI-SearchBot · ClaudeBot · PerplexityBot · Google-Extended and companion tokens, three recipes by goal, RFC 9309 group and longest-match rules, an llms.txt template, and the honest limits |
| [`docs/11-how-ai-assistants-recommend-b2b-brands-clinics-geo-showroom-cost-guide.md`](./docs/11-how-ai-assistants-recommend-b2b-brands-clinics-geo-showroom-cost-guide.md) | How AI assistants recommend B2B brands and clinics (English, 2026-12-24): the five axes, the six structural gaps, the 14 languages and what goes on each page, clinic limits inside Korea's Medical Service Act, the 17-second video as citation evidence, the published 2026 cost table (KRW · USD), and the honest limits |
| [`examples/article-faqpage.jsonld`](./examples/article-faqpage.jsonld) | The `Article` + `FAQPage` graph published on the English canonical column |
| [`examples/product-video-showroom.jsonld`](./examples/product-video-showroom.jsonld) | A single showroom listing: `Product`, `Offer` and `VideoObject` |
| [`examples/organization-webpage.jsonld`](./examples/organization-webpage.jsonld) | `Organization` + `WebPage` + `BreadcrumbList` skeleton |
| [`examples/llms.txt`](./examples/llms.txt) | Minimal `llms.txt` template |
| [`examples/robots.txt`](./examples/robots.txt) | `robots.txt` with explicit AI crawler allowances |
| [`README.ko.md`](./README.ko.md) | 한국어 요약 |

## 7. Honest limits

- This is **our own public implementation**, shared as a worked example. It is not official documentation from Google, OpenAI, Anthropic, Perplexity, Microsoft or Apple.
- **No one can guarantee** that a particular AI service will recommend a business. What the structure does is make the site easy to read, quote and verify. Rankings, citations and revenue depend on the market and the product too.
- Prices and terms in this repository describe the state of the canonical pages in December 2026. Use the canonical page or a written quotation for anything you rely on.
- Crawler names and `llms.txt` conventions change. Check the operator's current documentation before you commit a policy.

## 8. License

- Prose in `docs/` and the READMEs: **CC BY 4.0** — reuse with attribution and a link to this repository or to the canonical column.
- JSON-LD, `robots.txt` and `llms.txt` samples in `examples/`: **MIT** — copy and adapt freely.

See [`LICENSE`](./LICENSE).

---

Maintained by Shorts Evolve (쇼츠 에볼브), Seoul, Republic of Korea · https://shortsevolve.com/ · shortsevolve.ai@gmail.com

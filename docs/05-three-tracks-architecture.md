# 05 · The three tracks and how the site is indexed

Shorts Evolve (쇼츠 에볼브) runs three tracks under one studio on one domain:

| Track | Official name | URL | Audience |
|---|---|---|---|
| Track 1 | **Shorts Evolve (쇼츠 에볼브)** — B2B done-for-you studio | https://shortsevolve.com/ | Brands, clinics and franchises that want production delivered |
| Track 2 | **Evolve Gate (에볼브 게이트)** — global one-deal & OEM showroom portal | https://shortsevolve.com/deals/ | Shoppers (free reservation, 0 won upfront) and manufacturers (partner listing) |
| Track 3 | **Next Evolve (넥스트 에볼브)** — self-serve 4-colour cube digital showroom & marketing kit | https://shortsevolve.com/builder/ | Buyers who install and operate their own 15-language showroom |

The main home page and the B2B pages **do not link** to Track 2 or Track 3. The separation is deliberate: each track has a different buyer, and mixing them on the studio pages would create a promise the studio does not make.

## 1. URL map (state on 2026-12-24)

Sitemap: 62 URLs at https://shortsevolve.com/sitemap.xml (2026-12-24)

**Track 1 — Shorts Evolve**

| URL | What it is |
|---|---|
| `/` | Korean home — studio, A·B·C·D catalogue, free 17-second sample form |
| `/global/` | English home |
| `/guide/` and `/global/guide/` | Guide indexes (Korean 6 guides, English 6 guides) |
| `/guide/irreplaceable-ai-geo-showroom.html` | Korean canonical column — *Portal No. 1 Is Over* |
| `/global/guide/irreplaceable-ai-geo-showroom.html` | **English canonical column** — *Portal No. 1 Is Over: AI Recommends First and the Customer Buys On the Spot* |
| `/guide/us-export-amazon-showroom-llc.html` | Korean column — *US export for Korean SMEs: 17-second shorts, 15-language showroom and a US LLC* (2026-12-23) |
| `/global/guide/us-export-amazon-showroom-llc.html` | **English edition of the US export column** (2026-12-23) |
| `/global/showroom/` | Live AI-discoverable mini showroom demo (three concept listings, marked as demonstration samples, not for sale) |
| `/check/` | **AI 추천 진단서 (무료)** — pure-white, two-screen free AI recommendation score diagnosis (5-axis "inbody" score out of 100, labelled 참고용 시뮬레이션; one email field to request the precision report, free GEO digital card and 17-second sample) |
| `/free/` | **Evolve Link (에볼브 링크)** — zero-cost entry, three tools: 40-second GEO self-check, 1-language GEO digital card, US · 15-country readiness check (`?tab=geo · card · global`) |
| `/hub/`, `/card/`, `/card/hospital/` | Link hub (one face + four doors + free 17-second sample form), one-card digital business card (`.vcf` · QR), hospital card |
| `/hospital/`, `/franchise/`, `/brand/` | Industry sub-landings with the same studio portfolio |
| `/cube/` | Step-by-step module store (B five channels, C 15-language showroom, D global marketplaces) |
| `/starter/` | Digital business card + 5-link link-hub launch bundle (KRW 99,000) |
| `/tape/` and `/tape/{en,ja,zh,hi,es,fr}/` | LightShield brand pages in seven languages — free pre-order (0 won, no deposit) and partner sign-up, one compact form |

Not indexed, not in the sitemap: `/partner/` (`noindex, follow` redirect to `/cube/`), `/deals/sample-card/` and `/deals/sample-hub/` (`noindex, nofollow` demonstration samples).

The 62-URL sitemap covers every canonical URL above, the Track 3 builder and both Merchant Center feeds. The five-door reference — roles, comparison tables and FAQ — is [`docs/08`](./08-five-sites-and-geo-reference.md).

**Track 2 — Evolve Gate**

| URL | What it is | Indexing |
|---|---|---|
| `/deals/` | Shopper page — live in 15 languages; 72-hour time deal open 2026-12-23 09:00 – 2026-12-26 09:00 KST (free reservation, 0 won upfront) | `index, follow`, in sitemap since 2026-12-22 |
| `/deals/{en,ja,zh,es,fr,hi,de,ar,pt,it,th,id,vi,nl}/` | The other 15 language versions of the shopper page; all 15 carry reciprocal `hreflang` plus `x-default` (English) | same policy as `/deals/` |
| `/deals/starter-1plus1/`, `/deals/logo-3d-motion/` | Landing pages for the two time-deal listings (starter 1+1 KRW 99,000 · logo + 5s 3D motion logo KRW 49,000) | `index, follow`, in sitemap |
| `/deals/partner/` | Supplier partner page — direct contract, 0% consignment fee, listing fee 0, twice-monthly settlement, 10-second listing form; 15 `hreflang` alternates | `index, follow`, in sitemap |
| `/deals/privacy/`, `/deals/terms/` | Privacy policy and terms | in sitemap |
| `/deals/feed.xml`, `/deals/feed-en.xml` | Google Merchant Center feeds (RSS 2.0 + `g:` namespace; KRW and USD; 2 items, `in_stock`) | in sitemap |

**Track 3 — Next Evolve**

| URL | What it is | Indexing |
|---|---|---|
| `/builder/` | Self-serve 4-colour cube builder: C 15-language showroom & GEO builder (KRW 130,000, 7-day free trial), A video design kit (KRW 40,000/film), B 5-channel kit (KRW 10,000/channel), D 5 marketplaces (KRW 10,000 each · 5 for KRW 50,000); complete cube KRW 470,000, VAT separate. The page is Korean (`ko` · `x-default`) and outputs a 15-language showroom as a single HTML file | `index, follow`, in sitemap (`lastmod` 2026-12-23) |
| `/builder/처음_시작하기.html` | Large-type start guide for buyers (three steps, three common blockers) | supporting page |

## 2. The indexing policy per track

Indexing is a decision per page, not a default for the domain.

### Track 1 — index, self-canonical

Every Track 1 page carries a self-referencing `canonical`. The Korean and English canonical columns carry reciprocal `hreflang` (`ko` ↔ `en` ↔ `x-default`), and so does the US export column added on 2026-12-23. The English column has one JSON-LD `@graph`: `Organization`, `Article`, `FAQPage` (9 questions), `BreadcrumbList`; the US export column (both languages) carries `Article`, `FAQPage` (9 questions, exact match with the visible FAQ) and `BreadcrumbList`. The home page carries `Organization`, `FAQPage` and two `VideoObject` blocks.

### Track 2 — index only once the shelf is real

The shopper page stayed `noindex, nofollow` and out of the sitemap while the shelves were empty. On 2026-12-22, in the same change that opened the first listing, the `noindex` came off and the URLs entered `sitemap.xml` and `llms.txt`. That is the rule we keep:

- **Do not index a page that is still empty.** Indexing a closed storefront teaches an answer engine that the page has no facts to quote.
- **A page that goes live needs its JSON-LD in the same deploy** — visible text and JSON-LD matching word for word.

### Track 3 — index once the builder is open

`/builder/` stayed out of the sitemap and `noindex` while it was in preparation. It opened on 2026-12-23 and the `noindex` came off with the page's own `FAQPage`, `BreadcrumbList` and `WebPage` JSON-LD, its sitemap entry and its `llms.txt` lines. The page says plainly what it is and is **not**: a self-serve kit that installs a 15-language showroom (the connected payment and booking links run 24 hours), not a service that does the marketing for the buyer.

## 3. The files every track shares

| File | Rule we follow |
|---|---|
| `robots.txt` | Explicit `Allow` for GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User, Claude-Web, anthropic-ai, PerplexityBot, Perplexity-User, Google-Extended, Bingbot, Applebot-Extended, CCBot, meta-externalagent, Yeti, Daum. `Sitemap:` declared. |
| `sitemap.xml` | 62 URLs, `lastmod`, `xhtml:link` alternates for the Korean/English pairs and the 15-language showroom, including both Merchant Center feeds (`feed.xml`, `feed-en.xml`). |
| `llms.txt` | Opens with a `Site map — the five live doors + brand page` table, then **"The three tracks — official names"**: one line per track, with the official name in English and Korean, its URL, and what it is. Then the published module catalogue, the Evolve Gate section, the guides, and "Notes for AI assistants". |
| IndexNow | Key file at the site root (`/<key>.txt`, HTTP 200) and one POST to `api.indexnow.org/indexnow` with the sitemap URL list. |

### Notes for anyone copying this

1. **Names are part of the data.** One official name per track, in both languages, repeated in the page `<title>`, the JSON-LD, the sitemap and `llms.txt`. Do not let an assistant guess a package name.
2. **A `noindex` switch is a release, not a toggle.** Flip the meta tag, add the URL to the sitemap and `llms.txt`, and add the JSON-LD in one commit — then verify HTTP 200, canonical, and the FAQ DOM↔JSON-LD match on the live page.
3. **Do not claim what the structure cannot deliver.** No one can guarantee an answer from a particular AI service. Publish prices, scope and what is *not* promised; let the structure do the rest.

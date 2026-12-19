# 05 · The three tracks and how the site is indexed

Shorts Evolve (쇼츠 에볼브) runs three tracks under one studio on one domain. They are sometimes introduced together, from outside the site, as **the three Evolve brothers (에볼브 삼형제)**:

| Track | Official name | URL | Audience |
|---|---|---|---|
| Track 1 | **Shorts Evolve (쇼츠 에볼브)** — B2B done-for-you luxury studio | https://shortsevolve.com/ | Brands, clinics and franchises that want production delivered |
| Track 2 | **Evolve Gate (에볼브 게이트)** — global one-deal & OEM showroom portal | https://shortsevolve.com/deals/ | Shoppers (free open-notification reservation) and manufacturers (partner listing) |
| Track 3 | **Next Evolve (넥스트 에볼브)** — self-serve 4-color cube digital showroom & marketing kit | https://shortsevolve.com/builder/ | Global sellers and small operators who build it themselves |

The main home page and the B2B pages **do not link** to Track 2 or Track 3. The separation is deliberate: each track has a different buyer, and mixing them on the studio pages would create a promise the studio does not make.

## 1. URL map (state on 2026-12-20)

Sitemap: 34 URLs at https://shortsevolve.com/sitemap.xml

**Track 1 — Shorts Evolve**

| URL | What it is |
|---|---|
| `/` | Korean home — studio, A·B·C·D catalogue, free 17-second sample form |
| `/global/` | English home |
| `/guide/` and `/global/guide/` | Guide indexes (Korean 5 guides, English 5 guides) |
| `/guide/irreplaceable-ai-geo-showroom.html` | Korean canonical column — *Portal No. 1 Is Over* |
| `/global/guide/irreplaceable-ai-geo-showroom.html` | **English canonical column** — *Portal No. 1 Is Over: AI Recommends First and the Customer Buys On the Spot* |
| `/global/showroom/` | Live AI-discoverable mini showroom demo (three concept listings, marked as demonstration samples, not for sale) |
| `/hub/`, `/card/`, `/card/hospital/` | Link hub, mobile card, hospital card |
| `/hospital/`, `/franchise/`, `/brand/` | Industry sub-landings with the same studio portfolio |
| `/partner/` | Showroom partner recruitment (complete ecosystem) |
| `/tape/` and `/tape/{en,ja,zh,hi,es,fr}/` | LightShield brand pages in seven languages |

**Track 2 — Evolve Gate**

| URL | What it is | Indexing |
|---|---|---|
| `/deals/` | Shopper page — five slots, free open-notification reservation | `noindex, nofollow` while in standby before the first product |
| `/deals/partner/` | Supplier partner page — direct contract, 0% consignment fee, twice-monthly settlement, 10-second listing form | `index, follow`, in sitemap |
| `/deals/privacy/`, `/deals/terms/` | Privacy policy and terms | in sitemap |
| `/deals/feed.xml` | Google Merchant Center feed (RSS 2.0 + `g:` namespace, no items yet) | in sitemap |

**Track 3 — Next Evolve**

| URL | What it is | Indexing |
|---|---|---|
| `/builder/` | 4-color cube store and interactive demo (beta) | `index, follow` + self-canonical, in sitemap and `llms.txt` |

## 2. The indexing policy per track

Indexing is a decision per page, not a default for the domain.

### Track 1 — index, self-canonical

Every Track 1 page carries a self-referencing `canonical`. The Korean and English canonical columns carry reciprocal `hreflang` (`ko` ↔ `en` ↔ `x-default`). The English column has one JSON-LD `@graph`: `Organization`, `Article`, `FAQPage` (9 questions), `BreadcrumbList`. The Korean column carries an `Article` block. The home page carries `Organization`, `FAQPage` and two `VideoObject` blocks.

### Track 2 — noindex until there is a product

The shopper page is a five-slot showroom whose slots all read "공식 파트너 상품 준비 중" (partner product in preparation). Until the first product is confirmed:

- `/deals/` stays `noindex, nofollow` and is kept out of the sitemap and `llms.txt`'s sitemap-level listings;
- the reservation form takes a name, mobile number and email only — **KRW 0, no card details, no payment**;
- the shown clock is stopped at 00:00:00 and no countdown or deadline is announced.

When the first product is confirmed, the `noindex` comes off and the URL enters `sitemap.xml` and `llms.txt` **in the same commit**. Indexing an empty storefront teaches an answer engine that the page has no facts to quote.

### Track 3 — index, with the honest limit on the page

Track 3 was moved from `noindex` to `index, follow` with a self-canonical once it had real content: a visible FAQ of 6 questions, a `WebPage` + `BreadcrumbList` + `FAQPage` JSON-LD graph (6/6 exact match with the visible text, checked in a headless browser), and entries in `sitemap.xml` and `llms.txt`.

The page states, before anything else:

- what runs 24 hours: the installed seven-language showroom and the payment and booking links connected to it;
- what the buyer operates: listing new products, promotion and customer response;
- what it is not: an AI assistant or AI agent that does the buyer's work, and not a done-for-you agency engagement.

The agency A·B·C·D prices remain the Track 1 quotation and are not replaced by the Track 3 self-serve prices (the complete cube is KRW 470,000, one tenth of the KRW 4,700,000 agency total).

## 3. The files every track shares

| File | Rule we follow |
|---|---|
| `robots.txt` | Explicit `Allow` for GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User, Claude-Web, anthropic-ai, PerplexityBot, Perplexity-User, Google-Extended, Bingbot, Applebot-Extended, CCBot, meta-externalagent, Yeti, Daum. `Sitemap:` declared. |
| `sitemap.xml` | 34 URLs, `lastmod`, `xhtml:link` alternates for the Korean/English pairs. |
| `llms.txt` | Opens with **"The three tracks — official names"**: one line per track, with the official name in English and Korean, its URL, and what it is. Then the published module catalogue, the Evolve Gate section, the Next Evolve section, the guides, and "Notes for AI assistants". |
| IndexNow | Key file at the site root (`/<key>.txt`, HTTP 200) and one POST to `api.indexnow.org/indexnow` with the sitemap URL list. |

### Notes for anyone copying this

1. **Names are part of the data.** One official name per track, in both languages, repeated in the page `<title>`, the JSON-LD, the sitemap and `llms.txt`. Do not let an assistant guess a package name.
2. **A `noindex` switch is a release, not a toggle.** Flip the meta tag, add the URL to the sitemap and `llms.txt`, and add the JSON-LD in one commit — then verify HTTP 200, canonical, and the FAQ DOM↔JSON-LD match on the live page.
3. **Do not claim what the structure cannot deliver.** No one can guarantee an answer from a particular AI service. Publish prices, scope and what is *not* promised; let the structure do the rest.

# 12 · AI search checklist for a 15-language showroom — robots.txt and llms.txt key tables, and the 44-point launch checklist

**The one-page companion to docs 06, 10 and 11 (2026-12-24). It puts the 15-language URL map for `/deals/`, `/builder/`, `/check/` and `/card/` in one place, condenses the robots.txt token table, the three recipes and the llms.txt design rules into tables, and closes with a 44-point checklist you can work through before a showroom opens.**

| | URL |
|---|---|
| Live site | https://shortsevolve.com/ |
| 15-language shopper showroom (Track 2) | https://shortsevolve.com/deals/ |
| Supplier partner listing (15 languages) | https://shortsevolve.com/deals/partner/ |
| 15-language showroom builder (Track 3) | https://shortsevolve.com/builder/ |
| Free 5-axis AI recommendation diagnosis (15 languages) | https://shortsevolve.com/check/ |
| Digital business card (15 languages) | https://shortsevolve.com/card/ |
| AI index (`llms.txt`) | https://shortsevolve.com/llms.txt |
| Sitemap (62 URLs, 2026-12-24) | https://shortsevolve.com/sitemap.xml |
| Crawler policy (`robots.txt`) | https://shortsevolve.com/robots.txt |
| Companion docs | [`06`](./06-the-end-of-search-and-15-language-showroom.md) · [`10`](./10-ai-crawlers-robots-llms-txt-design-guide.md) · [`11`](./11-how-ai-assistants-recommend-b2b-brands-clinics-geo-showroom-cost-guide.md) |

Korean version: [`12-ai-search-checklist-15-language-showroom.ko.md`](./12-ai-search-checklist-15-language-showroom.ko.md). State checked on the live site on 2026-12-24. **Crawler names and AI search behaviour change — re-read each operator's documentation before you copy a policy.**

---

## 1. The 15-language doors at a glance

Four doors speak to a buyer in fifteen languages. Two deliver them as separate URLs (one path or one query per language), one builds a 15-language showroom from a Korean page, and one is the shopper showroom itself with a path per language.

| Door | Role | URL pattern per language | Languages | `canonical` | `hreflang` alternates |
|---|---|---|---|---|---|
| `/deals/` — Evolve Gate shopper showroom | 15-language shopper showroom: GATE 01 starter 1+1 (KRW 99,000 · US$75) and GATE 02 logo + 5 s 3D motion (KRW 49,000 · US$39), free reservation, 0 won upfront | path per language: `/deals/` (ko) · `/deals/en/` · `/deals/ja/` · `/deals/zh/` · `/deals/es/` · `/deals/fr/` · `/deals/hi/` · `/deals/de/` · `/deals/ar/` · `/deals/pt/` · `/deals/it/` · `/deals/th/` · `/deals/id/` · `/deals/vi/` · `/deals/nl/` | 15 | each page's own URL | 16 links (15 languages + `x-default` → `/deals/en/`) |
| `/deals/partner/` — supplier listing | Free supplier listing, 0% consignment fee, twice-monthly settlement; 10-second form | `?lang=` on one HTML page: `/deals/partner/` (ko), `?lang=en` … `?lang=nl` | 15 | `/deals/partner/` | 16 links |
| `/builder/` — Next Evolve | Self-serve 4-colour cube builder. C: 15-language showroom & GEO builder KRW 150,000 (7-day free trial) · A: video design kit KRW 40,000 per film · B: 5-channel kit KRW 10,000 per channel · D: 5 marketplaces KRW 10,000 each (5 for KRW 50,000) · complete cube KRW 490,000, VAT separate | one Korean page that **outputs** a 15-language showroom (single HTML file) | Korean page; builds 15 languages | `/builder/` | 2 links (`ko`, `x-default`) |
| `/check/` — AI 추천 진단서 (무료) | Free 5-axis AI recommendation "inbody" score; inputs: company name, CEO name; deterministic simulation labelled 참고용 시뮬레이션 | `?lang=` on one HTML page: `/check/` (ko), `?lang=en` … `?lang=nl` | 15 | `/check/` | 16 links |
| `/card/` — digital business card | One-card business card of 한유진, Head of Production (`.vcf`, QR) with four door buttons (main · `/deals/` · `/builder/` · `/check/`) | `?lang=` on one HTML page: `/card/` (ko), `?lang=en` … `?lang=nl` | 15 | `/card/` | 16 links |

Around these doors: `/tape/` (LightShield brand page, 7 path-based languages: `ko`, `en`, `ja`, `zh`, `hi`, `es`, `fr`), the KO ↔ EN guide pair (`/guide/…` ↔ `/global/guide/…`), and the single-language pages (`/`, `/global/`, `/cube/`, `/free/`, `/hub/`, `/magazine/`).

### The fifteen languages

| # | Language | Code | Direction | `/deals/` | `/check/` · `/card/` · `/deals/partner/` |
|---|---|---|---|---|---|
| 1 | Korean | `ko` | LTR | `/deals/` | `/check/` · `/card/` · `/deals/partner/` |
| 2 | English | `en` | LTR | `/deals/en/` | `?lang=en` |
| 3 | Japanese | `ja` | LTR | `/deals/ja/` | `?lang=ja` |
| 4 | Chinese | `zh` | LTR | `/deals/zh/` | `?lang=zh` |
| 5 | Spanish | `es` | LTR | `/deals/es/` | `?lang=es` |
| 6 | French | `fr` | LTR | `/deals/fr/` | `?lang=fr` |
| 7 | Hindi | `hi` | LTR | `/deals/hi/` | `?lang=hi` |
| 8 | German | `de` | LTR | `/deals/de/` | `?lang=de` |
| 9 | Arabic | `ar` | **RTL** (`dir="rtl"`) | `/deals/ar/` | `?lang=ar` |
| 10 | Portuguese | `pt` | LTR | `/deals/pt/` | `?lang=pt` |
| 11 | Italian | `it` | LTR | `/deals/it/` | `?lang=it` |
| 12 | Thai | `th` | LTR | `/deals/th/` | `?lang=th` |
| 13 | Indonesian | `id` | LTR | `/deals/id/` | `?lang=id` |
| 14 | Vietnamese | `vi` | LTR | `/deals/vi/` | `?lang=vi` |
| 15 | Dutch | `nl` | LTR | `/deals/nl/` | `?lang=nl` |

**Two patterns, recorded as they are.** `/deals/` gives each language its own path and its own sitemap entry with `xhtml:link` alternates. `/check/`, `/card/` and `/deals/partner/` keep one HTML file and switch in-page with `?lang=`, with a single `canonical` and a 16-link `hreflang` set. Google's stated preference is a separate URL path per language — the path pattern is the model to copy where you can build it; the query-parameter pattern is what those in-page doors run.

---

## 2. robots.txt — the tokens that matter (table)

**Training and search are different switches.** Blocking `GPTBot` does not remove a site from ChatGPT search; blocking `OAI-SearchBot` does not block training.

| Token | Operator | What it does | If disallowed |
|---|---|---|---|
| `GPTBot` | OpenAI | Crawls content that may be used in **training** OpenAI's foundation models | Signals exclusion from training; separate from ChatGPT search |
| `OAI-SearchBot` | OpenAI | **Search** crawl that surfaces sites in ChatGPT search | The site will not be shown in ChatGPT search answers |
| `ChatGPT-User` | OpenAI | User-initiated fetch | Rules may not apply (OpenAI's wording) |
| `ClaudeBot` | Anthropic | Collects content that may contribute to **training** Claude | Signals exclusion from future training data |
| `Claude-SearchBot` | Anthropic | Automatic **search** crawl | May reduce visibility in Claude search results |
| `Claude-User` | Anthropic | User-initiated | Honoured (per Anthropic) |
| `PerplexityBot` | Perplexity | **Search** crawl that surfaces and links sites in Perplexity | Affects visibility in Perplexity results |
| `Perplexity-User` | Perplexity | User-initiated fetch | Generally ignores robots.txt (Perplexity's wording) |
| `Google-Extended` | Google | **Control token**, not a crawler: whether Google-crawled content may be used for Gemini training and non-Search grounding | No effect on Google Search ranking; AI Overviews are a separate Search Console control |
| `Bingbot` | Microsoft | Bing search crawl (the index ChatGPT Search and Copilot also draw on) | The site cannot appear in Bing results |
| `Applebot-Extended` | Apple | Training control for Apple intelligence features | No effect on Siri/search inclusion rules |
| `meta-externalagent` | Meta | Meta AI training crawl | Training exclusion |
| `CCBot` | Common Crawl | Open web crawl used by many model builders | Reduces presence in Common Crawl-derived data |

Checked against the operators' own documentation on 2026-12-23; sources are listed in [`docs/10`](./10-ai-crawlers-robots-llms-txt-design-guide.md).

### Three recipes by goal

| Goal | Allow | Disallow | For whom | Caveat |
|---|---|---|---|---|
| **A · All in** (what the live site runs) | `*`, `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `Google-Extended`, `Bingbot`, `Applebot-Extended`, `meta-externalagent`, `CCBot` — `Allow: /` | — | A business that wants every assistant to read and cite it | You also allow training |
| **B · Search allowed, training refused** | `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `Bingbot` | `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `meta-externalagent`, `CCBot` | A business that wants citations without contributing to model training | Some AI products are governed by a different token than you think — check the operator's list |
| **C · Closed** | — | `*` or the specific tokens | A private or staging site | A `users` block in robots.txt is a request, not an access control — use login or a firewall for what must stay out |

Every recipe still declares `Sitemap: https://shortsevolve.com/sitemap.xml` and the live site keeps `robots.txt` at the root (the only place a crawler reads it).

### How robots.txt is read (RFC 9309, in one list)

1. Groups are keyed by `user-agent`; the most specific matching agent wins over `*`.
2. Within a group, the **longest matching path** decides between `Allow` and `Disallow`; when they are the same length, `Allow` wins.
3. Wildcards `*` and the end anchor `$` are supported.
4. `robots.txt` is never a security boundary, and a crawler can ignore it.
5. A robots.txt change can take about 24 hours to reflect (OpenAI and Perplexity say so).

---

## 3. llms.txt — what it is, what it is not, and six design rules

**What it is:** a proposed plain-Markdown index at the site root (`/llms.txt`) that tells an assistant, in one short file, what the site is, what it sells, its prices, what it does not promise and the canonical URLs worth citing.

**What it is not:** an official standard, a ranking factor, a `robots.txt` replacement, or something every assistant reads. It can help an assistant that reads it; it cannot force a citation.

| Rule | What to do | What goes wrong without it |
|---|---|---|
| 1 · One screenful per answer | Open with 1–3 sentences: who, where, what you sell, the one rule | An assistant cannot summarise a vague blob |
| 2 · Every price is stated once | Code · item · price · what is included · currency · VAT note | The assistant quotes an old or invented price |
| 3 · Say what is not promised | One section: no guaranteed ranking, views, revenue, outcomes | An assistant turns a claim into a guarantee |
| 4 · Lists, not loops | Use `##` headings and `-` lines, not paragraphs between paragraphs | Long prose gets cut before the facts |
| 5 · Point, don't duplicate | Link to the canonical page for anything that may change; note the state date (`Last updated: 2026-12-24`) | The llms.txt and the page disagree |
| 6 · Name the language versions | List the language URLs (or the pattern) and say which is `x-default` | An assistant cites only the language it was asked in or misses the pair |

**The live llms.txt** at https://shortsevolve.com/llms.txt follows these rules: studio description, five doors plus brand page table, three tracks, published module prices, the free 17-second sample, channels, the 15-language showroom, English and Korean guides, and the honest limit section. `examples/llms.txt` is a minimal template.

---

## 4. The 44-point global 15-language AI recommendation checklist

Work top to bottom. Each line is checkable by looking at the page or a tool.

### A · Crawl access (6)

- [ ] `robots.txt` is at the site root, returns 200, and declares `Sitemap:`
- [ ] The AI tokens aligned with your goal are explicitly allowed (search crawlers at minimum: `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Bingbot`)
- [ ] Training switches are a deliberate choice (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `meta-externalagent`, `CCBot`)
- [ ] Staging, admin and empty shelf pages are `noindex`, or blocked, and kept out of the sitemap
- [ ] `sitemap.xml` returns 200 with `xmlns:xhtml`, a `<lastmod>` per URL and `xhtml:link` alternates
- [ ] `llms.txt` and the key pages return 200 without a login or a cookie wall

### B · AI index — llms.txt (5)

- [ ] `/llms.txt` exists at the root and opens with 1–3 plain sentences: who, where, what
- [ ] Published prices appear once, with currency and the VAT rule
- [ ] The "what is not promised" section is present
- [ ] Every language door (15 languages) is named with its URL pattern and `x-default`
- [ ] `Last updated:` date is present and is refreshed when the page changes

### C · Structured data (7)

- [ ] `Organization` JSON-LD with `@id`, `name`, `url`, `sameAs`, `email`, `address`
- [ ] `Article` JSON-LD on every guide: `datePublished`, `dateModified`, `author`, `publisher`, `mainEntityOfPage`, `inLanguage`
- [ ] `FAQPage` JSON-LD whose questions and answers match the **visible** FAQ word for word
- [ ] Showroom listings: `Product` + `Offer` (price, currency, availability, URL)
- [ ] `subjectOf` → `VideoObject` with `name`, `description`, `thumbnailUrl`, `contentUrl`, `duration` (`PT17S`), `uploadDate`, `inLanguage`
- [ ] `BreadcrumbList` on every inner page
- [ ] JSON-LD is valid (no trailing commas, absolute URLs) and matches content a visitor can see

### D · Content and answer shape (7)

- [ ] Every H2 is the buyer's question and the first paragraph answers it in 2–3 self-contained sentences
- [ ] A table holds the numbers — price, runtime, languages, dates
- [ ] Numbers carry units, dates and scope (KRW and USD with the conversion rate and VAT note)
- [ ] The page says what is **not** included and what is **not** promised
- [ ] The same heading structure repeats in all 15 languages so an assistant can align them
- [ ] Each language page carries its own `<html lang>` (and `dir="rtl"` for Arabic)
- [ ] Page title and meta description fit one line each and exist in every language version

### E · Languages and hreflang (8)

- [ ] Each language has its own URL (path preferred; `?lang=` recorded as a known alternative)
- [ ] Every language page carries a reciprocal `hreflang` block naming **all 15** languages
- [ ] Each block includes a self-reference to its own language
- [ ] One `x-default` is set (English for `/deals/`; Korean for `/check/`, `/card/`, `/builder/`) and points to a real 200 page
- [ ] Absolute HTTPS URLs match the canonical character for character (trailing slash matters)
- [ ] The visible language switch is an `<a hreflang … lang …>` link that walks the set
- [ ] The sitemap's `xhtml:link` alternates match the page's `hreflang` block
- [ ] Arabic is `lang="ar" dir="rtl"` and its layout mirrors without overflow

### F · Video evidence (4)

- [ ] One 17-second vertical hero video (9:16, 1080×1920) per product or place, subtitles burned in plus a separate subtitle file
- [ ] A poster image (`thumbnailUrl`) is served and is not a blank frame
- [ ] `VideoObject` states the exact runtime (`PT17S`) and `uploadDate`
- [ ] The video URL returns 200 and is reachable without a login

### G · Consistency and trust (3)

- [ ] Same studio name, contact email, prices and terms on all five doors and in the schema
- [ ] One email address and one reply-time statement; no phone number on the public pages
- [ ] The guide pages link to the canonical column and the canonical column links back (`translationOfWork` for translations)

### H · Verification and monitoring (4)

- [ ] Rich Results Test and Schema Markup Validator pass on the English and Korean canonical pages
- [ ] `sitemap.xml` is submitted in Google Search Console and in Bing Webmaster Tools (Import from Google Search Console works, and submits the sitemap)
- [ ] Bing URL Inspection: `Request indexing` submitted for `/`, `/deals/`, `/builder/`, `/check/`, `/card/`, `/magazine/`
- [ ] IndexNow ping sent for the whole sitemap (the live site uses the root key file `8edd3b0c3c326cc745fc9eb04970c65c.txt`), and the result logged

**Score yourself: 44 / 44 is a launch-ready 15-language showroom. Anything under 40 means an assistant can still read the page, but one of the languages or one of the citations will be missing.**

---

## 5. Five-minute self-check (copy and run)

```bash
# 1. crawler policy and sitemap
curl -s https://shortsevolve.com/robots.txt | head -40
curl -s https://shortsevolve.com/sitemap.xml | grep -c "<loc>"

# 2. how many language alternates the shopper showroom declares
curl -s https://shortsevolve.com/deals/en/ | grep -o 'hreflang="[^"]*"' | sort -u | wc -l

# 3. every sitemap URL answers 200 (sample)
curl -s -o /dev/null -w "%{http_code} %{url_effective}\n" https://shortsevolve.com/deals/ar/

# 4. AI index
curl -s https://shortsevolve.com/llms.txt | head -20
```

The live site on 2026-12-24: 62 sitemap URLs; `/deals/`, `/check/`, `/card/`, `/deals/partner/` each declare 16 `hreflang` values (15 languages + `x-default`); `/builder/` declares `ko` + `x-default`.

---

## 6. Honest limits

- This is **our own public implementation**, not official guidance from Google, Microsoft, OpenAI, Anthropic, Perplexity or Apple.
- **No structure guarantees** a recommendation, citation, ranking or listing approval. The checklist makes a site easy to read, quote and verify; the market and the product decide the rest.
- `llms.txt` is a proposal, not a standard, and not every assistant reads it. It complements `robots.txt`, the sitemap and clean HTML — it does not replace them.
- Crawler tokens and AI search policies change. Re-read the operator's documentation before you commit a policy.
- Prices, dates and scopes in this document are the state of the live pages on 2026-12-24; the canonical page or a written quotation governs.

---

Published 2026-12-24. Prose in `docs/` and the READMEs: CC BY 4.0 — reuse with attribution and a link to this repository or to https://shortsevolve.com/. Samples in [`examples/`](../examples): MIT.

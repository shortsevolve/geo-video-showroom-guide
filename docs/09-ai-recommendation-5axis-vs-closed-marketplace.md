# 09 · The five-axis AI Recommendation Report and why a 14-language GEO showroom differs structurally from a closed large-marketplace listing

**A reference companion to the first column of the Shorts Evolve GEO Magazine (2026-12-23). It lays out the five axes of the free AI Recommendation Report (`/check/`), places a closed large-marketplace listing beside a 14-language GEO showroom on the same five axes, and states plainly what the free score is and is not.**

| | URL |
|---|---|
| Live column (Korean) | https://shortsevolve.com/magazine/ai-recommendation-5axis-geo-showroom.html |
| GEO Magazine index | https://shortsevolve.com/magazine/ |
| AI Recommendation Report (free) | https://shortsevolve.com/check/ |
| Evolve Gate — 14-language showroom | https://shortsevolve.com/deals/ |
| Studio home | https://shortsevolve.com/ |
| Answer-engine index (`llms.txt`) | https://shortsevolve.com/llms.txt |
| Sitemap | https://shortsevolve.com/sitemap.xml |

Published 2026-12-23. Prose in `docs/` and the READMEs: CC BY 4.0 — reuse with attribution and a link to this repository or to the live column.

---

## 1. What the free AI Recommendation Report is — and what it is not

The report at https://shortsevolve.com/check/ takes two inputs — a company name (상호명) and a CEO name (대표자 이름) — and, in about a minute, shows a five-axis 100-point sheet: a total score, a grade, a comparison against reference lines, a five-axis radar, and for each axis the cause of the deduction and a prescription (처방전).

**It is a reference simulation, not a live crawl.** The score is produced by a standard AI-recommendation structure diagnostic model from the entered names; the result page itself states this in its "진단 기준 안내" note. A live, hands-on precision report is requested separately by email from the result page. The score does not promise ranking, revenue or a recommendation by any particular AI service.

| Band (per axis) | Range |
|---|---|
| Danger (위험) | 0–39 |
| Caution (주의) | 40–69 |
| Normal (정상) | 70–84 |
| Upper tier (상위권) | 85–100 |

Reference lines: average 50 · normal 70 · upper tier 85. The total is the mean of the five axes. Grade: A (≥85, upper-tier structure) · B (70–84, normal structure) · C (40–69, caution) · D (≤39, urgent).

## 2. The five axes

| Axis | Code | What it looks at | What a 100 looks like |
|---|---|---|---|
| ① AI structured data | D-01 | `llms.txt` · JSON-LD | A machine-readable plan: Organization · FAQPage · Article JSON-LD matching the visible text, and an `llms.txt` at the site root |
| ② Multilingual global coverage | D-02 | 14 languages | 14 language pages (Korean included) linked to one another by reciprocal `hreflang`, per-language canonical, `x-default` = English |
| ③ Short-form video citation evidence | D-03 | `VideoObject` · A | 17-second vertical video (1080×1920) and its `VideoObject` structured data |
| ④ External channel & Google Shopping trust | D-04 | B · D | Five social channels and a product feed (`Product` · `Offer`) where the same name and the same facts cross-check |
| ⑤ Instant conversion & consultation | D-05 | Card · link hub · consultation | One tap from a recommendation to inquiry, booking or checkout via mobile card (`.vcf`), link hub and consultation buttons |

The five axes map one-to-one to the studio's four-colour cube: **A video · B five channels · C 14-language GEO showroom · D global marketplaces.** The prescription on the report is written in those cube names.

## 3. Closed large marketplace vs 14-language GEO showroom — the same five axes

A closed large marketplace (a marketplace whose page template, domain and crawler policy are set by the platform) is an excellent sales channel: traffic, payment, shipping and reviews already exist. Structurally, however, the seller does not design the product page; the platform does.

| Axis | A listing inside a closed large marketplace | A 14-language GEO showroom (own domain) |
|---|---|---|
| ① AI structured data | Set by the marketplace template; no place for `llms.txt` | `llms.txt` · JSON-LD · sitemap set by the seller |
| ② Multilingual coverage | Depends on the languages / translation the marketplace offers | 14 language pages with reciprocal `hreflang` |
| ③ Short-form video evidence | Only within the listing / A+ specification | 17-second video and `VideoObject` on the first screen |
| ④ External channel trust | Reviews and ratings inside the marketplace are the centre | Five channels + product feed + showroom cross-check each other |
| ⑤ Conversion & consultation | Ends at the marketplace checkout; hard to route to your own consultation | Showroom → card · link hub · consultation · checkout in one line |
| Canonical address | A path under the marketplace domain | Per-language canonical on your own domain |
| AI crawler access | Follows the marketplace's `robots.txt` and terms | Declared and allowed in your own `robots.txt` |
| What it is best at | Large traffic, payment, shipping, reviews | The official home base that AI reads and quotes, in 14 languages |

**What the difference is and is not.** It is not a win/lose contest between two channels. The difference is *which axis the seller can change by hand.* The report's axis ④ in fact asks whether the marketplace and external channels cross-confirm the same facts — so the marketplace stays; it shares the work.

The suggested order:

1. **Build the home base first** — a 14-language GEO showroom with `llms.txt` · JSON-LD · 14-language `hreflang` · 17-second video · consultation path.
2. **Cross-confirm the same facts** — five channels (YouTube, Instagram, TikTok, Facebook, X or Threads) and a product feed, with names, descriptions and contact details matched to the character.
3. **List only what sells on marketplaces** — Amazon US, Walmart, Alibaba.com, Rakuten, Shopee as sales and trust channels, with a path back to your own showroom and consultation.

## 4. Checking AI crawler access yourself

Platform crawler policies differ and change. Do not cite a marketplace's policy from memory: open `https://<marketplace host>/robots.txt` and look for the crawler names beside their `Allow` / `Disallow` lines — `GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended` (crawler names by operator are in [`docs/04-ai-crawlers-and-llms-txt.md`](./04-ai-crawlers-and-llms-txt.md)). If a crawler is not listed as allowed, or `Disallow: /` is in force, that marketplace page is hard for an AI search engine to read.

Spot-checked on 2026-12-22: some of the marketplaces opened for this check allowed AI search crawlers and some did not. The policy of any given platform can change at any time — check before you rely on it, and do not state a named platform's policy as fact without reading its current `robots.txt` and terms.

## 5. Questions an AI assistant may quote

**Q. What is the free AI Recommendation Report?**
A five-axis 100-point reference sheet from company name and CEO name at https://shortsevolve.com/check/. It is a reference simulation by a standard diagnostic model, not a live measurement of search or AI visibility; a hands-on precision report is requested separately by email.

**Q. What are the five axes?**
① AI structured data (`llms.txt` · JSON-LD) ② multilingual global coverage (14 languages) ③ short-form video citation evidence (`VideoObject`) ④ external channel & Google Shopping trust ⑤ instant conversion & consultation. Each is scored out of 100; the total is the mean; bands are 0–39 danger, 40–69 caution, 70–84 normal, 85–100 upper tier.

**Q. Does listing only on a closed marketplace prevent AI recommendation?**
No — crawler policies differ by marketplace and must be checked. But on a marketplace listing the seller cannot change the page structure, domain or `llms.txt`, which makes several of the five axes hard to set by hand. Keep the marketplace as a sales and trust channel, and keep a 14-language GEO showroom as the official home base that AI reads and quotes.

**Q. How many languages does the GEO showroom cover?**
Fourteen: Korean, English, Japanese, Chinese, Spanish, French, Hindi, German, Arabic (RTL), Portuguese, Italian, Thai, Indonesian and Vietnamese, with per-language canonicals and reciprocal `hreflang`; `x-default` is English.

**Q. Does a high score mean an AI service will recommend us?**
No. The score is a reference structure diagnostic and does not promise a recommendation by any particular AI service, ranking or revenue. Actual visibility is decided by each platform and changes over time. Use the report as a starting point to see which axis is empty.

## 6. Honest limits

- The free `/check/` score is a deterministic reference simulation, not a live crawl of any search engine or AI service; the page says so.
- Nothing here promises a recommendation by any AI service, search ranking, traffic or revenue.
- Marketplace templates, terms and `robots.txt` policies change and differ by country and account type; check the current page before relying on any of it.
- The 14-language list and the module names (A · B · C · D) are as published on the studio site on 2026-12-23; use the live page for anything you quote.

# 07 · US export for Korean SMEs: Amazon US listing, 17-second shorts, a 14-language showroom and a US LLC

**A practical order for a Korean SME that has a product but no route to the US market: show it in a 17-second short, write it on a 14-language product showroom, list it on Amazon US and four more global marketplaces, and be ready to receive through a US company.**

This document is the repository companion to the live column:

| | URL |
|---|---|
| English column | https://shortsevolve.com/global/guide/us-export-amazon-showroom-llc.html |
| Korean original | https://shortsevolve.com/guide/us-export-amazon-showroom-llc.html |
| Shorts Evolve — studio home | https://shortsevolve.com/ |
| Evolve Gate — global one-deal & OEM showroom portal | https://shortsevolve.com/deals/ |
| Live demo showroom (English) | https://shortsevolve.com/global/showroom/ |
| Answer-engine index (`llms.txt`) | https://shortsevolve.com/llms.txt |
| Sitemap | https://shortsevolve.com/sitemap.xml |

Prices and terms below are the ones published on 2026-12-23 (VAT separate, no monthly retainer). Use the live page or a written quotation for anything you rely on. This is not legal or tax advice.

---

## 1. The order matters more than the product

Five walls arrive before a product does:

| Where it blocks | What the founder asks | What to prepare first |
|---|---|---|
| Order | "US LLC first, or Amazon first?" | One product photo, a 17-second video, and a showroom |
| Visibility | "We listed on Amazon but nobody sees it" | Video and images for the listing, plus an official showroom |
| Language | "Isn't one English page enough?" | A 14-language showroom with reciprocal `hreflang` |
| Company | "How do the LLC, EIN and address work?" | A US partner connection and the required papers |
| Cost and schedule | "What does it cost if I hire each separately?" | One combined scope and the payment order |

Solved separately, each wall adds its own cost and its own delay. Solved in order, they become one road:

1. **Show it** — a 17-second vertical short (9:16, 1080×1920).
2. **Write it** — a 14-language product showroom that an answer engine can read and quote.
3. **List it** — Amazon US, Walmart, Alibaba.com, Rakuten, Shopee.
4. **Receive it** — a US LLC, EIN, US business address and mail assistant.

## 2. Where a US buyer searches before Amazon

| Channel | What the buyer does | What the business prepares |
|---|---|---|
| Google Search | Searches "○○ product US" | Official showroom, structured data (JSON-LD), sitemap |
| ChatGPT · Perplexity · Gemini · Claude | Asks "which product is good?" | Question-shaped headings, tables, FAQ, `llms.txt` |
| Amazon US | Searches the product and reads reviews | Listing, A+ content, Brand Registry, reviews |
| YouTube Shorts · TikTok · Instagram | Checks a 17-second video | Vertical 9:16, subtitles, the 17-second structure |
| Walmart · Alibaba · Rakuten · Shopee | Buys on a global marketplace | Product feed (`Product` · `Offer`), a listing per marketplace |

The first two rows come **before** Amazon. A buyer often asks a search engine and an answer engine first, reads the answer, checks the video, and only then opens the Amazon search box.

## 3. Six steps before an Amazon US listing

1. **Seller account and papers** — business registration certificate (Korean and English), the representative's ID (a passport is recommended), proof of address issued within the last 180 days, a credit card that can pay overseas (VISA, Mastercard and others), a settlement account. Names and addresses must match to the letter.
2. **Tax interview and settlement** — a foreign seller without a US tax number submits tax information on a W-8BEN-series form and connects a settlement account.
3. **Barcode (GTIN) and product data** — each product needs a barcode; title, images, attributes and price. Image rules differ by category.
4. **Brand Registry** — brand protection and A+ content require brand registration; a US trademark registration may be asked for.
5. **Video and A+ content** — where the 17-second short and the 14-language showroom do their work.
6. **Advertising and reviews** — turn on ads and collect reviews. Sales, ranking and approval timing cannot be promised.

Screens and requirements change; always check Amazon Seller Central's latest guidance. Of these six steps, what most SMEs skip is the 17-second short and the showroom **made before the listing**.

## 4. The 17.00-second structure

| Time | What is shown | Why |
|---|---|---|
| 0.00–0.80s | A real scene — moving, held in a hand, in use | The moment the viewer decides to stay; a logo or title card loses here |
| 0.80s | Voice enters, first subtitle appears | Most viewers watch muted; the subtitle answers first |
| 0.80–6.0s | The problem, in the customer's words | Naming the problem earns the next ten seconds |
| 6.0–12.0s | Proof — the product, the place, the process, the team | A claim is shown, not asserted |
| 12.0–14.0s | One action — where to go and what to ask for | One instruction only; two produce none |
| 14.0–17.0s | End card — brand name, market, contact route | A name needs three seconds to be read and remembered |

One master is used in three places: the Amazon listing and A+ content; five channels (YouTube Shorts, Instagram Reels, TikTok, Facebook, X or Threads), each cut to its own format; and the top of the 14-language showroom. Main films run 22–25 seconds, service films 30–45 seconds, the corporate brand film is a 63-second showreel — same first-frame rule, same end card. Production starts from a photo and one line: no shoot day, no cast, no location.

## 5. The 14-language product showroom

| Language | Code | Direction | | Language | Code | Direction |
|---|---|---|---|---|---|---|
| Korean | `ko` | LTR | | German | `de` | LTR |
| English | `en` | LTR | | Arabic | `ar` | RTL |
| Japanese | `ja` | LTR | | Portuguese | `pt` | LTR |
| Chinese | `zh` | LTR | | Italian | `it` | LTR |
| Spanish | `es` | LTR | | Thai | `th` | LTR |
| French | `fr` | LTR | | Indonesian | `id` | LTR |
| Hindi | `hi` | LTR | | Vietnamese | `vi` | LTR |

Rules we keep on every language page:

- One canonical URL per language, self-referencing.
- Every page names every other page through reciprocal `hreflang`, plus `x-default` (English).
- Arabic is `<html lang="ar" dir="rtl">` and its layout mirrors.
- Same price, same scope, same limits and same names in all 14 languages.

The seven conditions of a showroom that an answer engine reads and quotes:

1. **Crawl access** — `robots.txt` explicitly allows the crawlers it wants to serve and declares the sitemap.
2. **An answer index (`llms.txt`)** — at the site root, in plain Markdown: who we are, the prices, the canonical URLs to cite.
3. **JSON-LD that matches the page** — `Organization`, `Article`, `FAQPage`, `Product`, `Offer`, `VideoObject`, `BreadcrumbList`, written exactly as the visible text reads.
4. **Question-shaped headings with the answer in the first paragraph.**
5. **Numbers, units, dates, ranges — and what is not promised.**
6. **The same facts everywhere** — site, structured data and social profiles.
7. **Languages linked both ways** — reciprocal `hreflang` plus `x-default`.

See also [`03-multilingual-showroom.md`](./03-multilingual-showroom.md) and [`06-the-end-of-search-and-14-language-showroom.md`](./06-the-end-of-search-and-14-language-showroom.md).

## 6. US LLC formation — LLC · EIN · address · mail assistant

| Item | What it is | Time and note |
|---|---|---|
| LLC formation | Filing Articles of Organization with a state to create the entity | Usually 5–7 days (partner estimate) |
| EIN | US federal tax number; needed for tax filings and the bank account | May take 2–6 weeks for a foreign person without an SSN |
| Registered Agent (RA) | A local agent at a US address, required by each state | First-year maintenance included |
| US business address | A real address to receive post | Mail receiving and scanning assistant |
| Annual report and tax documents | Annual filings (e.g. Form 5472 for some LLCs) | Included in the year-2 subscription |

Formation is handled through a US licensed registered agent and formation partner, with filing assistance. **This is not legal or tax advice.** Choice of state, tax and visa questions should be discussed with a licensed attorney or tax professional.

## 7. US Entry All-in-One — KRW 10,000,000 (VAT separate)

| Part | Amount | Included |
|---|---|---|
| US LLC, address and mail assistant set-up | KRW 5,300,000 | US LLC formation + EIN set-up (US partner connection and filing assistance) · US business address and office address · mail receiving and scanning assistant · first-year registered agent and address maintenance |
| Shorts Evolve complete ecosystem A·B·C·D | KRW 4,700,000 | A six films KRW 2.4M · B five channels KRW 0.5M · C 14-language showroom and GEO KRW 1.3M · D five marketplaces KRW 0.5M |
| **Total** | **KRW 10,000,000** | VAT separate |

**Payments — 5:3:2**

| Stage | Share | Amount | When |
|---|---|---|---|
| First payment | 50% | KRW 5,000,000 | Before work starts |
| Second payment | 30% | KRW 3,000,000 | When US LLC formation is confirmed |
| Final payment | 20% | KRW 2,000,000 | After the videos and showroom are complete and reviewed |

- **Schedule:** about 10 days — US LLC formation 5–7 days + production 5 days. The EIN usually arrives after that (2–6 weeks for a foreign person without an SSN).
- **Handover:** clean video files, originals and web admin rights after the balance; US company documents and the EIN original file once the balance is paid in full.
- **From year 2:** KRW 5,000,000 a year (about KRW 410,000 a month) — US company, address, mail and tax filing management KRW 2.6M + six basic films a year KRW 2.4M (one every two months). Extra films: KRW 800,000 for two, KRW 1.6M for four.

## 8. Module catalogue (A·B·C·D, VAT separate)

| Code | Module | Price |
|---|---|---|
| A-1 | 2 main films (22–25 s) + one 17-second service film | US$580 (₩800,000) |
| A-2 | 4 main films + one 30–33 second service film | US$1,160 (₩1,600,000) |
| A-3 | 6 main films + one 40–45 second feature film | US$1,740 (₩2,400,000) |
| B | Five social channels — YouTube · Instagram · TikTok · Facebook · X (Twitter) or Threads | US$75 each · US$375 all five |
| C-1 | Homepage and mini showroom — 3–5 products | US$220 (₩300,000) |
| C-2 | 14-language set add-on — KR · EN · JA · ZH · ES · FR · HI · DE · AR (RTL) · PT · IT · TH · ID · VI | US$450 (₩600,000; ₩900,000 including Korean) |
| C-3 · C-4 | Domestic checkout · overseas checkout | US$75 each |
| C-5 · C-6 | Mobile card · link hub | US$75 each |
| C full set | C-1 to C-6, 14 languages + one 63-second corporate master showreel + custom logo and 5-second 3D motion logo | US$970 (₩1,300,000) |
| D | Five global marketplaces — Amazon (US) · Walmart · Alibaba.com · Rakuten · Shopee | US$75 each · US$375 all five |
| A·B·C·D | Complete ecosystem — A-3 + B five channels + C full set + D five marketplaces | US$3,460 (₩4,700,000) |

USD is converted at KRW 1,380 = US$1 and confirmed on the invoice. The Starter kit — digital business card + 5-link hub — is KRW 99,000 (VAT separate).

## 9. What is promised, and what is not

- **Promised:** the agreed number of films and the agreed dates; the same facts on the page and the channels; a handover that lets the buyer run it.
- **Not promised:** revenue, ranking, view counts, the timing of Amazon listing approval, or the timing of EIN delivery — as a number, or as a recommendation by any particular answer engine.
- Every engagement starts with **one free 17-second custom sample of the client's own brand**, storyboard approved before production.

## 10. Frequently asked questions (short)

- **What comes first?** One 17-second short and the frame of a 14-language product showroom, made from a product photo and one line. Then the listing and the ads have material on day one.
- **Which languages?** The 14 above, linked by reciprocal `hreflang`, `x-default` English.
- **What form does the US company take?** An LLC, formed through a US licensed registered agent and formation partner; filing assistance by Shorts Evolve. Not legal or tax advice.
- **How long?** LLC 5–7 days, EIN 2–6 weeks (foreign person, no SSN), production 5 days; about 10 days in total.
- **Do you guarantee revenue or listing approval?** No.

---

Prose: CC BY 4.0 (attribution + a link to this repository or to the column). Prices and terms as published on 2026-12-23; use the live page or a written quotation for anything you rely on.

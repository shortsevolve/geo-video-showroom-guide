# 01 · GEO checklist for a video showroom

A 25-point checklist we run on our own site before and after a page ships. It is written for a small studio or shop with a handful of products and a short vertical video for each — not for an enterprise newsroom.

Each line says **what to check**, **why an answer engine cares**, and **how we did it** on https://shortsevolve.com/ (the live example).

---

## A. Crawl access (4 points)

- [ ] **A1 · `robots.txt` names the AI crawlers you want to serve.**
  *Why:* a blanket `User-agent: * / Allow: /` usually covers them, but naming the important ones makes the choice explicit and survives a later block added by someone else.
  *Example:* [`examples/robots.txt`](../examples/robots.txt) · live: https://shortsevolve.com/robots.txt
- [ ] **A2 · No `Disallow` on the canonical paths.**
  *Why:* one stray `Disallow: /global/` removes the very page you want quoted. After editing `robots.txt`, check each canonical URL against the Disallow rules.
- [ ] **A3 · `sitemap.xml` is declared and lists every canonical URL**, with `<lastmod>` and `xhtml:link` alternates for translated pages.
  *Live:* https://shortsevolve.com/sitemap.xml
- [ ] **A4 · `llms.txt` sits at the site root** and carries a one-paragraph summary, prices and the canonical URLs.
  *Live:* https://shortsevolve.com/llms.txt · template: [`examples/llms.txt`](../examples/llms.txt)

## B. Structured data (7 points)

- [ ] **B1 · `Organization`** with a stable `@id`, name, URL, logo, email, address and `sameAs` links to the social profiles you actually operate.
- [ ] **B2 · `Article`** on every guide or column: `headline`, `description`, `inLanguage`, `datePublished`, `dateModified`, `author`, `publisher`, `mainEntityOfPage`.
- [ ] **B3 · `FAQPage`** whose questions and answers are **visible on the page word for word**. Do not put an answer in schema that a visitor cannot read.
- [ ] **B4 · `Product`** for each showroom listing: name, sku, brand, image, description, category.
- [ ] **B5 · `Offer`** inside the product: `price`, `priceCurrency`, `availability`, `url`, and a plain description of what the price is (a demonstration price, a pre-order with no payment, a real sale).
- [ ] **B6 · `subjectOf` → `VideoObject`**: `name`, `description`, `thumbnailUrl`, `contentUrl`, `duration` (ISO 8601, e.g. `PT24.5S`), `uploadDate`, `inLanguage`.
- [ ] **B7 · `BreadcrumbList`** on inner pages, matching the visible breadcrumb trail.

*Examples:* [`examples/article-faqpage.jsonld`](../examples/article-faqpage.jsonld) · [`examples/product-video-showroom.jsonld`](../examples/product-video-showroom.jsonld)

## C. Content (7 points)

- [ ] **C1 · Headings are the buyer's question.** "What does a video cost?" beats "Our pricing philosophy".
- [ ] **C2 · The first paragraph answers it**, in two or three self-contained sentences. This is the unit that gets quoted.
- [ ] **C3 · A table holds the numbers.** Code, item, price, currency, what is included. Give every table a `<caption>`.
- [ ] **C4 · State what is NOT included and what is NOT promised** — no guaranteed ranking, views, revenue or outcomes. A stated limit is a fact an engine can quote safely.
- [ ] **C5 · Name the publisher, date and contact.** A person or team, a published date, an email and an address.
- [ ] **C6 · Use real units and durations** (17.00 seconds, 9:16, 1080×1920, KRW/USD, VAT separate) rather than "short" or "affordable".
- [ ] **C7 · Add a `translationOfWork` link** from the translated page to the original, and back with a visible language switch.

## D. Languages (3 points)

- [ ] **D1 · Reciprocal `hreflang`.** Each page names every language version including itself, plus `x-default`.
- [ ] **D2 · Stable, readable URL per language.** `/guide/…` for Korean, `/global/guide/…` for English — do not switch URL on query strings.
- [ ] **D3 · The facts match across languages.** Same price, same product, same terms; a translated page is not a different offer.

See [`03-multilingual-showroom.md`](./03-multilingual-showroom.md) for the snippets.

## E. Consistency (2 points)

- [ ] **E1 · One set of facts everywhere.** Business name, address, phone, email, prices and hours identical on the site, in JSON-LD, in `llms.txt`, and on every social profile.
- [ ] **E2 · No claim on one page that contradicts another page.** A price change is a site-wide edit, not a one-page edit.

## F. Verification (2 points)

- [ ] **F1 · Validate after deploy.** Google Rich Results Test and the Schema.org Markup Validator for each URL; `curl -I` for the canonical URL, `robots.txt`, `sitemap.xml` and `llms.txt`.
- [ ] **F2 · Record a baseline.** Before the work, search the exact strings (`"yourdomain.com"`, the article slug, the brand name) and write down the result count and which external sites cite you. Repeat a week later. A number you did not write down is a number you cannot claim.

---

## What we do not do

- Keyword stuffing, hidden text, or a keyword block at the foot of the page.
- Fake reviews, invented ratings, or invented "as seen in" mentions.
- Doorway pages or the same article copied to many domains.
- Buying links, or mass comments and posts on other people's pages.
- Putting a claim in JSON-LD that is not on the page.

These shorten a site's life. An answer engine that learns a page lies stops quoting it; a reader who finds one lie stops believing the price too.

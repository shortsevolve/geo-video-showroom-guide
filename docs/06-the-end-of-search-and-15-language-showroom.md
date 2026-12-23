# 06 · The End of Search and the 15-language GEO showroom

**The End of Search (검색의 종말)** is the name we use for the shift we build
for: a buyer no longer starts by scanning a ranked list of links. They ask an
assistant. The assistant reads the pages it can parse, quotes the one that
states its facts clearly, and recommends.

This document is the companion to
[`03-multilingual-showroom.md`](./03-multilingual-showroom.md): the same
structure, scaled to the fifteen languages our Evolve Gate showroom runs in
as of 2026-12-22 — and the honest limits of what that structure can do.

## 1. What changes when the search box is no longer the front door

| | Search-era thinking | Answer-era thinking |
|---|---|---|
| The buyer… | types a keyword and scans ten blue links | asks for "the best …", reads an answer, then checks one or two sources |
| Visibility comes from… | a top position in a list (SEO) | being the source an answer is built from (GEO) |
| The business's asset is… | keyword pages and ad bids | one canonical page per language with facts a machine can quote: who, what, price, scope, what is not promised, how to start |
| "The End of Search" means… | — | not that search engines stop working; the ranked list stops being the only, or the main, door a buyer walks through |

Two consequences for the page:

1. **Being #1 can still be invisible.** A ranked page that is vague,
   unstructured or monolingual gives an answer engine nothing to quote.
2. **The unit is the citable fact.** A self-contained two- or three-sentence
   answer under a question-shaped heading — with real prices, runtimes, units
   and limits — travels farther than a long brochure.

## 2. What an answer engine reads first

The seven signals in the main README apply in every language, unchanged:

1. **Crawl access** — `robots.txt` names the AI crawlers you want to serve and
   declares the sitemap.
2. **A short AI index** — `llms.txt` at the root states what the site is, its
   prices and the canonical URLs for citation.
3. **JSON-LD that matches the page** — `Organization`, `Article`, `FAQPage`,
   `Product`, `Offer`, `VideoObject`, `BreadcrumbList`.
4. **Question-shaped headings and answer-first paragraphs.**
5. **Numbers, units, dates and scope** — including what is *not* promised.
6. **One set of facts everywhere** — site, schema, channels and languages.
7. **Language versions linked both ways** — reciprocal `hreflang` plus
   `x-default`.

## 3. The fifteen languages

Evolve Gate's shopper showroom is live in fifteen languages. The order below
is the order of the `hreflang` block on the shopper page,
https://shortsevolve.com/deals/:

| # | Language | Code | Direction | Shopper page |
|---|---|---|---|---|
| 1 | Korean | `ko` | LTR | https://shortsevolve.com/deals/ |
| 2 | English | `en` | LTR | https://shortsevolve.com/deals/en/ |
| 3 | Japanese | `ja` | LTR | https://shortsevolve.com/deals/ja/ |
| 4 | Chinese | `zh` | LTR | https://shortsevolve.com/deals/zh/ |
| 5 | Spanish | `es` | LTR | https://shortsevolve.com/deals/es/ |
| 6 | French | `fr` | LTR | https://shortsevolve.com/deals/fr/ |
| 7 | Hindi | `hi` | LTR | https://shortsevolve.com/deals/hi/ |
| 8 | German | `de` | LTR | https://shortsevolve.com/deals/de/ |
| 9 | Arabic | `ar` | RTL | https://shortsevolve.com/deals/ar/ |
| 10 | Portuguese | `pt` | LTR | https://shortsevolve.com/deals/pt/ |
| 11 | Italian | `it` | LTR | https://shortsevolve.com/deals/it/ |
| 12 | Thai | `th` | LTR | https://shortsevolve.com/deals/th/ |
| 13 | Indonesian | `id` | LTR | https://shortsevolve.com/deals/id/ |
| 14 | Vietnamese | `vi` | LTR | https://shortsevolve.com/deals/vi/ |
| 15 | Dutch | `nl` | LTR | https://shortsevolve.com/deals/nl/ |

`x-default` points to English: https://shortsevolve.com/deals/en/

The rest of the site stays smaller on purpose: the canonical guide column is a
Korean/English pair (`ko` ↔ `en` ↔ `x-default`), and the LightShield brand
pages run in seven languages (`ko, en, ja, zh, hi, es, fr`). The
fifteen-language set is the **showroom layer**: the Evolve Gate shopper page,
the partner listing page (https://shortsevolve.com/deals/partner/), the Track 1
C-2 showroom add-on, and the US export column's 15-language product showroom.

We do not translate everything just to raise a number. A translated page is a
different page, not a different offer, and every language a site claims has to
be kept true. Fifteen is where the showroom earns its keep — a buyer arrives
in their own language and checks the price.

## 4. The reciprocal `hreflang` block (15 languages)

On the English page:

```html
<link rel="canonical" href="https://shortsevolve.com/deals/en/">
<link rel="alternate" hreflang="ko" href="https://shortsevolve.com/deals/">
<link rel="alternate" hreflang="en" href="https://shortsevolve.com/deals/en/">
<link rel="alternate" hreflang="ja" href="https://shortsevolve.com/deals/ja/">
<link rel="alternate" hreflang="zh" href="https://shortsevolve.com/deals/zh/">
<link rel="alternate" hreflang="es" href="https://shortsevolve.com/deals/es/">
<link rel="alternate" hreflang="fr" href="https://shortsevolve.com/deals/fr/">
<link rel="alternate" hreflang="hi" href="https://shortsevolve.com/deals/hi/">
<link rel="alternate" hreflang="de" href="https://shortsevolve.com/deals/de/">
<link rel="alternate" hreflang="ar" href="https://shortsevolve.com/deals/ar/">
<link rel="alternate" hreflang="pt" href="https://shortsevolve.com/deals/pt/">
<link rel="alternate" hreflang="it" href="https://shortsevolve.com/deals/it/">
<link rel="alternate" hreflang="th" href="https://shortsevolve.com/deals/th/">
<link rel="alternate" hreflang="id" href="https://shortsevolve.com/deals/id/">
<link rel="alternate" hreflang="vi" href="https://shortsevolve.com/deals/vi/">
<link rel="alternate" hreflang="nl" href="https://shortsevolve.com/deals/nl/">
<link rel="alternate" hreflang="x-default" href="https://shortsevolve.com/deals/en/">
```

Rules that decide whether the block is used or ignored:

- **The same set on all 15 pages**, self-reference included. If one page lists
  a language the other does not, engines drop the pair.
- **Absolute HTTPS URLs**, identical to that page's canonical character for
  character (trailing slash matters).
- **Direction is part of the language.** The Arabic page is
  `<html lang="ar" dir="rtl">` and its layout mirrors.
- **`x-default`** is the page for a visitor whose language did not match — for
  the showroom that is English.

## 5. Sitemap alternates for 15 languages

Every one of the 15 URLs lists the same alternates in `sitemap.xml`
(`xmlns:xhtml="http://www.w3.org/1999/xhtml"` on `<urlset>`):

```xml
<url>
  <loc>https://shortsevolve.com/deals/en/</loc>
  <xhtml:link rel="alternate" hreflang="ko" href="https://shortsevolve.com/deals/"/>
  <xhtml:link rel="alternate" hreflang="en" href="https://shortsevolve.com/deals/en/"/>
  <!-- … the remaining 13 languages … -->
  <xhtml:link rel="alternate" hreflang="vi" href="https://shortsevolve.com/deals/vi/"/>
  <xhtml:link rel="alternate" hreflang="nl" href="https://shortsevolve.com/deals/nl/"/>
  <xhtml:link rel="alternate" hreflang="x-default" href="https://shortsevolve.com/deals/en/"/>
  <lastmod>2026-12-22</lastmod>
</url>
```

## 6. One set of facts, in fifteen languages

- **Same price, same currency rule.** USD is converted at a stated rate (we
  publish KRW 1,380 = US$1), VAT is separate, and the note reads the same in
  every language.
- **Same scope and same limits.** What is included, what is not, and what is
  not promised do not change when the language changes.
- **Same names.** The official names of the two tracks and of each module
  appear in both languages in `<title>`, the JSON-LD, the sitemap and
  `llms.txt`.
- **Same video facts.** `VideoObject` names the language of each subtitle or
  narration track (`inLanguage`); 17-second vertical, 9:16, 1080×1920.
- **Same contact facts.** One email address, one phone number, one domain
  everywhere.

## 7. Launch-day checklist for a new showroom or a new language

- [ ] The canonical URL answers HTTP 200 and is self-canonical
- [ ] `hreflang` is reciprocal across all 15 languages plus `x-default`;
      `dir="rtl"` on Arabic
- [ ] `sitemap.xml` carries the same alternates with `<lastmod>`
- [ ] `llms.txt` names the showroom and its canonical URLs
- [ ] `robots.txt` allows the AI crawlers you want and declares the sitemap
- [ ] JSON-LD: `Product` + `Offer` + `VideoObject` (and `FAQPage`,
      `BreadcrumbList` where the page carries them)
- [ ] The visible FAQ text equals the `FAQPage` text word for word
- [ ] Google Merchant Center feed (RSS 2.0 with the `g:` namespace) and one
      IndexNow POST
- [ ] A `noindex` comes off in the same change as the sitemap, `llms.txt` and
      JSON-LD entries
- [ ] Verified with the Rich Results Test and Schema Markup Validator on the
      live page

## 8. Honest limits

- **We do not promise that any particular AI service will recommend a
  showroom.** The structure makes a page easy to read, quote and verify;
  whether an answer engine cites it also depends on the market, the product
  and the question.
- **"The End of Search" describes a shift in where buyers start** — a
  direction we are acting on, not a measured universal figure we claim.
- **Some large marketplaces keep their catalogue behind a closed interface**,
  and an answer engine can only read and cite what it can reach. That is a
  structural observation, not a claim about any company's intent.
- **Crawler names and conventions change.** Check the operator's current
  documentation before you commit a policy.

## 9. Canonical pages

| What | URL |
|---|---|
| Evolve Gate shopper showroom (15 languages) | https://shortsevolve.com/deals/ · https://shortsevolve.com/deals/en/ |
| Partner supplier listing (15 languages) | https://shortsevolve.com/deals/partner/ |
| The canonical column — English | https://shortsevolve.com/global/guide/irreplaceable-ai-geo-showroom.html |
| The canonical column — Korean | https://shortsevolve.com/guide/irreplaceable-ai-geo-showroom.html |
| AI index (`llms.txt`) | https://shortsevolve.com/llms.txt |
| Sitemap | https://shortsevolve.com/sitemap.xml |

# 03 · The multilingual showroom

Our pages carry three sizes of language set, on purpose: the canonical guide
column is a Korean/English pair, the LightShield brand pages run in seven
languages (the table below), and the Evolve Gate shopper showroom runs in
fifteen languages (section 7).

The seven-language set:

| Language | Code | Example path |
|---|---|---|
| Korean | `ko` | `https://shortsevolve.com/` · `/guide/…` |
| English | `en` | `https://shortsevolve.com/global/` · `/global/guide/…` |
| Japanese | `ja` | `https://shortsevolve.com/tape/ja/` (brand pages) |
| Chinese | `zh` | `https://shortsevolve.com/tape/zh/` |
| Spanish | `es` | `https://shortsevolve.com/tape/es/` |
| French | `fr` | `https://shortsevolve.com/tape/fr/` |
| Hindi | `hi` | `https://shortsevolve.com/tape/hi/` |

The principle is simple: **one canonical page per language, and every one of them names all the others.**

## 1. The reciprocal `hreflang` block

On the Korean page:

```html
<link rel="canonical" href="https://example.com/guide/article.html">
<link rel="alternate" hreflang="ko" href="https://example.com/guide/article.html">
<link rel="alternate" hreflang="en" href="https://example.com/global/guide/article.html">
<link rel="alternate" hreflang="x-default" href="https://example.com/global/guide/article.html">
```

On the English page:

```html
<link rel="canonical" href="https://example.com/global/guide/article.html">
<link rel="alternate" hreflang="en" href="https://example.com/global/guide/article.html">
<link rel="alternate" hreflang="ko" href="https://example.com/guide/article.html">
<link rel="alternate" hreflang="x-default" href="https://example.com/global/guide/article.html">
```

Checklist for the block:

- **Self-reference is included** (`hreflang="ko"` on the Korean page itself).
- **The two blocks list the same set** — `ko`, `en`, `x-default`. If one page lists a language the other does not, engines ignore the pair.
- **`x-default`** is the page for a visitor whose language did not match — for our guide pages that is the English version.
- **Absolute HTTPS URLs**, identical to the canonical URL character for character (trailing slash matters).

## 2. The sitemap alternates

In `sitemap.xml` each URL entry lists the same alternates:

```xml
<url>
  <loc>https://example.com/global/guide/article.html</loc>
  <xhtml:link rel="alternate" hreflang="en" href="https://example.com/global/guide/article.html"/>
  <xhtml:link rel="alternate" hreflang="ko" href="https://example.com/guide/article.html"/>
  <xhtml:link rel="alternate" hreflang="x-default" href="https://example.com/global/guide/article.html"/>
  <lastmod>2026-12-19</lastmod>
  <changefreq>monthly</changefreq>
  <priority>0.8</priority>
</url>
```

The `<urlset>` element needs the namespace `xmlns:xhtml="http://www.w3.org/1999/xhtml"`.

## 3. The visible language switch

The switch is an ordinary link with `hreflang` and `lang`:

```html
<a href="../../guide/article.html" hreflang="ko" lang="ko">한국어</a>
```

The Korean page links back in the same way. A visitor (and a crawler) can walk the pair without touching the URL bar.

## 4. URL structure we use

- Korean master sits at the root `/` (`/guide/…`).
- English sits under `/global/` (`/global/guide/…`), with `hreflang="en"` and `og:locale` `en_US`, alternate `ko_KR`.
- Brand pages that exist in all seven languages sit under `/tape/<code>/…` with reciprocal links among all seven.
- The fifteen-language Evolve Gate showroom sits under `/deals/` and `/deals/{code}/` — one path per language, reciprocal `hreflang` plus `x-default` (section 7).
- Never put a language in a query string (`?lang=en`) for a path-based showroom — it splits the canonical URL. (Two in-page doors, `/check/` and `/card/`, do switch on `?lang=` from a single HTML file that keeps one canonical; that is a different pattern, recorded as it runs in [`docs/12`](./12-ai-search-checklist-15-language-showroom.md).)

## 5. Keeping the facts equal

A translated page is a different page, not a different offer.

- **Same price, same currency, same VAT note.** If the English page quotes USD and the Korean page KRW, state the conversion rate used on both.
- **Same dates and same terms.** A translation published later gets its own `datePublished` but the same `dateModified` content date.
- **Same product images and video URLs** where the asset itself is language-neutral; subtitled videos differ per language and both are named in `VideoObject.inLanguage`.
- **A visible "This is a translation of" link** (`translationOfWork` in JSON-LD, a link in the footer or byline in HTML).

## 6. What to translate first

If you cannot publish every language at once, the order that paid off for us:

1. **The page that answers the price question** in English (buyers ask "how much" in every language).
2. **The core column that explains the model** in English, with `translationOfWork` pointing back to the master.
3. The brand or product page in the languages of the countries you actually ship to.

## 7. The fifteen-language Evolve Gate showroom

The shopper showroom at https://shortsevolve.com/deals/ is live in fifteen
languages (as of 2026-12-22). Each language has its own path and canonical URL,
and every one of the fifteen pages carries the same reciprocal `hreflang` set
plus `x-default` (English):

| # | Language | Code | Direction | Path |
|---|---|---|---|---|
| 1 | Korean | `ko` | LTR | `/deals/` |
| 2 | English | `en` | LTR | `/deals/en/` |
| 3 | Japanese | `ja` | LTR | `/deals/ja/` |
| 4 | Chinese | `zh` | LTR | `/deals/zh/` |
| 5 | Spanish | `es` | LTR | `/deals/es/` |
| 6 | French | `fr` | LTR | `/deals/fr/` |
| 7 | Hindi | `hi` | LTR | `/deals/hi/` |
| 8 | German | `de` | LTR | `/deals/de/` |
| 9 | Arabic | `ar` | RTL | `/deals/ar/` |
| 10 | Portuguese | `pt` | LTR | `/deals/pt/` |
| 11 | Italian | `it` | LTR | `/deals/it/` |
| 12 | Thai | `th` | LTR | `/deals/th/` |
| 13 | Indonesian | `id` | LTR | `/deals/id/` |
| 14 | Vietnamese | `vi` | LTR | `/deals/vi/` |
| 15 | Dutch | `nl` | LTR | `/deals/nl/` |

- The Arabic page is `<html lang="ar" dir="rtl">` and its layout mirrors.
- `x-default` is https://shortsevolve.com/deals/en/.
- The partner listing page (https://shortsevolve.com/deals/partner/) carries the
  same fifteen `hreflang` alternates.
- The full `hreflang` block, the sitemap alternates and a launch-day checklist
  are in [`06-the-end-of-search-and-15-language-showroom.md`](./06-the-end-of-search-and-15-language-showroom.md).


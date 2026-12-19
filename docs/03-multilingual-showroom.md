# 03 · The seven-language showroom

Our showroom and guide exist in seven languages:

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
- Never put a language in a query string (`?lang=en`) — it splits the canonical URL.

## 5. Keeping the facts equal

A translated page is a different page, not a different offer.

- **Same price, same currency, same VAT note.** If the English page quotes USD and the Korean page KRW, state the conversion rate used on both.
- **Same dates and same terms.** A translation published later gets its own `datePublished` but the same `dateModified` content date.
- **Same product images and video URLs** where the asset itself is language-neutral; subtitled videos differ per language and both are named in `VideoObject.inLanguage`.
- **A visible "This is a translation of" link** (`translationOfWork` in JSON-LD, a link in the footer or byline in HTML).

## 6. What to translate first

If you cannot publish all seven at once, the order that paid off for us:

1. **The page that answers the price question** in English (buyers ask "how much" in every language).
2. **The core column that explains the model** in English, with `translationOfWork` pointing back to the master.
3. The brand or product page in the languages of the countries you actually ship to.

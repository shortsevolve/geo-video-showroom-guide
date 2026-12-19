# 02 · Structured data examples, line by line

The JSON-LD files in [`examples/`](../examples) are cut down from pages that are live at https://shortsevolve.com/. Read this page next to the files.

All examples are a single `<script type="application/ld+json">` block using an `@graph` array. An `@graph` lets several types share `@id` references so that a `Product` can point to the same `Organization` that owns the site.

---

## 1. `Organization` + `WebPage` + `BreadcrumbList`

File: [`examples/organization-webpage.jsonld`](../examples/organization-webpage.jsonld)

```json
{
  "@type": "Organization",
  "@id": "https://example.com/#org",
  "name": "Your Brand",
  "url": "https://example.com/",
  "logo": "https://example.com/logo.jpg",
  "email": "hello@example.com",
  "sameAs": ["https://www.youtube.com/@yourchannel"]
}
```

- **`@id`** — a stable identifier. Every other node refers to the organization with `"publisher": { "@id": "https://example.com/#org" }` instead of repeating the object.
- **`sameAs`** — only the profiles you really run and keep updated. A dead profile weakens the signal.
- **`BreadcrumbList`** — mirror the breadcrumb a visitor sees: `position`, `name`, `item`.

## 2. `Article` + `FAQPage` on a guide page

File: [`examples/article-faqpage.jsonld`](../examples/article-faqpage.jsonld). Built after the column [Portal No. 1 Is Over: the AI-first showroom](https://shortsevolve.com/global/guide/irreplaceable-ai-geo-showroom.html) (Korean original: [guide/irreplaceable-ai-geo-showroom.html](https://shortsevolve.com/guide/irreplaceable-ai-geo-showroom.html)).

```json
{
  "@type": "Article",
  "@id": "https://example.com/guide/article.html#article",
  "headline": "…",
  "description": "…",
  "inLanguage": "en",
  "datePublished": "2026-12-19",
  "dateModified": "2026-12-19",
  "author":  { "@id": "https://example.com/#org" },
  "publisher": { "@id": "https://example.com/#org" },
  "mainEntityOfPage": { "@type": "WebPage", "@id": "https://example.com/guide/article.html" },
  "articleSection": "AI search & GEO",
  "keywords": "…",
  "about": { "@type": "Service", "name": "…", "provider": { "@id": "https://example.com/#org" } },
  "translationOfWork": {
    "@type": "Article",
    "url": "https://example.com/guide/article-ko.html",
    "inLanguage": "ko"
  }
}
```

- **`datePublished` / `dateModified`** — a date an engine can trust. Change `dateModified` only when the content really changes.
- **`translationOfWork`** — tells an engine that this English page is the translation of the Korean original, not a duplicate to be dropped.
- **`articleSection` / `keywords`** — descriptive, not a keyword dump. Ten honest words are enough.

### The `FAQPage` half

```json
{
  "@type": "FAQPage",
  "@id": "https://example.com/guide/article.html#faq",
  "inLanguage": "en",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is GEO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "GEO, Generative Engine Optimization, is preparing a site so AI answer engines can read, quote and cite it accurately."
      }
    }
  ]
}
```

Rules we follow:

1. **Every question and answer in the JSON-LD is visible on the page** in the same words. A validator may accept a hidden answer; an engine or a reviewer may treat it as a violation.
2. **One question, one answer, one question mark.** No multi-part question names.
3. **Answers are complete sentences**, not link lists. If a price is in the answer, write the currency and the figure.
4. **No guaranteed claims** ("guaranteed #1 recommendation") in an answer. Say what is promised and what is not.

## 3. `Product` + `Offer` + `VideoObject` on a showroom listing

File: [`examples/product-video-showroom.jsonld`](../examples/product-video-showroom.jsonld). The working version is on the live demo at https://shortsevolve.com/global/showroom/ — three unbranded concept listings, each with a 24.5-second vertical video, marked on the page as demonstration items that are not for sale.

```json
{
  "@type": "Product",
  "name": "…",
  "sku": "SE-SHOWCASE-01",
  "brand": { "@type": "Brand", "name": "…" },
  "image": "https://example.com/product.jpg",
  "description": "…",
  "disambiguatingDescription": "Demo listing — not for sale.",
  "subjectOf": {
    "@type": "VideoObject",
    "name": "…",
    "description": "…",
    "thumbnailUrl": "https://example.com/product.jpg",
    "contentUrl": "https://example.com/product.mp4",
    "duration": "PT24.5S",
    "uploadDate": "2026-12-10",
    "inLanguage": "ko"
  },
  "offers": {
    "@type": "Offer",
    "price": "148.00",
    "priceCurrency": "USD",
    "availability": "https://schema.org/OnlineOnly",
    "url": "https://example.com/showroom/#item-01"
  }
}
```

Points that matter:

- **`VideoObject` needs five fields to be eligible**: `name`, `description`, `thumbnailUrl`, `uploadDate` and either `contentUrl` or `embedUrl`. Add `duration` (ISO 8601 such as `PT24.5S`) and `inLanguage`.
- **`Offer.price` is a string** with a dot decimal, and `priceCurrency` it is an ISO code (`USD`, `KRW`). No commas, no "from", no "₩".
- **`disambiguatingDescription`** — use it when a listing is a sample. Telling the truth in the markup is part of being quotable.
- **`hasMerchantReturnPolicy` / `shippingDetails`** — for a real store, add the return window and shipping terms you actually keep.
- **One `Product` per listing**, not one Product describing a whole catalogue.

## 4. Validating

1. Open Google **Rich Results Test** and the **Schema.org Markup Validator**; test the live URL, not the local file.
2. Confirm every `@id` reference resolves inside the same page.
3. Diff the JSON-LD text against the visible page text — if an answer changed on the page, change it in the schema on the same commit.
4. Record the validation date next to `dateModified`.

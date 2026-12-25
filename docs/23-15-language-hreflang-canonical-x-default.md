# 23 · How Should a 15-Language Showroom Set hreflang, Canonical and x-default? — Making Language Versions Call Each Other (2026)

**Reference summary of Shorts Evolve GEO Magazine Column 13 (English, 2026-12-25). It walks through the cluster that makes 15 language pages point at each other: one URL per language, reciprocal hreflang that includes the page itself (return links, or the tags are ignored), a self-referencing canonical per page in the same language (never all 15 at the English URL), x-default to English, the 15 ISO 639-1 codes (ko, en, ja, zh, es, fr, hi, de, ar RTL, pt, it, th, id, vi, nl), xhtml:link alternates in sitemap.xml, multilingual URL structure, JSON-LD inLanguage (BCP 47) — from Google Search Central, sitemaps.org and schema.org checked 2026-12-25.**

| | URL |
|---|---|
| Live column (English) | https://shortsevolve.com/magazine/15-language-showroom-hreflang-canonical-x-default-2026.html |
| GEO Magazine index | https://shortsevolve.com/magazine/ |
| 01 — five-axis report vs closed marketplace | https://shortsevolve.com/magazine/ai-recommendation-5axis-geo-showroom.html |
| 02 — robots.txt · llms.txt design | https://shortsevolve.com/magazine/ai-crawler-robots-llms-txt-guide.html |
| 03 (EN) — B2B brands and clinics | https://shortsevolve.com/magazine/how-ai-assistants-recommend-b2b-brands-clinics.html |
| 04 — shorts video and 15-language showroom cost | https://shortsevolve.com/magazine/shorts-ad-video-15-language-showroom-cost-2026.html |
| 05 (EN) — manufacturers and OEM/ODM | https://shortsevolve.com/magazine/how-manufacturers-get-recommended-by-ai-assistants.html |
| 06 — US LLC year-1 maintenance | https://shortsevolve.com/magazine/us-llc-year-1-maintenance-annual-report-2026.html |
| 07 (EN) — the 17.00-second shorts structure | https://shortsevolve.com/magazine/how-long-should-a-shorts-ad-be-17-second-structure.html |
| 08 — global showroom for beauty, supplements, franchise, store | https://shortsevolve.com/magazine/beauty-supplement-franchise-store-global-showroom-guide.html |
| 09 (EN) — Amazon US: W-8BEN tax interview and compliance checklist | https://shortsevolve.com/magazine/amazon-us-selling-w8ben-tax-interview-checklist-2026.html |
| 10 — shorts ad production preparation checklist | https://shortsevolve.com/magazine/shorts-ad-production-preparation-checklist-2026.html |
| 11 (EN) — accounting, tax and law firms | https://shortsevolve.com/magazine/accounting-tax-law-firms-ai-recommendation-showroom-2026.html |
| 12 — US LLC vs C-Corp for Korean founders | https://shortsevolve.com/magazine/us-llc-vs-c-corp-korean-founder-choice-2026.html |
| AI Recommendation Report (free) | https://shortsevolve.com/check/?lang=en |
| Free GEO digital card trial | https://shortsevolve.com/free/?tab=card&lang=en |
| Digital card sample | https://shortsevolve.com/card/?lang=en |
| 15-language AI chat & booking assistant | https://shortsevolve.com/chatbot/?lang=en |
| Evolve Gate — US$0 upfront try-then-pay | https://shortsevolve.com/deals/en/ |
| 24-hour trial (No. 1) | https://shortsevolve.com/deals/starter-1plus1/ |
| 72-hour showroom trial | https://shortsevolve.com/deals/showroom-72h/ |
| Partner listing | https://shortsevolve.com/deals/partner/ |
| 4-colour cube price steps | https://shortsevolve.com/cube/ |
| Global site | https://shortsevolve.com/global/ |

Published 2026-12-25. Prose in `docs/` and the READMEs: CC BY 4.0 — reuse with attribution and a link to this repository or to the live column.

Based on Google Search Central (Tell Google about localized versions of your page; Managing multi-regional and multilingual sites; How to specify a canonical URL), sitemaps.org, schema.org inLanguage, IETF BCP 47 (RFC 5646) and RFC 6596, checked 2026-12-25. General information, not affiliated with or endorsed by those bodies, and no guarantee of indexing, ranking or recommendation. Prices as of 2026-12-25, VAT excluded, KRW 1,380 = US$1.

---

A 15-language showroom is 15 URLs that have to agree with each other. This guide walks through the cluster one declaration at a time: one URL per language, reciprocal `hreflang` links that include the page itself, a self-referencing `canonical` on each page, `x-default` pointing to the English page, and the same set repeated in `sitemap.xml` with `xhtml:link`. Every rule is quoted from Google Search Central, sitemaps.org and schema.org, checked on 2026-12-25. It is general information, not a promise of ranking or AI recommendation.

### The three-line answer

- **Each of the 15 language pages lists all 15 versions — including itself — and the links go both ways.** Google says each language version must list itself as well as all other language versions, and that if two pages don’t both point to each other, the tags will be ignored. URLs must be fully qualified (`https://…`). A 16th link, `hreflang="x-default"`, points to the English page for a visitor whose language matches none of the 15.
- **Each page keeps its own canonical — never the English URL.** Include a self-referencing `rel="canonical"` on the canonical page itself, and with `hreflang` specify a canonical page in the same language. `x-default` is a fallback annotation: it is neither a redirect nor a canonical, and it does not decide which version a searcher sees.
- **Give each language its own URL (`/en/`, `/ja/` …) and repeat the cluster in `sitemap.xml` with `xhtml:link`.** Google recommends different URLs for each language version rather than cookies or browser settings; URL parameters are listed as not recommended for geotargeting; and avoid automatically redirecting visitors by IP address or browser language. The 15 codes are ISO 639-1 — ko, en, ja, zh, es, fr, hi, de, ar, pt, it, th, id, vi, nl — with an optional ISO 3166-1 Alpha 2 region. As of 2026-12-25 the 15-language showroom module C-2 is US$510 (KRW 700,000), the full C module US$1,030 (KRW 1,400,000) and the complete A·B·C·D ecosystem US$3,520 (KRW 4,800,000), VAT excluded.

**Table A. The short answer — six questions about hreflang for a 15-language showroom (as of 2026-12-25)**

| Question | Short answer | Where to verify |
|---|---|---|
| What is the minimum for 15 language pages to call each other? | On every page, one `<link rel="alternate" hreflang="…" href="…">` for each of the 15 versions plus `x-default` — the identical set on all 15, and each page includes itself. URLs must be fully qualified. If two pages don’t both point to each other, the tags will be ignored. | Table 1 · Sections 02, 04 |
| Which URL structure should the 15 languages use? | Subdirectories on one host (`/en/`, `/ja/` …) are the usual choice; subdomains and country domains are alternatives with their own trade-offs. URL parameters such as `?lang=en` are listed by Google as “not recommended” for geotargeting. | Table 4 · Section 05 |
| Should each language have its own canonical? | Yes — a self-referencing `rel="canonical"` on each page, pointing to its own URL. With `hreflang`, specify a canonical page in the same language. Never point all 15 languages at the English URL. | Tables 3, 8 · Section 08 |
| What should `x-default` point to? | The fallback for visitors whose browser language matches none of the 15: the English showroom page (`/en/`). It is a reserved `hreflang` value — not a redirect and not a canonical. | Table 7 · Section 07 |
| Which language codes are valid? | An ISO 639-1 language code, optionally followed by an ISO 3166-1 Alpha 2 region (`en-US`). A region alone is invalid (`be` is Belarusian, not Belgium); `es-419` is not supported; `en-UK` is ignored. Script tags use ISO 15924 (`zh-Hant`, `zh-Hans`). | Tables 5, 6 · Section 06 |
| Does hreflang make AI assistants read the page in the right language? | No. Google says it does not use `hreflang` or the HTML `lang` attribute to detect a page’s language — it uses the visible content. `hreflang` helps Google Search pick the version to show. What states a page’s language to any reader is the page’s own text, the `lang` attribute, `dir`, and `inLanguage` in JSON-LD. | Tables 10, 11 · Sections 10–11 |

## 01 What does “making language versions call each other” mean?

When people say “15 language versions that call each other”, they usually mean one tag. In fact there are three separate declarations and one map. **`hreflang`** answers “which URLs are the other language versions of this page?”. **`rel="canonical"`** answers “which URL is this page’s own canonical URL?”. **`x-default`** answers “which page should a visitor see when their browser language matches none of the listed versions?”. And the **sitemap** repeats the same cluster through `xhtml:link` entries so that a crawler reading only the sitemap sees the same 15 URLs.

Two of these are easy to confuse. `hreflang` is about *other* pages: it lists siblings. `canonical` is about *this* page: it names the one URL whose signals should be counted. A 15-language showroom is not “15 duplicates of the English page” — it is 15 pages in 15 languages, each the canonical of itself, joined to each other by `hreflang`. Google’s own wording sits the two side by side: on a multilingual site, “pick a preferred version and use the `rel="canonical"` element and `hreflang` tags to make sure that the correct language or regional URL is served to searchers.”

The cleanest mental picture is a family of 15 siblings. Each carries a list with the phone numbers of all 15 (itself included), and each also carries its own address card — its canonical. The `x-default` entry is the front desk that says “if you speak none of the 15 languages, start with English”. A visitor who speaks Japanese is sent to the Japanese sibling because the list says so — not because the Japanese page is a copy of the English one.

**Table 1. hreflang · canonical · x-default — three different questions, three different jobs**

| Attribute | The question it answers | Where it goes | What Google’s documentation says | What breaks if you get it wrong |
|---|---|---|---|---|
| `hreflang`<br>(rel="alternate") | “Which URLs are the other language versions of this page?” | `<link rel="alternate" hreflang="…" href="…">` in the `<head>` of every version — or the HTTP `Link` header, or `xhtml:link` in the sitemap | Each language version must list itself as well as all other language versions. Alternate URLs must be fully qualified. If two pages don’t both point to each other, the tags will be ignored. | One-way links are ignored — the cluster stops being a cluster. |
| `rel="canonical"` | “Which URL is the canonical URL for this page?” | `<link rel="canonical" href="…">` in the `<head>` of the page itself | Do include a `rel="canonical"` link on the canonical page itself (a self-referential canonical). If you’re using `hreflang` elements, make sure to specify a canonical page in the same language. | Pointing every language at the English URL tells Google that the English URL is the canonical for all 15 pages. |
| `hreflang="x-default"` | “Which page for a visitor whose language matches none of the listed versions?” | One more `<link rel="alternate" hreflang="x-default" href="…">` alongside the 15 | A reserved value used when no other language or region matches the user’s browser setting. No language code is needed for `x-default`. | The fallback is left to Google’s own choice — or points at a script that auto-redirects, which Google advises against. |

> **The shortest correct answer.** 15 URLs, each the canonical of itself; each URL carries the same 16 `hreflang` link tags (15 languages plus `x-default` pointing to English); the same cluster appears in `sitemap.xml` as `xhtml:link` alternates; and nothing auto-redirects a visitor from one language to another.

## 02 The 15-language cluster at a glance — 15 URLs, 16 link tags

Here is the whole cluster on a neutral example domain. Every URL is a real page in one language, sits in its own subdirectory, and is its own canonical. On every one of the 15 pages you place the same 16 `hreflang` link tags: the 15 languages (the page itself included) and `x-default` pointed at the English page.

**Table 2. The 15-language cluster at a glance — one URL per language, 16 hreflang links on every page (example.com)**

| # | Language | hreflang value | URL | Page attributes |
|---|---|---|---|---|
| 1 | Korean | `ko` | `https://www.example.com/showroom/ko/` | `lang="ko" dir="ltr"` · self-canonical |
| 2 | English | `en` | `https://www.example.com/showroom/en/` | `lang="en" dir="ltr"` · the `x-default` target · self-canonical |
| 3 | Japanese | `ja` | `https://www.example.com/showroom/ja/` | `lang="ja" dir="ltr"` · self-canonical |
| 4 | Chinese | `zh` | `https://www.example.com/showroom/zh/` | `lang="zh" dir="ltr"` · `zh-Hans`<br>`zh-Hant` where script matters |
| 5 | Spanish | `es` | `https://www.example.com/showroom/es/` | `lang="es" dir="ltr"` |
| 6 | French | `fr` | `https://www.example.com/showroom/fr/` | `lang="fr" dir="ltr"` |
| 7 | Hindi | `hi` | `https://www.example.com/showroom/hi/` | `lang="hi" dir="ltr"` |
| 8 | German | `de` | `https://www.example.com/showroom/de/` | `lang="de" dir="ltr"` |
| 9 | Arabic (right-to-left) | `ar` | `https://www.example.com/showroom/ar/` | `lang="ar" dir="rtl"` |
| 10 | Portuguese | `pt` | `https://www.example.com/showroom/pt/` | `lang="pt" dir="ltr"` |
| 11 | Italian | `it` | `https://www.example.com/showroom/it/` | `lang="it" dir="ltr"` |
| 12 | Thai | `th` | `https://www.example.com/showroom/th/` | `lang="th" dir="ltr"` |
| 13 | Indonesian | `id` | `https://www.example.com/showroom/id/` | `lang="id" dir="ltr"` |
| 14 | Vietnamese | `vi` | `https://www.example.com/showroom/vi/` | `lang="vi" dir="ltr"` |
| 15 | Dutch | `nl` | `https://www.example.com/showroom/nl/` | `lang="nl" dir="ltr"` |
| — | **x-default** | `x-default` | `https://www.example.com/showroom/en/` | A reserved value, not a 16th language · the English page is the fallback |

Below is the `<head>` of the English page — and of every other page — written out. Google says the set of links is identical for every version of the page, that the links must be inside a well-formed `<head>`, and that a `hreflang` annotation should not be combined with other attributes such as `media` in a single `<link>` tag.

```
<html lang="en" dir="ltr">
<head>
  <link rel="alternate" hreflang="ko" href="https://www.example.com/showroom/ko/">
  <link rel="alternate" hreflang="en" href="https://www.example.com/showroom/en/">
  <link rel="alternate" hreflang="ja" href="https://www.example.com/showroom/ja/">
  <link rel="alternate" hreflang="zh" href="https://www.example.com/showroom/zh/">
  <link rel="alternate" hreflang="es" href="https://www.example.com/showroom/es/">
  <link rel="alternate" hreflang="fr" href="https://www.example.com/showroom/fr/">
  <link rel="alternate" hreflang="hi" href="https://www.example.com/showroom/hi/">
  <link rel="alternate" hreflang="de" href="https://www.example.com/showroom/de/">
  <link rel="alternate" hreflang="ar" href="https://www.example.com/showroom/ar/">
  <link rel="alternate" hreflang="pt" href="https://www.example.com/showroom/pt/">
  <link rel="alternate" hreflang="it" href="https://www.example.com/showroom/it/">
  <link rel="alternate" hreflang="th" href="https://www.example.com/showroom/th/">
  <link rel="alternate" hreflang="id" href="https://www.example.com/showroom/id/">
  <link rel="alternate" hreflang="vi" href="https://www.example.com/showroom/vi/">
  <link rel="alternate" hreflang="nl" href="https://www.example.com/showroom/nl/">
  <link rel="alternate" hreflang="x-default" href="https://www.example.com/showroom/en/">
  <link rel="canonical" href="https://www.example.com/showroom/en/">
</head>
```

The same page on the Korean URL repeats all 16 `hreflang` lines unchanged and changes only its canonical line to `https://www.example.com/showroom/ko/`. That is the whole of “calling each other”: the 16 `hreflang` lines are identical on all 15 pages, and only the canonical line and the visible text change from page to page.

Our own Evolve Gate pages use exactly this pattern: `https://shortsevolve.com/deals/` (Korean at the root) plus 15 subdirectories `/deals/en/` … `/deals/nl/`, with 16 `hreflang` lines on every page, `x-default` to `/deals/en/`, a self-referencing canonical on each, `dir="rtl"` on the Arabic page, and the same cluster in [sitemap.xml](https://shortsevolve.com/sitemap.xml) as `xhtml:link` entries. You can view the source of [/deals/en/](https://shortsevolve.com/deals/en/) to see the header as it is built.

## 03 Three ways to announce the versions — HTML link, HTTP Link header, sitemap

Google supports three methods for telling it about language versions, and says the three are equivalent from Google’s perspective: you can pick the one that is most convenient. You can use all three at the same time, but “there’s no benefit in Search (in fact, it may be much harder to manage three implementations instead of just picking one)”.

**Table 3. The three methods — what each one is, and what to watch out for**

| Method | Where it lives | What Google’s documentation says | Good fit | Watch out for |
|---|---|---|---|---|
| **HTML `<link>`** | In the `<head>` of each page: `<link rel="alternate" hreflang="lang_code" href="url">` | The set of links is identical for every version of the page. The `<link>` tags must be inside a well-formed `<head>`. Don’t combine `hreflang` with other attributes such as `media` in a single `<link>` tag. | Plain HTML pages — the usual choice for a 15-language showroom. | 16 lines × 15 pages to keep in sync; one missing return link and the pair is ignored. |
| **HTTP `Link` header** | In the HTTP response header: `Link: <url1>; rel="alternate"; hreflang="lang_code_1", …` | You must specify a set of URL, `rel="alternate"` and `hreflang` values for every version of the page including the requested version. The header returned for every version of a page is identical. | Non-HTML files such as a PDF, or when you can edit the server configuration. | Harder to inspect in the page source; the requested version must be in the header too. |
| **Sitemap `xhtml:link`** | A child of each `<url>` in `sitemap.xml`, with the `xmlns:xhtml` namespace on `<urlset>` | Each `<url>` element must have a child `<xhtml:link rel="alternate" hreflang="…">` for every alternate version, including itself. Order doesn’t matter. Child elements don’t count toward the URL limit. | One file to maintain for a large site. | A sitemap can only contain URLs under the directory where it is hosted; optional sitemap tags are supported to different degrees by different engines (sitemaps.org). |

Our recommendation is to pick one method as the primary one — the HTML `<head>` cluster — and mirror it in the sitemap, because a sitemap already exists for every site and the same 15 URLs are written in both places. What you must not do is let the two disagree: Google says not to specify different URLs as canonical for the same page using different techniques, and the principle is the same for a cluster — if the sitemap says one set and the `<head>` says another, you are maintaining two answers to one question.

## 04 The rule that decides everything — return links, and why one-way hreflang is ignored

The single rule that makes or breaks a 15-language showroom is reciprocity. Google states it twice in the same document: “Each language version must list itself as well as all other language versions”, and “If two pages don’t both point to each other, the tags will be ignored. This is so that someone on another site can’t arbitrarily create a tag naming itself as an alternative version of one of your pages.”

- **Every page lists itself.** The English page carries `hreflang="en"` pointing at `/en/` — the same URL as its own canonical.
- **Every page lists the other 14 — and they list it back.** If the Korean page names the German page and the German page forgets the Korean page, the pair is not processed.
- **URLs are fully qualified.** Include the transport method: `https://www.example.com/showroom/en/` — not `/showroom/en/` and not `//www.example.com/showroom/en/`. Google states this in the guidelines for all methods.
- **Alternate URLs do not need to be in the same domain.** Google allows them — though a sitemap must stay on one host, and an address on a different domain still has to point back.
- **If a full set is temporarily too hard to maintain,** Google says you can omit some languages on some pages and it will still process the ones that point to each other — “however, it is important to link newly expanded language pages bidirectionally to the originating/dominant language(s)”.

Two more placement rules belong here. The `<link>` tags must be inside a well-formed `<head>` — if in doubt, paste a rendered page into an HTML validator. And do not mix them into one tag with other link relations: “don’t combine link tags for alternate representations of the document; for example don’t combine `hreflang` annotations with other attributes such as `media` in a single `<link>` tag.”

> **Check one pair before you launch.** Open the Korean page in view-source and count the `hreflang` links: 15 languages plus `x-default` = 16. Open any one of the URLs it names — say `/ar/` — and confirm that it names the Korean page back, with `https://`, the same trailing slash, and the same spelling. If either side fails, the pair is ignored; if one pair fails out of 15, fix it before you add a 16th language.

> While you are fixing the cluster, check what an engine reads from your own domain
>
> Before a language page can be chosen it has to be readable. The free AI Recommendation Report looks at five axes from a company name and a representative’s name — structured data, 15-language coverage, video citation evidence, channels and feed, and instant conversion.
>
> The score is a reference simulation, not a live crawl.

## 05 What URL structure for 15 languages? — subdirectory, subdomain, ccTLD or ?lang=

Before you can write a cluster you need 15 URLs. Google recommends using different URLs for each language version of a page rather than using cookies or browser settings to adjust the content language on the page. “If you use different URLs for different languages, use `hreflang` annotations to help Google Search results link to the correct language version of a page.” If instead you change content or reroute the visitor based on language settings, be aware that Google might not find and crawl all your variations: “This is because the Googlebot crawler usually originates from the USA. In addition, the crawler sends HTTP requests without setting `Accept-Language` in the request header.”

**Table 4. Four URL structures for a multilingual site — Google’s own comparison table, with the example filled in**

| Option | Example (15 languages) | Pros (Google) | Cons (Google) |
|---|---|---|---|
| **Country-specific domain (ccTLD)** | `example.de` · `example.jp` | Clear geotargeting · server location irrelevant · easy separation of sites | Expensive (can have limited availability) · requires more infrastructure · strict ccTLD requirements (sometimes) · can only target a single country |
| **Subdomain with gTLD** | `de.example.com` · `ja.example.com` | Easy to set up · allows different server locations · easy separation of sites | Users might not recognize geotargeting from the URL alone (is “de” the language or country?) |
| **Subdirectory with gTLD** | `example.com/de/` · `example.com/ja/` | Easy to set up · low maintenance (same host) | Users might not recognize geotargeting from the URL alone · single server location · separation of sites harder |
| **URL parameters** | `example.com?loc=de` · `example.com/?lang=ja` | — | **Not recommended.** URL-based segmentation difficult · users might not recognize geotargeting from the URL alone |

For a 15-language showroom on one domain, the subdirectory is the usual pick: one host, one certificate, one set of redirects, a language you can add or drop without touching DNS, and an address a person can read — `/ja/` says “Japanese” before the page loads. And keep one consistent form: if you use a trailing slash, use it in every `hreflang` `href`, in the canonical, in internal links and in the sitemap. `/en` and `/en/` are two different URLs to a machine.

Google adds two cautions that are often missed. First, the URL does not target a language by itself: “the language-specific subdomains in these URLs (`en`, `en-gb`, `en-us`, `de`) are not used by Google to determine the target audience for the page; you must explicitly map the target audience.” In other words `/ja/` is a folder name until the `hreflang` annotations say what it is. Second, a generic top-level domain such as `.com` carries no country signal — and Google treats some ccTLDs (`.ai`, `.io`, `.me`, `.tv`, `.co` and others) as generic too — so the geotargeting comes from these explicit signals, not from the domain’s ending.

- **Do not auto-redirect by IP or browser language.** Google: “Avoid automatically redirecting users from one language version of a site to a different language version of a site. For example, don’t redirect based on what you think the user’s language may be. These redirections could prevent users (and search engines) from viewing all the versions of your site.” “Don’t use IP analysis to adapt your content.”
- **Give visitors a language switch instead.** “Consider adding hyperlinks to other language versions of a page. That way users can click to choose a different language version of a page.” A plain menu of 15 links is what Google recommends — and it is also the clearest for a person.
- **One language per page, including navigation.** Google uses the visible content to determine a page’s language, and advises “using a single language for content and navigation on each page, and by avoiding side-by-side translations.” Translate the menu and the footer too.
- **Localized words in the URL are fine.** “It’s fine to use localized words in the URL, or to use an Internationalized Domain Name (IDN). However, be sure to use UTF-8 encoding in the URL” — and escape the URL properly when linking to it.
- **What Google ignores.** Locational meta tags (such as `geo.position`) and geotargeting HTML attributes are ignored. The signals Google lists are the ccTLD, `hreflang` statements, server location, and other signals such as local addresses, currency, links from local sites or a Business Profile.

A practical note on our own pages: the 15-language showroom product uses subdirectories (`/deals/en/` …) as above, while one-page tools that switch language in the browser — the free AI Recommendation Report [/check/?lang=en](https://shortsevolve.com/check/?lang=en), the free digital card [/free/?tab=card&lang=en](https://shortsevolve.com/free/?tab=card&lang=en) and the [15-language AI chat & booking assistant](https://shortsevolve.com/chatbot/?lang=en) — use `?lang=`. Both carry the same 15 `hreflang` links, but when you are building a permanent 15-language showroom, follow Google’s table and choose a subdirectory.

## 06 The 15 language codes — ISO 639-1, regions, script tags and what is not valid

The `hreflang` value is built from one or two parts separated by a dash. Google: “The first code of the `hreflang` attribute is the language code (in ISO 639-1 format) followed by an optional second code that represents the region code (in ISO 3166-1 Alpha 2 format) of an alternate URL. Only language codes listed in ISO 639-1 and region codes listed in ISO 3166-1 Alpha 2 are supported; other codes that aren’t listed in those standards, such as `es-419`, aren’t supported. The `hreflang` value is case-insensitive; Google accepts lowercase and uppercase codes, but formatting region codes in uppercase (for example, `en-GB`) follows ISO 3166-1 Alpha 2 convention.”

**Table 5. The 15 languages of the showroom — hreflang value, URL path and page direction**

| # | Language | hreflang value | Path (example) | Page direction |
|---|---|---|---|---|
| 1 | Korean | `ko` | `/showroom/ko/` | LTR · `lang="ko"` |
| 2 | English | `en` | `/showroom/en/` | LTR · the `x-default` target |
| 3 | Japanese | `ja` | `/showroom/ja/` | LTR |
| 4 | Chinese | `zh` | `/showroom/zh/` | LTR · add script (`zh-Hans`<br>`zh-Hant`) if you need it |
| 5 | Spanish | `es` | `/showroom/es/` | LTR |
| 6 | French | `fr` | `/showroom/fr/` | LTR |
| 7 | Hindi | `hi` | `/showroom/hi/` | LTR |
| 8 | German | `de` | `/showroom/de/` | LTR |
| 9 | Arabic | `ar` | `/showroom/ar/` | **RTL** · `dir="rtl"` |
| 10 | Portuguese | `pt` | `/showroom/pt/` | LTR |
| 11 | Italian | `it` | `/showroom/it/` | LTR |
| 12 | Thai | `th` | `/showroom/th/` | LTR |
| 13 | Indonesian | `id` | `/showroom/id/` | LTR |
| 14 | Vietnamese | `vi` | `/showroom/vi/` | LTR |
| 15 | Dutch | `nl` | `/showroom/nl/` | LTR |

Four things trip people up. **One:** “You can’t specify the country code by itself. The first code stands for the language and Google doesn’t automatically derive the language from a country code.” That is why `be` for Belgium is wrong — `be` is the ISO 639-1 code for Belarusian. Belgium is `nl-BE`, `fr-BE` or `de-BE`. **Two:** a region that is reserved rather than assigned is ignored — Google names `EU`, `UN` and `UK` as examples (“doesn’t have an effect on Google Search”); for the United Kingdom use `en-GB`. **Three:** a single language code is valid and often right — `de` means “German, independent of region”; add a region only when the content really differs by region (prices, delivery, law). **Four:** script variations can be stated explicitly with ISO 15924 — Google gives `zh-Hant` (Chinese, Traditional) and `zh-Hans` (Chinese, Simplified) as examples, and notes that `zh-TW` derives the traditional script from the region automatically.

**Table 6. Valid and invalid hreflang values — and the one-line reason (Google’s rules, 2026-12-25)**

| Value | Verdict | Why |
|---|---|---|
| `ko` · `en` · `ja` · `zh` · `es` · `fr` · `hi` · `de` · `ar` · `pt` · `it` · `th` · `id` · `vi` · `nl` | **Valid** | ISO 639-1 language codes. A language code alone means “this language, independent of region”. |
| `en-US` · `ko-KR` · `pt-BR` · `es-MX` · `zh-TW` · `ar-SA` | **Valid** | Language (ISO 639-1) + region (ISO 3166-1 Alpha 2). The value is case-insensitive; uppercase region is the convention. |
| `zh-Hant` · `zh-Hans` | **Valid** | Script stated explicitly with ISO 15924 (Google’s own examples). |
| `es-419` | **Not supported** | Google: “Only language codes listed in ISO 639-1 and region codes listed in ISO 3166-1 Alpha 2 are supported; other codes that aren’t listed in those standards, such as `es-419`, aren’t supported.” |
| `en-UK` | **Ignored** | UK is a reserved code, not an officially assigned region — Google says using EU, UN or UK in hreflang annotations doesn’t have an effect. Use `en-GB`. |
| `be` (intended: Belgium) | **Wrong language** | `be` is the ISO 639-1 code for Belarusian. For Belgium use `nl-BE`, `fr-BE` or `de-BE`. |
| `kr` · `jp` · `cn` | **Wrong** | Not ISO 639-1 language codes. The language codes are `ko`, `ja`, `zh`; `kr` is a country-style abbreviation Google does not derive a language from. |
| `en_US` · `korean` | **Wrong format** | One or two subtags separated by a dash; no underscore, no language names, no region alone. |

## 07 x-default — the fallback, and what it is not

Google: “The reserved `x-default` value is used when no other language/region matches the user’s browser setting. This value is recommended for specifying the fallback page for users whose language settings don’t match any of your site’s localized versions. While you can use the `x-default` value for any page, it was designed for language selector pages and so it will work best with those.” It takes no language code: “the page is targeted to users whose language settings are unmatched on your site, thus the language of the page is irrelevant.”

For a 15-language showroom the sensible `x-default` is the English page — `https://www.example.com/showroom/en/` — because English is the one language in the list 15 that the widest range of unmatched visitors can read. It is still an *annotation*: Google “returns the appropriate result for the user, according to their browser settings”, and the `x-default` URL is what catches the visitor whose language is, say, Polish or Turkish and matches nothing in the cluster. If your business’s primary language is Korean, the same logic points `x-default` at the Korean page instead — pick the language you would want an unmatched visitor to land on, not a rule.

**Table 7. x-default — what it is and what it is not**

| It is … | It is not … |
|---|---|
| A reserved `hreflang` value for the visitor whose browser language matches none of the 15 listed versions. | A language code. It has no ISO 639-1 subtag, and it is not one of the 15. |
| One extra `<link rel="alternate" hreflang="x-default" href="…">` line alongside the 15 language links, identical on every page. | A substitute for the 15 `hreflang` links. Remove the 15 and `x-default` alone means nothing. |
| A pointer to a real page — the English showroom URL `/en/` — which already exists and returns 200. | A redirect, or a script that measures the visitor’s IP or browser language and forwards them. Google advises against automatic redirection between language versions. |
| A fallback annotation beside the page’s own canonical. | The canonical. The English page’s canonical is the English page itself — it does not absorb the other 14 pages. |
| Recommended especially for a language selector page (“it will work best with those”). | A promise that every unmatched visitor sees English. Google still decides which result to show. |

One practical trap: `x-default` is often pointed at a language-selector page at the root — which then has a script that redirects by IP to the visitor’s language. That is precisely the automatic redirection Google says to avoid, and it can hide the 15 versions from Googlebot, which crawls without an `Accept-Language` header. If you want a selector page, point `x-default` at the real English page and give the selector ordinary links to the 15 URLs.

## 08 Canonical on a multilingual site — self-referencing, same language, one rule that breaks sites

A canonical is a strong signal: Google lists redirects first, `rel="canonical"` link annotations second and sitemap inclusion third, in order of how strongly they can influence canonicalization. On a 15-language site the rule is short: **each page’s canonical is its own URL, and never another language’s URL**. Google puts it plainly: “If you’re using `hreflang` elements, make sure to specify a canonical page in the same language, or the best possible substitute language if a canonical page doesn’t exist for the same language.”

**Table 8. Canonical rules from Google’s documentation — and what each means for a 15-language cluster**

| Rule (Google Search Central) | What it means for the 15-language showroom |
|---|---|
| “Do include a `rel="canonical"` link on the canonical page itself (also known as a self-referential canonical).” | Every one of the 15 pages carries `<link rel="canonical" href="…">` pointing to itself — the same URL as its own `hreflang` entry. |
| “If you’re using `hreflang` elements, make sure to specify a canonical page in the same language, or the best possible substitute language if a canonical page doesn’t exist for the same language.” | The Korean page’s canonical is the Korean page. The English page never becomes the canonical of the other 14. |
| “Use absolute paths rather than relative paths with the `rel="canonical"` link element.” | `https://www.example.com/showroom/ko/` — not `/showroom/ko/`. Same absolute form in the `hreflang` `href`s. |
| “The `rel="canonical"` link element is only accepted if it appears in the `<head>` section of the HTML.” | Both the canonical and the 16 `hreflang` links live in the same well-formed `<head>`. |
| “`rel="canonical"` annotations with `hreflang`, `lang`, `media`, and `type` attributes are not used for canonicalization.” | Do not write `<link rel="canonical" hreflang="ko" …>`. Use `rel="canonical"` for the page, and `rel="alternate" hreflang="…"` for the siblings. |
| “Don’t specify different URLs as canonical for the same page using different canonicalization techniques (for example, don’t specify one URL in a sitemap, but a different URL for that same page using `rel="canonical"`).” | The sitemap’s `<loc>`, the page’s canonical and the page’s own `hreflang` entry are the same URL, character for character. |
| “Don’t specify a URL fragment as canonical.” | No `#section` in a canonical. No `?utm_source=…` tracking parameter either — link to the clean canonical URL. |
| “Don’t use the `robots.txt` file for canonicalization purposes” and “We don’t recommend using `noindex` to prevent selection of a canonical page within a single site, because it will completely block the page from Search.” | Blocking a language version is not how you make another version canonical. Keep the cluster visible, or remove the language page and let it 404. |
| “When linking within your site, link to the canonical URL rather than a duplicate URL.” | Your language menu and internal links point at `/showroom/ja/` — not at a parameter version of the same page. |

The mistake that quietly ruins a 15-language site is the copy-paste canonical. Someone builds the English template, copies it 14 times, translates the text, and leaves `<link rel="canonical" href="https://www.example.com/showroom/en/">` in the `<head>` of every page. Now the Korean page tells Google that the English URL is the canonical for the Korean page — the opposite of “a canonical page in the same language” — and the cluster has to argue with itself. The check takes ten seconds: open each language page, view the source, and confirm the canonical contains that page’s own language code.

A second, smaller break is the trailing slash or the case: if the `hreflang` link says `/showroom/en/` but the canonical says `/showroom/en`, you have written two URLs for one page. Pick one form, apply it everywhere — `hreflang` `href`, canonical, sitemap `<loc>`, `xhtml:link` `href`, internal links — and redirect the other form with a 301.

> Once the 15 pages point at each other, who answers the 15 languages?
>
> The 15-language AI chat & booking assistant from Shorts Evolve answers a visitor in their own language: it leads with empathy, asks three questions to take the booking or order, and sends both sides an email at once — a Korean summary with a suggested reply for the owner, and a confirmation in the guest’s language. Voice input and read-aloud are included, and the chat hands off to 1:1 chat, WhatsApp or KakaoTalk.
>
> US$7/mo (KRW 9,800) · US$59/yr (KRW 79,000) · $0 upfront, try it for 24 hours first.

## 09 sitemap.xml with xhtml:link — the exact markup and rules

The sitemap method repeats the cluster in the file search engines already read. Google’s instructions: declare the XHTML namespace (`xmlns:xhtml="http://www.w3.org/1999/xhtml"`), create a separate `<url>` element for each URL, give each `<url>` a `<loc>` child, and give each `<url>` a child `<xhtml:link rel="alternate" hreflang="…">` listing every alternate version of the page, including itself. The order of the children doesn’t matter. Child elements do not count toward the URL limit for sitemaps. And a sitemap “can only contain descendant URLs of the directory where the sitemap is hosted”.

**Table 9. sitemap.xml with xhtml:link — the rules in one place**

| Rule | Source | What it looks like |
|---|---|---|
| Declare the XHTML namespace on `<urlset>` | Google Search Central | `<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">` |
| One `<url>` per language — 15 entries for a 15-language page | Google Search Central | Each `<url>` has its own `<loc>` plus the same 16 `xhtml:link` children |
| Every alternate version including itself, on every `<url>` | Google Search Central | 15 languages + `x-default` = 16 `<xhtml:link rel="alternate" hreflang="…" href="…"/>` |
| Order of the child elements doesn’t matter | Google Search Central | Keep them in the same order on every entry so a mistake is easy to spot |
| Child elements don’t count toward the sitemap URL limit | Google Search Central | — |
| `<urlset>`, `<url>` and `<loc>` are required; optional tags are `<lastmod>`, `<changefreq>`, `<priority>` | sitemaps.org protocol | Support for optional tags may vary among search engines |
| UTF-8, entity-escaped, all URLs from a single host; max 50,000 URLs and 50 MB per file | sitemaps.org protocol | Escape `&` as `&amp;` in the XML |

```
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:xhtml="http://www.w3.org/1999/xhtml">
  <url>
    <loc>https://www.example.com/showroom/en/</loc>
    <xhtml:link rel="alternate" hreflang="ko" href="https://www.example.com/showroom/ko/"/>
    <xhtml:link rel="alternate" hreflang="en" href="https://www.example.com/showroom/en/"/>
    <xhtml:link rel="alternate" hreflang="ja" href="https://www.example.com/showroom/ja/"/>
    <!-- the same 15 language lines + x-default on every one of the 15 <url> entries -->
    <xhtml:link rel="alternate" hreflang="x-default" href="https://www.example.com/showroom/en/"/>
    <lastmod>2026-12-25</lastmod>
  </url>
</urlset>
```

In short: the sitemap entry for `/showroom/en/` has a `<loc>` of `/showroom/en/`, and 16 `xhtml:link` children identical to those in the `<head>` of every page. The sitemap entry for `/showroom/ko/` has a `<loc>` of `/showroom/ko/` and the same 16 children. You write the block once in your template and let the 15 URLs repeat it. Our own [sitemap.xml](https://shortsevolve.com/sitemap.xml) carries `xhtml:link` alternates this way for the `/deals/` cluster and the root pages.

## 10 What a crawler sees — hreflang is not a language detector

It is tempting to think that a correct `hreflang` cluster makes a page “read as Korean” to every machine that opens it. It does not. Google says: “Google doesn’t use `hreflang` or the HTML `lang` attribute to detect the language of a page; instead, we use algorithms to determine the language.” Its language signal is the visible content: “Google uses the visible content of your page to determine its language. We don’t use any code-level language information such as `lang` attributes, or the URL.” The `hreflang` cluster is for Google Search’s choice of which version to show to a searcher — not a statement of what language this page is written in.

**Table 10. What reads what — a crawler’s eye view of a 15-language page**

| Reader | What it looks at | Does hreflang matter to it? | What to make sure of |
|---|---|---|---|
| **Google Search** | The `hreflang` cluster (HTML, HTTP header or sitemap), the visible content, the canonical and the sitemap | Yes — it uses `hreflang` to link search results to the correct language version of the page | A complete, reciprocal cluster; the visible page really is in that language |
| **Googlebot crawl** | The URL. It usually originates from the USA and sends HTTP requests without setting `Accept-Language` | No | Serve the same page to the crawler; don’t redirect by IP or browser language |
| **Google’s language detection** | The visible content of the page | No — Google says it doesn’t use `hreflang` or the `lang` attribute to detect language | One language per page, including navigation; avoid side-by-side translations |
| **JSON-LD reader** | `inLanguage` on `Article`<br>`WebPage`<br>`VideoObject` | No — a separate declaration in BCP 47 form (Section 11) | `inLanguage` matches the page’s own language; the headline and description are written in that language |
| **Any other reader that fetches the URL** (including an AI assistant) | The visible text of this URL, plus any structured data it chooses to parse | No — `hreflang` is a search-engine annotation, not a statement of what language the text is | The text itself, `<html lang="…">`, `dir="rtl"` for Arabic, and `inLanguage` in JSON-LD |

Three consequences follow. First, **translate the page properly.** Google notes that “localized versions of a page are only considered duplicates if the main content of the page remains untranslated” — so a real translation is not treated as duplicate content, while a translated template around English body text can be. Second, **give the page its own language attributes.** `<html lang="ar" dir="rtl">` on the Arabic page, `lang="ja"` on the Japanese page — they are not what Google uses to detect language, but they are what a screen reader and a browser use, and they tell any HTML reader what it is looking at. Third, **do not rely on the URL prefix.** `/de/` is a directory name; the cluster, the visible text and the JSON-LD are what say “this page is German”.

> **hreflang helps Search choose — the page has to do the rest.** A perfect 16-line cluster on a page whose body is still English is not a Korean page. Conversely, a real Korean page with a broken cluster is still readable as Korean — it just may not be the version Google shows. Do both: write the page in its language, then wire the cluster.

## 11 JSON-LD inLanguage — the page’s own statement of its language

Structured data carries the page’s language in its own field. schema.org defines `inLanguage` as “the language of the content or performance or used in an action. Please use one of the language codes from the IETF BCP 47 standard” — and lists `CreativeWork` (which `Article` and `VideoObject` inherit from) among the types that use it. That is a different code list from `hreflang`: `hreflang` is ISO 639-1 with an optional ISO 3166-1 Alpha 2 region, while `inLanguage` follows BCP 47 (RFC 5646). For the plain 15 codes — `ko`, `en`, `ja` … — the two look identical; they diverge when you add a region or script tag.

**Table 11. JSON-LD fields on a 15-language page — what to set and the rule behind it**

| JSON-LD field | Value on the English page (example) | Rule |
|---|---|---|
| `Article.inLanguage` | `"en"` | schema.org: one of the language codes from the IETF BCP 47 standard. Each of the 15 pages states its own language. |
| `Article.url` · `mainEntityOfPage` | `https://www.example.com/showroom/en/` | The page’s own URL — the same as its canonical and its own `hreflang` entry. |
| `Article.headline` · `description` | written in English | Written in the page’s language. Do not paste the English headline into the Korean page. |
| `Article.isPartOf` | `{"@id": "https://www.example.com/#website"}` | The same site entity across all 15 pages. |
| `publisher` · `author` | the same `Organization` `@id` on every page | One organization, not 15. The organization’s name and description do not need to be translated per page. |
| `VideoObject.inLanguage` | `"en"` · `"duration": "PT17S"` | The language of the film on this page; the subtitle file in each of the 15 languages accompanies the relevant page. |
| `FAQPage` · `BreadcrumbList` | questions and breadcrumb names in the page’s language | Markup text must match the visible text word for word — in every language version. |

```
{
  "@context": "https://schema.org",
  "@type": "Article",
  "inLanguage": "en",
  "url": "https://www.example.com/showroom/en/",
  "mainEntityOfPage": "https://www.example.com/showroom/en/",
  "headline": "…",
  "isPartOf": { "@id": "https://www.example.com/#website" },
  "publisher": { "@id": "https://www.example.com/#organization" },
  "video": { "@type": "VideoObject", "inLanguage": "en", "duration": "PT17S" }
}
```

Two habits keep the JSON-LD honest across 15 pages. First, generate the URL fields from one variable — the same value that fills the canonical, the `hreflang` entry and the sitemap `<loc>` — so a typo cannot exist in only one of the four places. Second, write the `headline`, `description` and FAQ answers in the page’s own language; copying the English structured data onto the other 14 pages makes the markup contradict the visible text, which is the opposite of what structured data is for.

And keep the 17.00-second film tied to the same cluster: each language page carries its own `VideoObject` with `inLanguage` set to that page’s language and the subtitle file written for that language. The film and the page then say the same thing in the same language, and the page, the canonical, the `hreflang` entry and the JSON-LD all point to one URL.

## 12 Seven mistakes that break a 15-language showroom

**Table 12. Seven mistakes — why each one breaks the cluster and the one-line fix**

| # | Mistake | Why it breaks the cluster | Fix |
|---|---|---|---|
| 1 | **Missing return links** — the Korean page names the German page, the German page does not name the Korean page. | Google: “If two pages don’t both point to each other, the tags will be ignored.” The pair is not processed. | Build the 16 lines from one template on all 15 pages. Open one pair per language and confirm each side names the other. |
| 2 | **Every language’s canonical points at the English URL** (or any other single language) — the copy-paste canonical. | Google: with `hreflang`, “specify a canonical page in the same language”. The 14 non-English pages tell Google that the English URL is their canonical. | A self-referencing canonical on each page: the Korean page’s canonical is the Korean URL. |
| 3 | **x-default missing** — or pointing at a selector page that auto-redirects by IP or browser language. | No fallback for visitors whose language matches none of the 15; and auto-redirects can stop Googlebot (which sends no `Accept-Language`) from seeing all the versions. | One `hreflang="x-default"` link to the real English page (200), identical on all 15 pages. |
| 4 | **Wrong codes** — `en-UK`, `es-419`, `be` for Belgium, `kr`<br>`jp`<br>`cn`, a region alone, or `en_US` with an underscore. | Google supports only ISO 639-1 language codes and ISO 3166-1 Alpha 2 region codes; reserved regions such as UK, EU and UN are ignored; `be` is Belarusian; a region alone is not valid. | Use the 15 codes in Table 5; add a region only in ISO 3166-1 Alpha 2 form (`en-GB`, `ko-KR`); use `zh-Hans`<br>`zh-Hant` for script. |
| 5 | **Self-listing omitted**, or the `hreflang` tags placed outside a well-formed `<head>`, or combined with `media` in one `<link>`. | Google: each version must list itself as well as all others; the `<link>` tags must be inside a well-formed `<head>`; don’t combine `hreflang` with other attributes such as `media`. | All 16 lines in the `<head>` — including the page’s own language — each on its own `<link rel="alternate" hreflang="…">`. |
| 6 | **Auto-redirect by IP or browser language**, or cookies switching the content instead of 15 URLs. | Google recommends different URLs for each language version rather than cookies or browser settings; auto-redirection can prevent users and search engines from viewing all versions; Googlebot usually crawls from the USA without `Accept-Language`. | 15 real URLs and a plain menu of 15 links. Never forward a visitor without their click. |
| 7 | **Partial translation** — only the menu and footer are translated, the main content stays English; or two languages side by side. | Google: localized versions are only considered duplicates if the main content remains untranslated; and Google advises “using a single language for content and navigation on each page, and by avoiding side-by-side translations”. | Translate the main content, including headings, tables, FAQ and structured data. One language per page. |

> A cluster with no next step is still a dead end
>
> Each of the 15 language pages should end with one text link a visitor can tap. Check your own domain for free, and let the 15-language AI chat & booking assistant take the first question in any of the 15 languages.
>
> The score is a reference simulation; the chatbot is US$7/mo (KRW 9,800) · US$59/yr (KRW 79,000) · $0 upfront, 24-hour try-first.

## 13 How to check your own cluster in six steps

#### 01. View the source of one page — and count

Open the English showroom page in view-source and count the `<link rel="alternate" hreflang="…">` lines. Expect 15 + `x-default` = 16. Every `href` must start with `https://`, and one of the 16 must be this page’s own URL.

#### 02. Open one of the URLs it names

Pick a different language — say Arabic — and open it. The same 16 lines must come back, including a link back to the English page. Then read the page: is the visible text actually in Arabic, with `lang="ar" dir="rtl"`?

#### 03. Check the canonical on each page

Each page’s `<link rel="canonical" href="…">` must be its own URL — never the English URL. Check the trailing slash and the case match the `hreflang` `href` and the sitemap `<loc>` character for character.

#### 04. Check x-default

One `hreflang="x-default"` line on every page, pointing at a real 200 page — the English showroom. It must not point at a script or a selector page that auto-redirects by IP or browser language.

#### 05. Check the codes

ko · en · ja · zh · es · fr · hi · de · ar · pt · it · th · id · vi · nl — ISO 639-1, with an optional region in ISO 3166-1 Alpha 2 uppercase (`en-GB`). No `en-UK`, no `es-419`, no region-only code, no underscore, no language name.

#### 06. Check sitemap.xml

`xmlns:xhtml` on `<urlset>`; a `<url>` entry for each of the 15 URLs; the same 16 `xhtml:link` children on every entry; the XML validates. Then submit the sitemap and refresh it when a language is added.

A second, faster look at the same domain is the free [AI Recommendation Report](https://shortsevolve.com/check/?lang=en) — a company name and a representative’s name, five axes out of 100, about a minute. Its “15-language coverage” axis is a reference simulation, not a live hreflang crawl; use the six steps above for the tag-by-tag check.

## 14 2026-12-25 published pricing · two free entry points · $0-upfront trials · the 15-language AI chat & booking assistant

Shorts Evolve publishes its build as four modules — **A** (video), **B** (five channels), **C** (15-language web showroom and GEO) and **D** (global marketplaces). Every module is priced for set-up and hand-over; there is no monthly retainer after handover. All amounts are as of **2026-12-25** and exclude 10% VAT (KRW 1,380 = US$1; the final amount is confirmed on the invoice).

**Table 13. Published module prices — the modules a 15-language showroom is built from (2026-12-25, VAT excluded, KRW 1,380 = US$1)**

| Module | What is included | KRW | USD |
|---|---|---|---|
| **A-1 Shorts ad video** | Two main films (22–25 s) + one 17.00-second service film | KRW 800,000 | US$580 |
| **C-2 · 15-language showroom** | 15-language auto-switching showroom (14 foreign languages × KRW 50,000) — one URL per language, reciprocal hreflang, self-referencing canonical, x-default English, sitemap alternates | KRW 700,000 | US$510 |
| **C full (C-1 to C-6)** | The whole 15-language showroom — includes the 63-second corporate master showreel, custom logo design and a 5-second 3D motion logo | KRW 1,400,000 | US$1,030 |
| **A·B·C·D complete ecosystem (All-in-One)** | A-3 + B five channels + C full + D five marketplaces | KRW 4,800,000 | US$3,520 |

**Table 14. Two free entry points · the $0-upfront trials · the 15-language AI chat & booking assistant**

| Entry | What it is | Price |
|---|---|---|
| **Free entry ①** | [AI Recommendation Report](https://shortsevolve.com/check/?lang=en) — a company name and a representative’s name, five axes out of 100, a reference simulation | Free |
| **Free entry ②** | [GEO digital card trial](https://shortsevolve.com/free/?tab=card&lang=en) in one language — the finished sample is at [/card/?lang=en](https://shortsevolve.com/card/?lang=en) | Free |
| **Card + Hub (self entry kit)** | 15-language digital card + 5-link hub — $0 upfront, try for 24 hours, then pay | KRW 20,000 · US$19 |
| **Starter · 24-hour trial (Deal 01)** | 15-language digital card + 5-link hub 1+1, done for you — $0 upfront, try for 24 hours, then pay | KRW 99,000 · US$75 |
| **72-hour C Showroom self kit** | 15-language AI web showroom self kit — one tenth of the KRW 1,400,000 list price; try for 72 hours, then pay | KRW 140,000 · US$103 |
| **15-language AI chat & booking assistant** | Answers in the visitor’s language, leads with empathy, asks three questions to take the booking or order, then emails both sides — a Korean summary with a suggested reply for the owner and a confirmation in the guest’s language. Voice input and read-aloud, 1:1 chat<br>WhatsApp<br>KakaoTalk hand-off. | US$7/mo (KRW 9,800) · US$59/yr (KRW 79,000) · $0 upfront, 24-hour try-first |

- **The 15 languages** — Korean (ko) · English (en) · Japanese (ja) · Chinese (zh) · Spanish (es) · French (fr) · Hindi (hi) · German (de) · Arabic (ar, right-to-left) · Portuguese (pt) · Italian (it) · Thai (th) · Indonesian (id) · Vietnamese (vi) · Dutch (nl).
- **$0 upfront, then pay** — none of the trials charges you to apply or for the trial period itself; you pay when you decide to keep it. During the 72-hour trial the original HTML download and code copy stay locked; on payment the full original HTML and the permanent link are handed over.
- **17.00-second film** — the 17.00-second service film is part of the paid A-1 module. Separately, a partner selected for entry through the [Evolve Gate partner programme](https://shortsevolve.com/deals/partner/) receives a separate production benefit — a 17–25 second dedicated sales video, offered on selection and not to every applicant. It is not a free video offered before selection.
- **Refund** — a cancellation before production starts is refunded in full. Deliverables are handed over after review and approval.
- **Official pages** — [official home](https://shortsevolve.com/) · [Evolve Gate (EN)](https://shortsevolve.com/deals/en/) · [24-hour trial (No. 1)](https://shortsevolve.com/deals/starter-1plus1/) · [72-hour trial (No. 2)](https://shortsevolve.com/deals/showroom-72h/) · [partner entry](https://shortsevolve.com/deals/partner/) · [4-colour cube price list](https://shortsevolve.com/cube/) · [global site](https://shortsevolve.com/global/) · [15-language AI chat & booking assistant](https://shortsevolve.com/chatbot/?lang=en).

Where the modules come from, and how they compare with the alternatives, is in [GEO Magazine Column 04](https://shortsevolve.com/magazine/shorts-ad-video-15-language-showroom-cost-2026.html) (Korean) and [Column 03](https://shortsevolve.com/magazine/how-ai-assistants-recommend-b2b-brands-clinics.html) (English). The preparation checklist before ordering a film is [Column 10](https://shortsevolve.com/magazine/shorts-ad-production-preparation-checklist-2026.html) (Korean). For clients who also sell on Amazon US, the entry checklist is [Column 09](https://shortsevolve.com/magazine/amazon-us-selling-w8ben-tax-interview-checklist-2026.html) (English); the year-1 upkeep of a U.S. LLC set up by a Korean business is [Column 06](https://shortsevolve.com/magazine/us-llc-year-1-maintenance-annual-report-2026.html) (Korean).

## 15 Frequently asked questions

#### Q. What should the hreflang tags on a 15-language showroom look like?

Each of the 15 language pages carries the same 16 link tags in its head: one <link rel="alternate" hreflang="…" href="…"> for each of the 15 languages plus x-default, with fully qualified https URLs. Every page includes a link to itself. If one page points to another and the other does not point back, Google says the tags will be ignored. The three supported methods — HTML, HTTP header and sitemap — are equivalent, so pick one to manage and keep the set identical on every page.

#### Q. Should all 15 languages point their canonical to the English page?

No. Each page declares itself as canonical with a self-referencing rel="canonical" link, and Google says that if you use hreflang elements you should specify a canonical page in the same language. Pointing every language at the English URL tells Google that the English URL is the canonical for all 15 pages — the opposite of the rule.

#### Q. What is x-default, and what should it be for a 15-language showroom?

x-default is a reserved hreflang value for visitors whose browser language matches none of the listed versions. For a showroom whose main language is English, point it at the English page with one extra link tag — hreflang="x-default" href="https://example.com/en/". It is not a redirect and not the canonical. Point it at a real page, not at a script that auto-redirects by IP address or browser language.

#### Q. Which language codes should I use — and which ones are wrong?

Use ISO 639-1 language codes: ko, en, ja, zh, es, fr, hi, de, ar, pt, it, th, id, vi, nl — optionally with an ISO 3166-1 Alpha 2 region such as en-US or ko-KR. A region alone is invalid (be is Belarusian, not Belgium), es-419 is not supported, and a reserved region such as UK, EU or UN is ignored (use en-GB). Script tags such as zh-Hans and zh-Hant use ISO 15924.

#### Q. Do I still need hreflang if each language already has its own URL?

Yes. Google recommends different URLs for each language version rather than cookies or browser settings, and says to use hreflang annotations so that search results link to the correct language version of a page. The URL prefix (/en/) is not used by Google to determine the target audience for the page — the hreflang annotations must say it explicitly.

#### Q. Does hreflang make AI assistants read a page in the right language?

No. Google says it does not use hreflang or the HTML lang attribute to detect a page’s language; it uses the visible content. hreflang helps Google Search choose which language version to show. What states a page’s language to any reader is the page’s own text, the lang attribute, dir="rtl" for Arabic, and inLanguage in JSON-LD (BCP 47).

## 16 What is not promised — the honest limits and official sources

- **A correct cluster is a hint, not a guarantee.** hreflang tells Google which pages are language versions of one another; it does not guarantee that a particular version is shown for a particular query. Google decides what to show, and the rules and documentation can change.
- **This article is general information.** Code examples use `example.com` and are illustrative. Test your own implementation with your own pages and an HTML validator before publishing.
- **Checked on 2026-12-25.** The Google Search Central pages cited were read on 2026-12-25; the “Tell Google about localized versions of your page” page carries a last-updated date of 2026-09-21 UTC and “Managing multi-regional and multilingual sites” 2026-12-07 UTC. Confirm the current text before you rely on a rule.
- **No affiliation or endorsement.** This article is published by Shorts Evolve, an independent studio. It is not affiliated with, or endorsed by, Google, sitemaps.org, schema.org, the IETF or any other body named here. Names and marks belong to their owners.
- **No guarantee of indexing, ranking or AI recommendation** from any search engine or AI service. Reading or following this guide does not make an engine show a page or name a business.
- **The AI Recommendation Report score is a reference simulation**, produced from the two fields entered — not a live crawl of search or AI results.
- **No fake reviews.** A review is published only after a customer’s production and delivery are complete and verified.
- **Prices exclude 10% VAT**; USD is converted at KRW 1,380 = US$1 and confirmed on the invoice; paid media is never included; there is no monthly retainer after handover. Time deals can close early.

### Official sources (checked 2026-12-25)

- [Google Search Central — Tell Google about localized versions of your page](https://developers.google.com/search/docs/specialty/international/localized-versions) (last updated 2026-09-21 UTC)
- [Google Search Central — Managing multi-regional and multilingual sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites) (last updated 2026-12-07 UTC)
- [Google Search Central — How to specify a canonical URL with rel="canonical" and other methods](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Google Search Central — Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) · [Sitemaps overview](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
- [sitemaps.org — Sitemaps XML format (protocol)](https://www.sitemaps.org/protocol.html)
- [schema.org — inLanguage](https://schema.org/inLanguage)
- [IETF RFC 5646 — Tags for Identifying Languages (BCP 47)](https://www.rfc-editor.org/rfc/rfc5646)
- [IETF RFC 6596 — The Canonical Link Relation](https://www.rfc-editor.org/rfc/rfc6596)
- [Library of Congress — ISO 639 Language Code List](https://www.loc.gov/standards/iso639-2/php/code_list.php) · [Unicode — ISO 15924 Script Codes](https://www.unicode.org/iso15924/iso15924-codes.html) · ISO 3166-1 Alpha 2 country codes (as referenced from Google’s localized-versions page)

## 17 Summary — the cluster in one paragraph

**15 URLs, one per language · 16 identical `hreflang` lines on every page (the 15 languages plus `x-default` to English) · fully qualified URLs · every page lists itself · return links on every pair · a self-referencing `canonical` on each page in the same language · `x-default` pointing at a real English page · the same 16 alternates as `xhtml:link` in `sitemap.xml` · no auto-redirects · one language per page · `inLanguage` in JSON-LD.** That is what makes 15 language versions “call each other” — and what Google’s documentation allows a search engine to use. Anything less is 15 separate pages that happen to share a design.

Start with the free [AI Recommendation Report](https://shortsevolve.com/check/?lang=en) — a company name and a representative’s name, about a minute, five axes scored out of 100 (a reference simulation). Then read [Column 03](https://shortsevolve.com/magazine/how-ai-assistants-recommend-b2b-brands-clinics.html) for the five axes and how each language page is built, [Column 02](https://shortsevolve.com/magazine/ai-crawler-robots-llms-txt-guide.html) (Korean) for `robots.txt` and `llms.txt`, [Column 11](https://shortsevolve.com/magazine/accounting-tax-law-firms-ai-recommendation-showroom-2026.html) for the 15-language professional-services showroom, [Column 07](https://shortsevolve.com/magazine/how-long-should-a-shorts-ad-be-17-second-structure.html) for the 17.00-second film, and [the 15-language AI chat & booking assistant](https://shortsevolve.com/chatbot/?lang=en) for the other half of the 15 languages — answering the visitor.

---

**Written and reviewed by** the Shorts Evolve production team · **Last updated** 2026-12-25

Based on Google Search Central (Tell Google about localized versions of your page; Managing multi-regional and multilingual sites; How to specify a canonical URL), sitemaps.org, schema.org inLanguage, IETF BCP 47 (RFC 5646) and RFC 6596, checked on 2026-12-25 (linked in Section 16). This article is general information and is not affiliated with or endorsed by Google, sitemaps.org, schema.org, the IETF or any standards body named. Prices and terms are the published Shorts Evolve catalogue as of 2026-12-25 and exclude 10% VAT unless stated. Nothing here guarantees indexing, ranking or recommendation.

---

**Official pages**
- GEO Magazine 13 (English original): https://shortsevolve.com/magazine/15-language-showroom-hreflang-canonical-x-default-2026.html
- GEO Magazine index: https://shortsevolve.com/magazine/
- AI Recommendation Report (free, English): https://shortsevolve.com/check/?lang=en
- Free GEO digital card trial: https://shortsevolve.com/free/?tab=card&lang=en
- Evolve Gate — 15-language showroom (English): https://shortsevolve.com/deals/en/
- 15-language AI chat & booking assistant: https://shortsevolve.com/chatbot/?lang=en
- 72-hour C showroom self kit: https://shortsevolve.com/deals/showroom-72h/ · 24-hour trial: https://shortsevolve.com/deals/starter-1plus1/
- Global English site: https://shortsevolve.com/global/ · Official home: https://shortsevolve.com/

※ Prices and terms are the published Shorts Evolve catalogue as of 2026-12-25 and exclude 10% VAT unless stated. This article is general information, does not guarantee indexing, ranking or recommendation from any search engine or AI service, and is not affiliated with or endorsed by Google, sitemaps.org, schema.org or the IETF.

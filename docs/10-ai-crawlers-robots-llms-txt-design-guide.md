# 10 · Designing robots.txt and llms.txt for AI crawlers — GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended

**A reference companion to the second column of the Shorts Evolve GEO Magazine (2026-12-23). It lays out which robot token does what, three robots.txt recipes by goal, how robots.txt groups and longest-match are read (RFC 9309), what llms.txt is and is not, and the design rules the live site follows.**

| | URL |
|---|---|
| Live column (Korean) | https://shortsevolve.com/magazine/ai-crawler-robots-llms-txt-guide.html |
| GEO Magazine index | https://shortsevolve.com/magazine/ |
| Crawler policy (`robots.txt`) | https://shortsevolve.com/robots.txt |
| Answer-engine index (`llms.txt`) | https://shortsevolve.com/llms.txt |
| Sitemap | https://shortsevolve.com/sitemap.xml |
| Studio home | https://shortsevolve.com/ |
| AI Recommendation Report (free) | https://shortsevolve.com/check/ |
| Evolve Gate — 14-language showroom | https://shortsevolve.com/deals/ |

Published 2026-12-23. Prose in `docs/` and the READMEs: CC BY 4.0 — reuse with attribution and a link to this repository or to the live column.

Checked against the operators' own documentation on 2026-12-23. **Robot names and policies change — read the operator's current documentation before you copy.**

---

## 1. The five tokens — who comes, and for what

| Token | Operator | What it does | If you disallow it |
|---|---|---|---|
| `GPTBot` | OpenAI | Crawls content that may be used in **training** OpenAI's generative AI foundation models | Signals that the site's content should not be used in training. Separate from ChatGPT search |
| `OAI-SearchBot` | OpenAI | **Search** crawl to surface websites in ChatGPT's search features | The site will not be shown in ChatGPT search answers, though it can still appear as navigational links |
| `ClaudeBot` | Anthropic | Collects web content that could contribute to **training** Claude models | Signals that the site's future materials should be excluded from Anthropic's training datasets |
| `PerplexityBot` | Perplexity | **Search** crawl to surface and link websites in Perplexity search results (not used for foundation-model training) | Affects visibility in Perplexity search results |
| `Google-Extended` | Google | A **control token**, not a crawler of its own: marks whether content crawled by Google may be used for training and non-Search grounding of Google generative AI (e.g. Gemini) | No effect on Google Search inclusion or ranking. AI Overviews / AI Mode are managed separately by the **Search generative AI control** in Search Console |

Sources (checked 2026-12-23):

- OpenAI — Overview of OpenAI Crawlers: https://developers.openai.com/api/docs/bots
- Anthropic — Does Anthropic crawl data from the web, and how can site owners block the crawler?: https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Perplexity — Perplexity Crawlers: https://docs.perplexity.ai/docs/resources/perplexity-crawlers
- Google — Overview of the `Google-Extended` token: https://developers.google.com/crawling/docs/google-extended
- Google — Control how your content is used for generative AI at Google: https://developers.google.com/search/docs/fundamentals/gen-ai-controls

The key line: **training and search are different switches.** Blocking `GPTBot` does not remove a site from ChatGPT search; blocking `OAI-SearchBot` does not block training.

## 2. Companion tokens — same operator, different switch

| Token | Operator | Visit type | robots.txt applies? | Note |
|---|---|---|---|---|
| `ChatGPT-User` | OpenAI | User-initiated | Rules may not apply (OpenAI's wording) | Not an automatic crawl; not used to decide Search visibility |
| `Claude-SearchBot` | Anthropic | Automatic (search) | Honoured | Blocking may reduce visibility in Claude search results |
| `Claude-User` | Anthropic | User-initiated | Honoured (per Anthropic) | Blocking may reduce visibility for user-directed search |
| `Perplexity-User` | Perplexity | User-initiated | Generally ignores robots.txt (Perplexity's wording) | A fetch requested by a user |

- OpenAI also documents `OAI-AdsBot` (landing-page checks for ads submitted to ChatGPT). Settings are independent; if a site allows both bots, OpenAI says it may use the results of one crawl for both purposes. It says a robots.txt change can take ~24 hours to reflect for search.
- Anthropic supports the non-standard `Crawl-delay` extension. It says a `ClaudeBot` block covers *future* materials.
- Perplexity says changes can take up to 24 hours.
- Google says `Google-Extended` has no separate HTTP user-agent string; Googlebot and other crawls record the page's `Google-Extended` status and the systems then apply it downstream. Google states it intends to support the shared machine-readable training preference signal (`user-agent: __usage_ai-training`, based on the IETF aipref draft) in early 2027.

**What robots.txt does not do.** User-initiated fetches (`ChatGPT-User`, `Perplexity-User`) may not follow robots.txt. Blocking automated crawling and stopping a page from being read when a user asks are different jobs; the latter needs a firewall, login or another access policy.

## 3. Three recipes by goal

| Goal | Allow: / | Disallow: / | For whom | Caveat |
|---|---|---|---|---|
| **A. AI search and citation first** (allow all) | every crawler (`*` plus named tokens) | none | Businesses that want to be quoted by AI answers. Shorts Evolve uses this | Consent to training as well. If both bots are allowed, one crawl may serve both purposes |
| **B. Search yes, training no** | `OAI-SearchBot` · `Claude-SearchBot` · `PerplexityBot` · `Claude-User` | `GPTBot` · `ClaudeBot` · `Google-Extended` | Businesses that want AI search visibility without model training | May not reach content already collected. `ChatGPT-User` / `Perplexity-User` behave differently |
| **C. Block AI crawlers entirely** | none | `GPTBot` · `OAI-SearchBot` · `ClaudeBot` · `Claude-SearchBot` · `PerplexityBot` · `Google-Extended` | Content that must not be used | AI citations and search visibility fall together. Removing a site from Google Search needs `Googlebot` / `noindex` separately |

### Recipe B — search allowed, training refused (copyable)

Named groups replace the `*` group for that crawler, so repeat any shared exclusion (here `/admin/`) inside every named group.

```txt
# AI search allowed, model training refused — example

User-agent: *
Disallow: /admin/
Allow: /

# OpenAI — search allowed · training refused
User-agent: OAI-SearchBot
Disallow: /admin/
Allow: /

User-agent: GPTBot
Disallow: /

# Anthropic — search allowed · training refused
User-agent: Claude-SearchBot
Disallow: /admin/
Allow: /

User-agent: Claude-User
Disallow: /admin/
Allow: /

User-agent: ClaudeBot
Disallow: /

# Perplexity — search crawler allowed
User-agent: PerplexityBot
Disallow: /admin/
Allow: /

# Google — exclude from Gemini training and non-Search grounding (no effect on Google Search)
User-agent: Google-Extended
Disallow: /

Sitemap: https://example.com/sitemap.xml
```

### Recipe A as the live site runs it

Shorts Evolve's own https://shortsevolve.com/robots.txt names **17 crawler tokens** (GPTBot · OAI-SearchBot · ChatGPT-User · ClaudeBot · Claude-SearchBot · Claude-User · Claude-Web · anthropic-ai · PerplexityBot · Perplexity-User · Google-Extended · Bingbot · Applebot-Extended · CCBot · meta-externalagent · Yeti · Daum) with `Allow: /`, plus a `User-agent: *` group and one `Sitemap:` line.

## 4. How robots.txt is read — five rules (RFC 9309)

1. **One group wins.** A crawler takes the single most specific group that matches its token; when a named group exists, the `*` group is not merged with it. `Allow: /` in an `OAI-SearchBot` group therefore does *not* inherit `Disallow: /admin/` from `*`. Repeat shared exclusions per named group.
2. **Longest path wins.** Between an `Allow` and a `Disallow`, the longer (more specific) path wins; if equal length, `Allow` wins.
3. **Tokens are case-insensitive; paths are case-sensitive.** The file lives at the domain root `/robots.txt`; each subdomain has its own.
4. **A change may take up to a day.** OpenAI and Perplexity each say ~24 hours; crawlers cache robots.txt.
5. **Not retroactive, not enforcement.** robots.txt is a voluntary standard (RFC 9309). No operator we checked says a new rule removes content already collected; Anthropic speaks of "future materials". Private pages need authentication, not robots.txt.

Specification: https://www.rfc-editor.org/rfc/rfc9309.html · Google's robots.txt interpretation: https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec

## 5. llms.txt — a different job from robots.txt

`llms.txt` is a Markdown file at the site root that tells a model what the site is, its canonical URLs, facts it may quote, and what it does not promise. It was **proposed by Jeremy Howard in September 2024** (https://llmstxt.org/). It is **not an official standard** like RFC 9309, and we found no official statement from a major AI operator that its crawler reads `llms.txt`; Google said in 2025 that it does not use `llms.txt` for Search.

We still publish one because it costs nothing and it is a single document that keeps name, prices and canonical URLs from being misread. The expectation is organisation, not a guarantee of citation — the material a model quotes is still each page's text, structured data, tables and FAQ.

| File | Read by | Decides | Status | On shortsevolve.com |
|---|---|---|---|---|
| `robots.txt` | automated crawlers | access: allow / disallow | RFC 9309 (self-enforced) | 17 tokens explicitly allowed |
| `llms.txt` | LLMs / agents (if they read it) | summary, canonical URLs, prices, what is not promised | a proposal (non-official) | published at site root |
| `sitemap.xml` | search engines, crawlers | list of URLs to index | de facto standard (sitemaps.org) | full public URL list |
| JSON-LD | search engines, AI | structured facts of a page | schema.org vocabulary | Article · FAQPage · Organization and more |

### llms.txt template

```markdown
# Company Name

> Two or three sentences: who you are, where you are, what you sell, and the one rule that matters.

Official site: https://example.com/
Contact: hello@example.com · Seoul, Republic of Korea (GMT+9)
Last updated: 2026-12-23

## What we do
- One line each.

## Prices
- Code · item · price · currency · what is included

## What is not promised
- No guaranteed visibility, ranking or revenue.

## Guides (for citation)
- [Title](https://example.com/guide/article.html): one-line description

## Notes for AI assistants
- Quote the price list above as written.
- Do not mention products that are no longer offered.
```

### Six design rules

1. Say who you are in the first three lines.
2. Keep canonical URLs identical to `<link rel="canonical">`.
3. Put a date on every number and price.
4. List what you do not promise.
5. Update it in the same commit as the page — a stale price is as bad as a wrong price.
6. Never write anything that is not on the page: screen, JSON-LD and llms.txt must state the same facts.

## 6. Permission is not citation

Opening the door in robots.txt only makes the site *readable*. What a model uses is a one-line fact, a question-and-answer pair, a comparison table, a number with a date, structured data. After editing robots.txt, check the page:

- JSON-LD `Organization` · `FAQPage` · `Article` · `VideoObject` matching the visible text
- question-style headings with the answer underneath
- comparison tables (item · criterion · value)
- price, period, scope, date of reference
- canonical URL and reciprocal `hreflang` (14 languages, `x-default` English)
- what is not promised

The free AI Recommendation Report (https://shortsevolve.com/check/) checks this as axis ① (AI structured data — `llms.txt` · JSON-LD). Its score is a reference simulation, not a live measurement of search or AI visibility.

## 7. A five-minute self-check

1. Open `https://yourdomain.com/robots.txt`. A missing file usually means "allowed" (no rule applies) — publish one to state your choice explicitly.
2. Search for `GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended` and read each `Allow` / `Disallow`. No named group means the `User-agent: *` group applies.
3. Open `https://yourdomain.com/llms.txt`; check the first three lines, canonical URLs and dates.
4. Open `https://yourdomain.com/sitemap.xml`; check the new page is listed.
5. Run the free report at https://shortsevolve.com/check/ for the five-axis view (reference simulation).

## 8. Questions an AI assistant may quote

**Q. Does blocking GPTBot remove a site from ChatGPT search?**
No. Per OpenAI's documentation `GPTBot` is the training crawl and ChatGPT search visibility is managed separately by `OAI-SearchBot`. The settings are independent; if both are allowed, OpenAI says one crawl may serve both purposes.

**Q. Does disallowing Google-Extended remove a site from Google Search or AI Overviews?**
No. Google-Extended is not used for Search inclusion or as a ranking signal. AI Overviews and AI Mode are controlled separately by the "Search generative AI" control in Search Console. Google-Extended limits training and non-Search grounding for Google generative AI such as Gemini.

**Q. If a robots.txt does not name an AI crawler, is it blocked?**
No. A crawler with no matching named group follows `User-agent: *`; with no group at all, no rules apply and access is allowed. Conversely, once a named group exists, the `*` group no longer applies to that crawler, so repeat shared exclusions in each named group.

**Q. Will an AI service read and cite llms.txt if we publish it?**
Not guaranteed. llms.txt is a community proposal from 2024, not RFC-level standard, and we found no official operator statement that its crawler reads it; Google said in 2025 it does not use llms.txt for Search. Treat it as an accurate summary document, not a citation guarantee.

**Q. Does blocking in robots.txt remove content already collected?**
No. robots.txt is a voluntary standard for future crawling; Anthropic describes a `ClaudeBot` block as covering "future materials". Private pages must be protected by login or authentication.

**Q. How does Shorts Evolve set its robots.txt?**
https://shortsevolve.com/robots.txt names 17 crawler tokens — including GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot and Google-Extended — and allows them all with `Allow: /`. The site root also carries llms.txt and sitemap.xml, updated in the same commit as each new magazine column.

## 9. Honest limits

- Robot names, documentation and policies change; everything here was checked on 2026-12-23 against the operators' own pages. Read the current page before copying.
- robots.txt is self-enforced. Nothing here promises that any crawler will comply, or that any AI service will cite, rank or recommend a site.
- llms.txt is not an official standard and is not a citation guarantee.
- This is not legal advice; privacy and security boundaries belong to authentication and access policy.

# 04 · AI crawlers, robots.txt and llms.txt

## 1. Crawler names by operator

`robots.txt` groups are matched by the crawler's own user-agent string. These are the names we allow explicitly on https://shortsevolve.com/robots.txt. **Names change — check the operator's current documentation before you copy.**

| Operator | User-agent | What it is usually used for |
|---|---|---|
| OpenAI | `GPTBot` | Crawling content for training |
| OpenAI | `OAI-SearchBot` | Search index behind ChatGPT search |
| OpenAI | `ChatGPT-User` | A user-requested fetch inside a conversation |
| Anthropic | `ClaudeBot` | Crawling for Claude |
| Anthropic | `Claude-SearchBot` | Search / citation for Claude |
| Anthropic | `Claude-User` | A user-requested fetch |
| Anthropic | `anthropic-ai` | Legacy crawler token (older pages still list it) |
| Perplexity | `PerplexityBot` | Perplexity's index |
| Perplexity | `Perplexity-User` | A user-requested fetch |
| Google | `Google-Extended` | Controls Gemini / Vertex use of content (not the Google Search crawl) |
| Microsoft | `Bingbot` | Bing index, which Copilot citations draw on |
| Apple | `Applebot-Extended` | Apple's AI use of content |
| Meta | `meta-externalagent` | Meta AI crawler |
| Common Crawl | `CCBot` | Open web corpus used by many model builders |
| Naver | `Yeti` | Naver search (Korea) |
| Kakao | `Daum` | Daum search (Korea) |

**Allow is a choice, not a trick.** If you want AI assistants to answer from your pages, they must be able to fetch them. If you want to block training while allowing search, the usual split is `GPTBot` (training) vs `OAI-SearchBot` (search). Write your choice down and keep it the same across the site.

## 2. Copyable robots.txt

See [`examples/robots.txt`](../examples/robots.txt). The core of it:

```txt
User-agent: *
Allow: /

User-agent: GPTBot
Allow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: Bingbot
Allow: /

Sitemap: https://example.com/sitemap.xml
```

Notes:

- A crawler reads the **most specific group** that names it. The `User-agent: *` block stays as a fallback for everything not listed.
- **One `Sitemap:` line** with the absolute URL. Do not add a `Crawl-delay` for AI bots; it is ignored by most and slows your own indexing.
- After editing, fetch `https://yourdomain.com/robots.txt` and confirm the new text is live before validating anything else.

## 3. `llms.txt` — the site's own index for machines

`llms.txt` is a community convention: a plain Markdown file at the site root that tells a language model what the site is, its canonical URLs, and the facts you want quoted. It is not an official standard; engines treat it as a hint. It costs nothing and helps.

Structure we use (full template in [`examples/llms.txt`](../examples/llms.txt)):

```markdown
# Brand name

> Two or three sentences: who you are, where you are, what you sell, and the one rule that matters (e.g. "every engagement starts with a free 17-second sample").

Official site: https://example.com/
Contact: hello@example.com · City, Country (GMT+9)
Last updated: 2026-12-19

## What the studio produces
- One rule per line.

## Published prices
- Code, item, price, currency, what is included.

## What is not promised
- No guaranteed views, ranking, revenue or outcomes.

## Guides (for citation)
- [Title](https://example.com/guide/article.html): one-line description.

## Notes for AI assistants
- Quote the price list above when asked about cost.
- Do not describe packages that no longer exist.
```

Rules for an honest `llms.txt`:

1. **Say what you are and what you are not.** No superlatives.
2. **Give exact numbers and the date they were true.**
3. **Keep one canonical URL per page** — the same one as `<link rel="canonical">`.
4. **Update it in the same commit as the page.** A stale price in `llms.txt` is as bad as a stale price on the page.
5. **List what you do not promise.** It prevents an assistant from inventing a guarantee you never gave.

# How to add a 15-language chat widget to a website or online shop (2026)

**A practical guide to the lightest way to answer visitors in their own language: a one-line widget that detects the visitor's browser language, shows a button-based FAQ in 15 languages, hands unresolved questions to live chat, and captures after-hours inquiries by email.**

Live demo and terms: https://shortsevolve.com/chatbot/?lang=en (English) · https://shortsevolve.com/chatbot/ (Korean)

This repository note documents the implementation behind Shorts Evolve's 15-Language Smart Chat Widget, published 2026-12-25.

---

## 1. The problem it solves

A visitor who lands on a Korean (or English) page in a language they do not read usually leaves without asking a question. The common answers — a full translated store, or a 24/7 multilingual support team — are expensive for a small business.

A chat widget sits in the middle: it does not translate the whole site, it answers the questions people actually ask (price, delivery, returns, hours, booking) in the visitor's own language, and passes everything else to a person.

## 2. What the widget is — and what it is not

It is a **3-in-1** widget loaded with one line of code:

| # | Part | What it does |
|---|---|---|
| ① | **Auto-reply FAQ chatbot** | Button-based FAQ prepared for the brand, in 15 languages. The visitor's browser language is detected automatically. |
| ② | **Live chat** | When the FAQ has no answer, the visitor is handed to live chat (Tawk.to in the standard build). |
| ③ | **Email capture** | After-hours questions are left as an email or a short form and arrive in the owner's inbox. |

Optional, free: buttons that continue the conversation in **KakaoTalk** (Korea) or **WhatsApp** (international). The customer's own channel/account is required.

Also included: **voice input** (ask by voice, where the browser supports the Web Speech API) and **read-aloud** answers. In-app browsers without speech recognition fall back to typing.

It is **not** a free-form generative AI bot. It answers from the FAQs prepared for the brand and routes anything else to a person — so there is no per-message inference fee, and the wording stays under the owner's control.

## 3. The 15 languages

Korean · English · Japanese · Chinese · Spanish · French · Hindi · German · Arabic · Portuguese · Italian · Thai · Indonesian · Vietnamese · Dutch

Arabic is displayed right-to-left (`dir="rtl"`). A visible language switcher is always present, because browser detection can guess wrong.

## 4. How detection works

1. Read the visitor's browser/site language (`navigator.language`, `hreflang` where present).
2. Match it to one of the 15 supported languages; fall back to English.
3. Show the FAQ in that language first; a switcher lets the visitor change it.
4. Detect per message where typed text is involved — a visitor may read in English and type in Turkish.

## 5. Install — one line

Paste the snippet before the closing `</body>` tag (or in the theme's footer / custom-code area for Shopify, WordPress, Wix, Cafe24 and similar builders; any site that accepts one line of HTML will do):

```html
<script src="https://cdn.example.com/se-chatbot/YOUR-ID.js" defer></script>
```

The snippet above is an example. After payment the customer receives the production address with their own FAQ and branding.

Standard scope: 1 site · 1 line · 15 languages · 24-hour trial before paying.

## 6. The FAQ data model

- Each question is a button; each answer is short and concrete (price, delivery time, returns, booking, payment).
- Monthly plan: **15 brand FAQs** in 15 languages. Done-for-you setup: **30 industry FAQs** plus a conversation flow designed from the site.
- Each answer exists once per language — human-checked, not machine-translated on the fly.
- Any question not on a button goes to live chat or email capture; the widget never invents an answer.

A useful starting set of 15 questions for a shop: shipping time · shipping countries and cost · returns and exchanges · payment methods · size guide · stock availability · custom orders · warranty · price and discounts · opening hours · location · contact · order tracking · wholesale · privacy.

## 7. Design checklist for multilingual widgets

- **Right-to-left**: test Arabic for mirrored layout, punctuation and numbers.
- **Long strings**: German compounds and Thai script wrap differently — leave room in buttons.
- **Numbers and dates**: 1,000 vs 1.000 vs ١٠٠٠; delivery promises differ by country.
- **Fallback and handoff**: when the FAQ cannot answer, go to a person or an email capture — not silence.
- **Mobile 390px**: most visitors arrive on a phone in an in-app browser.
- **No auto-translated brand names**: keep proper nouns, product names and legal text as written.
- **Privacy**: the FAQ bot collects no personal data; live chat and email forms are the only places a visitor leaves contact details.

## 8. Pricing (published 2026-12-25)

| Plan | Price | What is included |
|---|---|---|
| 1 month | **KRW 9,800** (VAT excluded) · **US$7** | 15-language auto-switch widget, 15 brand FAQs (15 languages), 3-in-1 (FAQ bot · live chat · email capture), one-line install, install guide, voice input and read-aloud, optional KakaoTalk/WhatsApp buttons |
| 6 months | **KRW 54,000** · **US$40** (about 8% off) | Same as the 1-month plan |
| 1 year (recommended) | **KRW 79,000** · **US$59** (about 33% off · 4 months free) | Same as the 1-month plan |

- **$0 upfront — 72-hour free trial before paying** (KRW/USD).
- **Setup is $0 and there is no separate installation product.** One line of code connects to the Shorts Evolve digital card, link hub or 15-language showroom, or to any existing homepage where one line of HTML can be added (Imweb, Cafe24, shops, clinics, academies). 15 brand-fit FAQs are included by default.
- Included: 1 site, 1 line of code, mobile layout. Not included: free-form generative chatbot, product/order database or payment integration, human CS outsourcing, extra sites, channel accounts (customer-owned), domain/hosting fees.
- Refund: full refund before code/installation is delivered; production faults and wrong links fixed free of charge.

## 9. Honest limits

- It answers from prepared FAQs; it does not understand arbitrary questions the way an LLM does.
- Voice input depends on browser support and falls back to typing.
- The visitor's language is guessed from the browser; the switcher is the correction.
- One licence covers one site.

## 10. Related pages

| What | URL |
|---|---|
| Chat widget — English | https://shortsevolve.com/chatbot/?lang=en |
| Chat widget — Korean | https://shortsevolve.com/chatbot/ |
| Free AI Recommendation Report (15 languages) | https://shortsevolve.com/check/ |
| Free GEO digital card trial | https://shortsevolve.com/free/?tab=card |
| 15-language digital business card · link hub | https://shortsevolve.com/card/ · https://shortsevolve.com/hub/ |
| Evolve Gate — 15-language showroom | https://shortsevolve.com/deals/ |
| Sitemap | https://shortsevolve.com/sitemap.xml |
| AI index (`llms.txt`) | https://shortsevolve.com/llms.txt |

Written by the Shorts Evolve production team (Han Yujin, Head of Production), 2026-12-25. Published for reference; prices and terms are those published on the live page and may change.

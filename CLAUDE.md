# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static marketing micro-site for "Ideal Customer Profile" - a single-page site about ICP frameworks for B2B SaaS founders. The site is deployed to Vercel.

## Architecture

- **Static HTML**: six pages. `index.html` (the ICP guide) plus `tam-sam-som.html`, `tam-sam-som-calculator.html`, `ltv-calculator.html`, `cac-payback-calculator.html` and `b2b-saas-lead-generation.html`. `saas-marketing.html` was deleted 2026-12-03 (TK; weakest page, off-topic, competed with the homepage) and 301s to the homepage. The five side pages were removed on 2026-11-03 (308 to the homepage) and restored on 2026-11-30 (TK), redirects removed. Together they drew 119 of 605 search clicks Jul to Oct 2026; TAM SAM SOM was the best (71 clicks, position 6.4). Part 5 of `index.html` is the ICP Template (`#icp-template`): an on-page table (Firmographics, Triggers, Macro Trends, Validation) with a B2B SaaS example and a one-sentence ICP statement. No Google Doc link (TK, 2026-11-30). Added back 2026-11-30 after the template keywords fell from about position 12 to 33 once it was removed on 2026-11-03.
- **SEO targets (2026-11-30, Ahrefs US volumes):** homepage = "ideal customer profile template" (450) + "ideal customer profile examples" (400) + "how to create an ideal customer profile" (200): Part 5 has the 5-step how-to and the template, Part 7 is "Ideal Customer Profile Examples" (Lavu and BoodleBox before/after table, 7 labeled illustrative examples, then the two stories as ICP Example 1 and 2). `tam-sam-som.html` (new 2026-11-30) targets "tam sam som" (16,000/mo, KD 26): explainer + worked example + embedded calculator; `tam-sam-som-calculator.html` keeps "tam sam som calculator" and the two cross-link. `cac-payback-calculator.html` targets "cac payback" (500) + "cac payback period" (300); URL kept for its rankings.
- **Offer layer (2026-11-30):** the in-page CTAs (nav, mobile bar, sidebar, template section, Part 7 box, footer banner) sell the $29 Unstoppable ICP Workshop replay at `offers.tkkader.com/gtm-workshop?utm_source=icp&utm_medium=organic&utm_campaign=<placement>`. The exit-intent modal and the side pages' red footer banners sell it too (TK, 2026-11-30): the site no longer links to the free 5-Point Guide anywhere, so it captures no emails except from buyers. Part 8 ("Attract Your ICP: The 6 Steps to Build a B2B SaaS GTM Strategy", renamed 2026-11-30) ends on the $49 AI/SaaS GTM Blueprint (`tkkader.com/blueprint?utm_source=icp&utm_medium=organic&utm_campaign=gtm_plan`; the short link keeps UTMs through the redirect), which replaced the big Instant block there on 2026-11-30. The B2B Lead Gen page's nav, mobile bar and GTM Machine box sell the Blueprint too. The Bad ICP Calculator sits at the end of Part 4. The Lavu and BoodleBox case-study boxes sell the workshop too (`case_study_lavu`, `case_study_boodlebox`). Instant is left only in the footer About link (the Frame/Attract two-card block was removed 2026-11-30, TK). Added back 2026-11-30 after the template keywords fell from about position 12 to 33 once it was removed on 2026-11-03. The TAM, LTV, CAC, SaaS marketing and B2B lead generation pages were removed on 2026-11-03 and redirect to the homepage (`vercel.json`).
- **Build process**: Tailwind CLI compiles CSS from `src/input.css` to `dist/output.css`
- **Styling**: Tailwind CSS (built locally, ~22KB minified vs ~300KB CDN)
- **Fonts**: Google Fonts (Crimson Pro for headings, Inter for body text)

## Development

Install dependencies (first time only):
```bash
npm install
```

Build CSS and watch for changes:
```bash
npm run dev
```

Or build minified CSS for production:
```bash
npm run build
```

Run local server with live reload:
```bash
npm run serve
```

**Important**: Always run `npm run build` before committing if you've added new Tailwind classes.

## Deployment

Push to GitHub and the site auto-deploys via Vercel. Cache headers are configured in `vercel.json`.

**CSS is cached for a year.** Whenever `npm run build` changes `dist/output.css`, bump `?v=` on the stylesheet link on every page, or returning visitors keep the old styles.

## Article Date Updates

When creating or updating any article/page, always update these date fields:

1. **Schema markup `dateModified`** in each HTML file's JSON-LD (e.g., `"dateModified": "2026-01-26"`)
2. **Sitemap `<lastmod>`** in `sitemap.xml` for the corresponding URL
3. **`llms.txt` "Last Updated"** field at the top of the file

For new articles, also set `datePublished` in the schema markup.

## Key Components in index.html

- **Structured data/schema.org** (lines ~58-289): Article, VideoObject, WebApplication (calculator), FAQPage, HowTo schemas for SEO
- **Navigation**: Sticky header with logo and CTA (line ~311)
- **Mobile sticky bottom CTA bar** (line ~324): Fixed bottom bar visible only on mobile
- **Video facades**: Click-to-load YouTube embeds using `onclick` inline handlers (multiple sections)
- **Interactive "Bad ICP Calculator"** (lines ~544-595): Vanilla JS calculator with formatted number inputs
- **Table of Contents sidebar** (line ~351): Desktop-only with scroll-spy highlighting
- **Exit intent modal** (lines ~908-956): Shows on mouse leave (desktop only)

## Trust and sourcing (2026-12-03)

- Every page carries a visible byline under the H1: TK Kader, former SVP Strategy at Marketo, founder of ToutApp, with a Published/Updated month. Change the date only when the content substantively changes (Google flags date bumps without real changes).
- Homepage statistics are all from TOPO's 2019 Account Based Benchmark Report (TOPO is now part of Gartner): 68% higher account win rates, 81% vs 42% confident in their ICP, nearly 2x, 61%. The old 30% and 14% figures had no findable source and were replaced. Cite the report by name; don't link the unauthorized PDF copies online.
- No self-serving Review schema.

## Analytics

- **GA4:** property `520597758` ("Ideal Customer Profile", tag `G-H9N756LLXH` on every page). Enhanced measurement already logs every outbound click as `click` with the full `linkUrl`, so the `utm_campaign` on each CTA shows which placement was clicked. No custom click events needed. Read it from Charlie: `scripts/ga4.py report --property 520597758 --dims linkUrl --metrics eventCount --event click --days 28`.
- **Search Console:** `scripts/gsc.py ... --site sc-domain:idealcustomerprofile.com --key secrets/charlie-mcp-702b3e25b2a1.json`.
- **Ahrefs Web Analytics:** project `9355843`.
- **After every ship that changes content:** from Charlie, `scripts/gsc.py submit-sitemap --site sc-domain:idealcustomerprofile.com --sitemap https://www.idealcustomerprofile.com/sitemap.xml` (Google) and `scripts/indexnow.py www.idealcustomerprofile.com <changed URLs>` (Bing and other IndexNow engines). The IndexNow key file is `6e58c37fcf2810cceae6f9a25f3ad85a.txt` at the repo root; don't delete it. Google has no API for "Request Indexing"; use the Search Console button for one urgent page.

## LLM/SEO/AEO Reference

For guidance on LLM optimization, SEO, and Answer Engine Optimization, reference the expert agent at:

- **Strategies**: `~/projects/llm-seo-aeo-agent/strategies/`
  - `llm-optimization.md` - llms.txt, robots.txt, E-E-A-T signals
  - `seo-strategies.md` - Schema.org markup, meta tags, technical SEO
  - `aeo-strategies.md` - FAQ sections, glossaries, case studies for AI extraction

- **Templates**: `~/projects/llm-seo-aeo-agent/templates/`
  - `llms.txt.template` - Template for LLM discovery files
  - `schema-article.json` - Article + VideoObject schema
  - `schema-faq.json` - FAQPage schema
  - `robots.txt.template` - AI-friendly robots.txt

When working on SEO/AEO tasks, read the relevant strategy file first for best practices and implementation patterns.

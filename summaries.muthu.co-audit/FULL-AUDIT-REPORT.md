# SEO Audit: summaries.muthu.co

Date: 2026-12-08. Business type: publisher (book-summary library, Hugo on GitHub Pages).

## 1. Executive verdict

**SEO Health Score: 76/100.**

The site is technically sound and already ranks on page 1 for many book queries. The problem is clicks, not rankings. The Search Console export shows 46.2k impressions and 106 clicks (0.23% CTR).

The single biggest lever is the search snippet. Shorten and rewrite the titles and descriptions of the pages that already rank.

Top 3 blockers:

1. Long, formulaic titles truncate in results. Several page-1 URLs get 0 clicks.
2. The /about page says every summary lists its sources. Only 96 of 916 do. This is a trust claim that the site does not meet.
3. Posts have no publish date. Structured data has no `datePublished`, and `lastmod` reflects bulk release commits, not real edits.

## 2. Coverage and data limitations

| Item | Value |
|---|---|
| Pages crawled | 100 of 1,074 sitemap URLs (partial, 0 errors) |
| Source tree | 916 posts read in full from `content/posts` |
| Search data | GSC query export (`Queries.csv`, about 1,000 queries; no page mapping) |
| Performance | Local Lighthouse 13.5.0 lab runs only; no CrUX field data |
| Backlinks | Common Crawl only; the host is absent from the graph |
| Unavailable | Live Google API access (URL Inspection, Search Analytics by page), GA4, CrUX field data, PageSpeed Insights (HTTP 429), Moz, Bing Webmaster, DataForSEO |

## 3. Weighted score

| Category | Weight | Score | Points |
|---|---|---|---|
| Technical SEO | 22% | 88 | 19.4 |
| Content Quality | 23% | 68 | 15.6 |
| On-Page SEO | 20% | 74 | 14.8 |
| Schema / Structured Data | 10% | 72 | 7.2 |
| Performance (CWV) | 10% | 82 | 8.2 |
| AI Search Readiness | 10% | 66 | 6.6 |
| Images | 5% | 78 | 3.9 |
| **Total** | 100% | | **75.7** |

## 4. Keyword opportunities (GSC export)

Search volume and difficulty are unmeasured. See `findings/cluster.md` for all 24 rows and the question list.

| Query | Impressions | Clicks | Position | Opportunity | Action |
|---|---|---|---|---|---|
| leading without authority summary |  | 1 | 18.11 | high | Rewrite title/meta to lead with 'Leading Without Authority summary: Co-Elevation key takeaways'; add TL;DR, 5 key ideas, FAQ; push internal links from leadership hub and Ferrazzi author page |
| pattern language |  | 0 | 8.58 | high | Page is on page 1 yet 0 clicks: title/snippet mismatched to a head term. Retitle 'A Pattern Language (Christopher Alexander): Summary of the 253 patterns'; add 'what is a pattern language' definition block and software-design-patterns section |
| andrew norton diana |  | 8 | 6.86 | high | Improve title/snippet with 'Diana: Her True Story' author and book-edition cues; add 'About the book / author (Andrew Morton)' block, spelling variant handling (Norton vs Morton); link from biographies hub |
| andrew norton diana book |  | 5 | 6.67 | medium | Same page as above; do not create a second page (cannibalisation risk) |
| passionate marriage summary |  | 5 | 9.9 | high | Strengthen title/meta with 'differentiation of self' hook; add key-ideas list and exercises section; FAQ block |
| love must be tough summary |  | 3 | 9.31 | high | Title/meta refresh; add TL;DR and quotes-free key-lessons list |
| the power of logical thinking |  | 3 | 11.47 | medium | Add 'summary' + author (Marilyn vos Savant) cues in title; add key examples |
| the decision book summary |  | 0 | 12.05 | medium | Add a model-by-model table (50 models; highlight Eisenhower, Swiss Cheese, Personal Performance); unique angle vs paywalled summaries |
| the salt fix summary |  | 1 | 10.55 | medium | Title/meta refresh; add key claims vs evidence caveat (YMYL: add medical disclaimer and reviewer note) |
| the recognitions summary |  | 0 | 9.49 | medium | Add plot overview, themes, characters, ending-explained sections; consolidate with bare 'the recognitions' query (87 imp, pos 13.36) on the same URL |
| the obscene bird of night summary |  | 6 | 14.19 | medium | Already converting; add themes/characters sections and move up to top 10; template to other Latin American novels |
| three pillars of zen summary |  | 0 | 10.54 | medium | Add chapter-level takeaways + glossary (zazen, koan, satori); retitle |
| the mind of the strategist summary |  | 2 | 9 | medium | Title refresh; add 'Kenichi Ohmae 3Cs' framework block |
| the new rules of marriage summary |  | 0 | 8.69 | medium | Title/meta refresh with Terrence Real; page-1 but zero clicks |
| quit like a millionaire summary |  | 2 | 14.59 | medium | Add FIRE-related FAQ (what is FIRE, how much to retire early); internal link from wealth hub |
| patrick lencioni |  | 0 | 9.49 | medium | Strengthen author page /authors/patrick-lencioni: add bio, list of all Lencioni summaries, link to Five Dysfunctions of a Team |
| rohinton mistry |  | 0 | 9.25 | low-medium | Create/expand author page with all Mistry titles reviewed; thin author pages (<300 words) flagged in crawl |
| joel greenblatt and [name] (62 query variants, 3,787 impressions combined) |  | 0 | ~6.9-10.6 (varied) | low | Low-value, zero-click long tail that suggests a page lists many names beside Greenblatt. Do not chase. Check which page matches; if boilerplate, reduce name lists, and keep Greenblatt content on The Little Book That Still Beats the Market page |
| free book summaries |  |  | None | medium | Homepage/about: add positioning copy (free, no signup, 900+ titles, ASD-STE100 plain English) and a /how-we-write page |
| book summaries by category / nonfiction book summaries list |  |  | None | medium | Build 5-8 priority category hubs with intro copy, top picks, and reading-order |

## 5. Competitors and content gaps

Competitors seen in results: Four Minute Books and SoBrief (free); Blinkist, Shortform and getAbstract (paid).

Gaps:

- Zero-click page-1 snippets.
- No category pillar intros (leadership, wealth, decision-making, marriage, biographies, spirituality, novels).
- Thin author pages for authors who already rank (Lencioni, Mistry).
- No "how we write" trust page.
- No free-alternative comparison page.

Details are in `findings/cluster.md`.

## 6. AI search and agent readiness

- **Crawlers:** all AI search and training crawlers are allowed.
- **Rendering:** pages are server-rendered HTML. The agent-UX heuristic scores 100/100.
- **llms.txt:** missing (low priority).
- **Lighthouse Agentic Browsing:** not measured, because PageSpeed Insights returned HTTP 429.

Search & Entity Grounding Check (WebSearch Proxy) on 2026-12-08. Recheck on 2027-01-07.

| Query | Appeared | Domain cited |
|---|---|---|
| passionate marriage summary Schnarch | Yes | Yes |
| the mind of the strategist summary | Yes | Yes |
| love must be tough summary James Dobson key ideas | Yes | Yes |
| quit like a millionaire summary | No | No |
| summaries.muthu.co book summaries | No | No |

Off-site entity: no `sameAs` profiles are declared, and the brand name "Book Summaries" is generic. The entity matrix is empty. No profiles were invented.

## 7. Top copy-paste fixes

1. Apply `fixes/04-titles-and-descriptions.csv`. Set `pagetitle` and `description` in the front matter of 13 URLs.
2. Change the title template in `layouts/_partials/head.html:2`. It emits `<Title by Authors> – Summary`; use the book title and "Summary", capped near 60 characters.
3. Reword the sources line in `content/about`, or add Sources sections to the top-impression posts first.
4. Backfill `date:` in front matter from each file's first git commit. Emit `datePublished`. Set `lastmod` from git per file (`enableGitInfo`).
5. Merge the entity JSON-LD into one `@graph` (`fixes/01`). Add `sameAs` after confirmation.

## 8. Category findings

### Technical SEO (88/100)

Works: HTTP->HTTPS single 301 hop; TLS 1.3; Self-referencing canonicals incl. pagination; 100/100 crawled pages HTTP 200; no duplicate titles/descriptions; Static SSR HTML; real 404s; 748 single-book author pages correctly noindexed and kept out of sitemap

- **Medium: No security headers (HSTS, CSP, X-Content-Type-Options, etc.).** transport_check.py: none present. GitHub Pages cannot set custom headers. Fix: Front the site with a CDN (e.g. Cloudflare) and set HSTS + nosniff + Referrer-Policy. Check: curl -sI https://summaries.muthu.co/ shows strict-transport-security.
- **Medium: Duplicate H1 on older posts.** Template emits an H1 (layouts/_default/single.html) and older posts open with their own "# ..." heading in index.md. Fix: Demote in-body "# " headings to "##" (script over content/posts/*/index.md) or strip first H1 in render hook. Check: page_checks.py on 3 old posts reports exactly one H1.
- **Medium: Links without accessible text.** page_checks links-without-text on homepage, article and listings; likely icon links in header/footer partials. Fix: Add aria-label to icon-only anchors. Check: axe/page_checks: 0 links-without-text.
- **Low: og:url on paginated pages points to homepage.** /page/2/ canonical is self but og:url = homepage (layouts/_partials/head.html:47 uses .Permalink). Fix: Use the paginator URL for og:url on paginated pages. Check: grep og:url docs/page/2/index.html.
- **Low: Homepage H1 repeated across paginated pages.** "Book Summaries" H1 on /, /page/2/ ... /page/26/ (layouts/index.html:2). Fix: Append "– Page N" to the H1 on paginated pages. Check: H1 differs on /page/2/.
- **Low: IndexNow not implemented.** No key file or ping step in render_publish.sh. Fix: Add IndexNow key file and ping changed URLs after release (helps Bing/Copilot). Check: Bing Webmaster IndexNow report shows submissions.

### Content Quality (68/100)

Works: Median post length 1,016 words; only 14 of 916 posts under 500 words; No templated titles/descriptions (metadata_template templated_ratio 0.0); Newer posts are specific and dense

- **High: /about claims every summary lists sources; 820 of 916 do not.** content/about: "Each summary lists its sources at the end of the page." Only 96/916 content/posts/*/index.md contain a Sources/References heading. Fix: Either add Sources sections (start with top-impression pages) or reword /about to match reality today. Check: grep -li "^#* *sources" content/posts/*/*/index.md | wc -l equals post count, or /about wording changed.
- **High: Two quality tiers: older posts are generic AI-style prose.** content_quality.py AI-pattern score 24-30 on older pages (Leading Without Authority, Autobiography of a Yogi, Diana) vs 0 on newer pages. Fix: Rewrite the high-impression older posts first (see keyword table) in the newer style with specifics, examples and sources. Check: content_quality.py AI-pattern score < 10 on rewritten pages; GSC CTR/position on those URLs.
- **Medium: Thin author identity (first name only, no byline/credentials).** Person = "Muthu" with no bio, sameAs or jobTitle; /about and author pages < 300 words. Fix: Expand /about with a real bio, method and editorial policy; add sameAs profiles. Check: /about > 400 words; Person schema has sameAs.
- **Medium: Inconsistent site counts.** Homepage: 916 summaries / 36 categories; sitemap lists 37 category URLs. Fix: Find the extra category (likely a casing/slug duplicate) and merge or redirect it. Check: sitemap category count equals homepage claim.

### On-Page SEO (74/100)

Works: Unique titles and descriptions sitewide; Clean category taxonomy and breadcrumbs

- **High: Page-1 rankings with near-zero CTR.** GSC export: 46.2k impressions, 106 clicks (0.23%). a-pattern-language 1,436 impr/0 clicks (pos 8.6); leading-without-authority 1,429/1; security-analysis 1,304/0; 4 disciplines 985/0. Fix: Apply rewritten titles/descriptions from fixes/04-titles-and-descriptions.csv via front-matter pagetitle/description. Check: GSC CTR on the 13 URLs after 28 days vs. baseline 0.23%.
- **Medium: Post titles are long and truncate.** Template builds "<Title by Authors> – Summary" (layouts/_partials/head.html:2); many titles 80-93 chars. Fix: Change template to "<Book Title> Summary" or "<Book Title> by <Lead Author>: Summary", capped near 60 chars; keep authors in H1. Check: Max post <title> length <= 65 chars in docs/.
- **Medium: Query/page mismatch for "andrew norton diana" (misspelling of Morton).** 1,048 impressions, pos ~6.9, CTR < 1%. SERP is entity/news-led. Fix: Add an "About Andrew Morton and the Colthurst tapes" section and a clearer title; do not repeat the misspelling. Check: GSC CTR for the query cluster.

### Schema / Structured Data (72/100)

Works: Valid JSON-LD on all checked pages; Article linked to Book via about; BreadcrumbList; CollectionPage; AboutPage

- **High: Article missing datePublished; dates come from bulk release commits.** No post has date: in front matter (0/916). dateModified derives from Hugo lastmod, which bulk "Release" commits rewrite. Fix: Backfill date: from first git commit of each index.md; emit datePublished; set lastmod from git per file. Check: Rich Results Test shows datePublished on articles.
- **Medium: Person/Organization lack sameAs, description.** Entity nodes have name and url only. Fix: Add verified sameAs (TO CONFIRM) and short description; merge blocks into one @graph (fixes/01). Check: Schema validator: Person has sameAs.
- **Low: Article headline is full "Title by Authors" string.** Multi-author titles approach 110 chars. Fix: Use book title only as headline; authors live in Book.author. Check: headline <= 110 chars on all posts.

### Performance (CWV) (82/100)

Works: TTFB ~47 ms via Fastly, HTTP/2, gzip; WebP + srcset + width/height + fetchpriority=high on article hero; Lighthouse lab: home 92/100, a-pattern-language 81/100, 1984 96/100 (mobile/desktop 100)

- **Medium: First card image lazy-loaded on homepage/listings.** layouts/_partials/book-card.html:5 sets loading=lazy on every card. Fix: Eager-load first 1-2 cards with fetchpriority=high. Check: Lighthouse LCP element not lazy.
- **Medium: Render-blocking Google Fonts stylesheet.** Crimson Text loaded from fonts.googleapis.com. Fix: Self-host latin woff2, preload, font-display: swap. Check: No third-party render-blocking request in Lighthouse.
- **Medium: Large hero images on some articles.** a-pattern-language hero up to 596 KB (1254w); mobile score 81. Hypothesis: LCP image weight (LCP value not extracted). Fix: Cap hero at 800w and recompress (~q70). Check: Mobile Lighthouse >= 90 on that page.
- **Low: 10-minute cache TTL on hashed assets.** cache-control: max-age=600 on everything (GitHub Pages limit). Fix: Fix together with the CDN for security headers: long TTL for fingerprinted assets. Check: curl -sI asset shows max-age >= 31536000.

### AI Search Readiness (66/100)

Works: All AI search and training crawlers allowed; SSR HTML, 100/100 agent-UX heuristic; Site cited for 3/5 grounding queries

- **Medium: Weak entity signals; generic brand name.** "Book Summaries" collides with many sites; brand query not cited; no sameAs. Fix: Add bio, sameAs and a distinctive brand line (e.g. "Muthu's Book Summaries" - owner decision). Check: Brand query returns the site in WebSearch recheck.
- **Medium: Few H2s and no question-style headings in older posts.** e.g. passionate-marriage has 1-2 H2s. Fix: Add 3-5 descriptive/question H2s with 40-60 word direct answers. Check: Recheck citations 2027-01-07.
- **Low: llms.txt missing.** 404. Optional; ignored by Google Search. Fix: Deploy fixes/03-llms.txt after extending category list. Check: curl /llms.txt returns 200.

### Images (78/100)

Works: WebP with srcset and explicit dimensions; Unique hero per post

- **Low: Favicon is a 168 KB PNG.** logo.png used as favicon. Fix: Ship a 32px/180px favicon set (< 10 KB). Check: favicon < 10 KB.
- **Low: Hero dominates mobile fold.** ~70% of 375x812 fold on article pages. Fix: Constrain hero aspect ratio on mobile. Check: H1 + first paragraph visible above mobile fold.

### Supplementary

- **Backlinks:** insufficient data. summaries.muthu.co is not in the Common Crawl host graph. The parent domain muthu.co ranks about #1.85M by PageRank.
- **SXO:**
  - "andrew norton diana" is a misspelling of Morton with entity/news intent. Add an author-background section to the page.
  - "leading without authority summary" sits at position 18. Blinkist and Shortform hold the top slots.
- **Visual and mobile:**
  - No horizontal overflow.
  - The homepage has no search, featured books or primary call to action above the fold.
  - 102 of 158 homepage links are under 48px tall. The article author link (22px) fails WCAG 2.5.8.
  - Screenshots are in `screenshots/`.

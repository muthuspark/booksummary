# Content Quality Findings: summaries.muthu.co

Scores: Content Quality 68/100. On-Page SEO 74/100.

## Metrics
- metadata_template.py (100 crawled pages): templated_count 0, templated_ratio 0.0, site_risk low, no shared CTAs. Only low flags: brand-suffix-in-description on About and /authors.
- content_quality.py (6 sampled articles): overall 75-90. ai_pattern_score 24-30 on three older articles (phrases: "the cornerstone of", "furthermore,", "navigating the", "embark on a journey", "navigate the complexities", "in conclusion,"). Newer articles (A Pattern Language, A Whack on the Side of the Head, American Mirror) score 0. Advisory only.
- Word counts: 18 sampled posts 284-2217 words. American Mirror = 284 words (thin). 40 of 41 sampled author pages and About are under 300 words.
- Crawl: no duplicate titles/descriptions; the H1 "Book Summaries" repeats on /, /page/2, /page/26.

## E-E-A-T (internal model)
Experience 12/20, Expertise 12/25, Authoritativeness 11/25, Trust 20/30 = 55/100 on E-E-A-T.
- Strength: About page is honest (AI-assisted, hallucination risk, error contact, AI-illustration disclosure). Article, Book, Person and Organization schema present.
- Weakness: author is a first name only ("Muthu"). No credentials, no reviewer, no per-article byline or date seen on sampled pages. Contact email only, obfuscated.
- Summaries are AI-drafted paraphrase. No first-hand experience, quotes, or critique, so a thin-value/scaled-content risk on the older template pages.

## Findings (severity ranked)
1. HIGH. About claims "Each summary lists its sources at the end." Only 95 of 942 post pages have a Sources section (847 do not). Sampled Leading Without Authority, Autobiography of a Yogi and Diana have none. This is a trust gap and a stated-vs-actual mismatch. Fix: add Sources to the pages with the most impressions first, or soften the claim.
2. HIGH. Two quality tiers. Older pages (Leading Without Authority, Yogi, Diana, 4 Disciplines) use generic AI phrasing and 0.39-0.50 information density. Newer pages are specific. Rewrite or enrich the high-impression old pages.
3. HIGH. CTR: 46,200 impressions and 106 clicks in the export (0.23%). Best-impression pages are at positions 8-35 with near-zero clicks (pattern language 1436 imp/0; leading without authority 1429/1 click; security analysis 1304/0; 4 disciplines 985/0). Many titles run 80-93 characters and truncate; many descriptions are subtitle fragments (e.g. "Principles and techniques of value investing"). See fixes/04-titles-and-descriptions.csv (13 rows).
4. MEDIUM. Cross-page facts: homepage says 916 summaries across 36 categories. The docs build has 942 post index pages, the sitemap lists 1074 URLs, and the crawl found 37 category URLs. Counts may differ by definition (drafts, redirects, index pages); TO CONFIRM.
5. MEDIUM. Thin pages: American Mirror (284 words); author pages with a single book add no unique content. Consider noindex on single-book author pages or add a bio.
6. MEDIUM. Brand-suffix-in-description on About and /authors. Description templates on author pages ("Explore 1 book summary by X, including coauthored titles...") are repetitive but unique per name.
7. LOW. Query data shows misspelling traffic ("andrew norton diana", 1048 imp). Do not put the misspelling in titles; make "Andrew Morton" prominent. Some queries are scraper strings with quotes; ignore them.
8. LOW. Several summaries are 1,000-1,200 words, under the 1,500 blog floor. This is a coverage floor, not a target.

## AI citation readiness: 55/100
Clear H2 structure and Book schema help. No sources, no per-page author or date, and generic phrasing limit citation.

## Fact contradictions
- fact_contradictions: homepage 916 summaries / 36 categories vs 942 post pages, 1074 sitemap URLs, 37 category URLs (TO CONFIRM).
- About says each summary lists sources; 847 of 942 do not.

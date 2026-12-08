# Technical SEO findings - summaries.muthu.co

Score: 88/100

Scope: Homepage, 1 article, /page/2/, /categories/, 1 author page; crawl of 100/1074 pages (0 errors); sitemap 1074 URLs (917 posts, 118 authors, 37 categories, about, home).

## [Medium] No HSTS or other security headers
- Evidence: transport_check.py: no Strict-Transport-Security, CSP, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy. GitHub Pages cannot set custom headers.
- Recommendation: Put Cloudflare (or similar) in front to add HSTS (max-age>=31536000), nosniff, frame-ancestors, Referrer-Policy; or accept as low-risk for a static site. Optional <meta http-equiv> for referrer only.
- Effort: Medium
- File: DNS/CDN config (not in repo)

## [Medium] First image lazy-loaded on homepage and listing pages (LCP risk)
- Evidence: page_checks first-image-lazy-loaded on / and /page/2/. book-card.html:5 uses loading=lazy for every card including the first row.
- Recommendation: Pass the card index into book-card and use loading=eager fetchpriority=high for the first 1-2 cards; keep lazy for the rest.
- Effort: Low
- File: layouts/_partials/book-card.html:5

## [Medium] Links without accessible text
- Evidence: page_checks links-without-text on home, article, listing pages. book-card image links have alt="" and aria-hidden/tabindex=-1 (intentional duplicate), other icon links likely lack labels.
- Recommendation: Identify unlabeled anchors (header/footer icon links, share links) and add aria-label.
- Effort: Low
- File: layouts/_partials/book-card.html:5, header.html, footer.html

## [Low] og:url on paginated pages points to page 1 while canonical is self-referencing
- Evidence: /page/2/ canonical=https://summaries.muthu.co/page/2/, og:url uses .Permalink (home).
- Recommendation: Use $canonical for og:url.
- Effort: Low
- File: layouts/_partials/head.html:47

## [Low] Duplicate H1 'Book Summaries' on paginated home pages; article pages with multiple H1
- Evidence: crawl-summary duplicate_h1s: /, /page/2, /page/26. page_checks multiple-h1 on article.
- Recommendation: Append page number to H1 on pages >1; ensure only one H1 in article body (markdown # headings are demoted/TOC startLevel=1).
- Effort: Low
- File: layouts/index.html:2, layouts/_default/single.html:3

## [Low] Article titles over 60 characters
- Evidence: page_checks title-too-long on sampled article.
- Recommendation: Shorten title template for long book titles; display truncation only.
- Effort: Low
- File: layouts/_partials/head.html (title logic)

## [Low] 118 indexable thin author pages (<300 words)
- Evidence: crawl-summary thin_pages_under_300w lists many /authors/* pages. Single-book authors (748) are already noindex and excluded from sitemap, which is correct.
- Recommendation: Consider noindex for authors with <3 books, or add bio blurbs. Current policy is reasonable.
- Effort: Low
- File: layouts/_partials/head.html:36

## [Low] IndexNow not implemented
- Evidence: No IndexNow key file in docs/ or static/, no ping step found in repo. Only robots.txt and CNAME at root.
- Recommendation: Add key file in static/ and a post-deploy curl to api.indexnow.org with changed URLs (benefits Bing/Yandex/Naver; Google ignores it).
- Effort: Low
- File: static/, deploy script

## [Info] Short cache TTL on static assets
- Evidence: cache-control: max-age=600 even on hashed CSS (GitHub Pages default).
- Recommendation: CDN in front could set long immutable caching for fingerprinted assets.
- Effort: Medium
- File: CDN

## [Info] render-blocking Google Fonts stylesheet
- Evidence: head: external fonts.googleapis.com CSS with preconnect.
- Recommendation: Self-host the font with font-display swap and preload the main weight.
- Effort: Medium
- File: layouts/_partials/head.html

## [Info] www host does not resolve
- Evidence: www.summaries.muthu.co DNS fails; cert SAN covers apex only.
- Recommendation: Fine for a subdomain site; no action.
- Effort: None
- File: DNS

## [Info] Passing items
- Evidence: HTTP->HTTPS single 301; TLS1.3, Let's Encrypt cert valid 77 days (auto-renew); /page/1 -> /page/1/ 301 trailing-slash normalised; robots.txt valid with single group, sitemap declared and valid (1074 URLs, lastmod present, no pagination/noindex URLs); self-referencing canonicals incl. pagination; viewport present; JSON-LD WebSite/Organization/Person on home, Article/Book/BreadcrumbList on articles; fully static HTML (no CSR dependency); crawl 100/100 HTTP 200, no duplicate titles or descriptions.
- Recommendation: Keep.
- Effort: None
- File: 


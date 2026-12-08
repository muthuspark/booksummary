# Sitemap findings: summaries.muthu.co (score 86/100)

Source: /sitemap.xml (single urlset, declared in robots.txt, HTTP 200, valid XML, 150 KB, 1074 URLs, 0 duplicates, 0 invalid locs, no cross-host). Not an index; far under the 50k/50MB limits.

Composition: 917 posts, 118 author pages, 37 category pages, home, /about/. No tag pages, no pagination pages (/page/N, /posts/page/N) listed: correct.

## Findings
- MEDIUM: lastmod is largely build-time. 833/1074 (78%) share 2026-10-31T12:27:02+05:30 (a bulk rebuild/migration stamp); another 93 share 2026-11-10. Google will learn to ignore lastmod. Derive from front-matter `lastmod`/git last-commit date per file; use the date-only format if time precision is unknown.
- LOW: 1 URL has no lastmod (1073/1074).
- LOW: Author (118) and category (37) archive pages are thin (<300 words per crawl) but indexable and in sitemap. Keep only if they carry unique intro text; otherwise noindex and drop them from the sitemap. Category lastmod should equal newest child post.
- LOW: /page/N 301-redirects (e.g. /page/2 -> posts pagination); ensure internal links point to the final URL. Crawler saw duplicate H1 "Book Summaries" on home and /page/2, /page/26.
- INFO: No priority/changefreq (good).
- INFO: Image sitemap opportunity: each post has a unique hero image (image.png, served as webp, og:image set). Adding `<image:image>` to 917 posts is optional (Google image search benefit modest); low priority.

## Checks
- 30 random sitemap URLs HEAD: 30/30 HTTP 200, no redirects. Sampled pages: meta robots "index, follow", self-canonical. 
- Orphans: all 917 post directories on disk are in the sitemap, and no sitemap post is missing from disk. Full orphan/internal-link check was limited: crawl covered only 100 of 1074 pages.
- Noindex in sitemap: none found in sample.
- robots.txt blocks only /search.json and /listings.json; sitemap not blocked.
- Local docs/sitemap.xml has an uncommitted 1-line diff (regenerated, minified single line); live matches format.

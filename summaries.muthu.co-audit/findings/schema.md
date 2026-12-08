# Schema audit: summaries.muthu.co  (score 72/100)

Source: /home/leopard/development/blogs/booksummary/layouts/_partials/head.html (overrides themes/shibui/layouts/_partials/head.html). Verified in built docs/ output; all blocks parse as valid JSON, @context https://schema.org, absolute URLs, no deprecated types, no FAQPage/HowTo.

## Detected (per page type)
- Sitewide: Organization (#org), Person (#author)
- Home: + WebSite (#website, publisher -> org)
- Article pages (3 checked: diana-her-true-story, the-4-disciplines-of-execution, quit-like-a-millionaire): Article, Book (linked via about @id), BreadcrumbList
- Category (/categories/biographies/): CollectionPage
- /about/: AboutPage (mainEntity -> Person)

## Findings
- HIGH: Article has no datePublished (no `date` in front matter). dateModified comes from Hugo lastmod, and bulk "Release" commits touch many files, so it may be inaccurate. Fix: add `date:` to front matter, emit datePublished in head.html line ~77-78; set dateModified only from a real edit date. TO CONFIRM actual publish dates.
- MEDIUM: Article/Book entities are separate, unconnected top-level scripts; Book `author` Persons have no @id, so same author is not reused. Consider @graph (fix 02). Book not a Google rich result type, so low SERP impact.
- MEDIUM: Person and Organization lack sameAs, jobTitle, description, image. TO CONFIRM social/profile URLs (fix 01 adds only verified: profile.jpg exists in docs/, founder link assumed from About page; confirm).
- MEDIUM: Article headline is the full title ("... by Author"); Google truncates >110 chars. 4DX headline is 76, OK; long multi-author titles may exceed. Consider shorter headline.
- LOW: BreadcrumbList last item has no `item` (acceptable). Last name includes "by Author"; use book name. Loop adds one crumb per category, creating invalid multi-level paths for multi-category posts.
- LOW: Article `author` is the site owner (Muthu), not the book author. Correct for a summary; keep Book author separate. Consider `Review` only if real ratings exist (none; do not invent).
- LOW: Org/Person output duplicated per page rather than in one graph; WebSite has no SearchAction (Google no longer uses it).
- INFO: Book `isbn`, `sameAs` (Open Library/Wikidata), `datePublished` unavailable. TO CONFIRM per book.
- INFO: No FAQPage present. No HowTo. Good.

## TO CONFIRM
Org/Person sameAs URLs; Person jobTitle; Org foundingDate; article publish dates; book ISBNs.

## Fixes
- /home/leopard/development/blogs/booksummary/summaries.muthu.co-audit/fixes/01-organization-person-schema.jsonld
- /home/leopard/development/blogs/booksummary/summaries.muthu.co-audit/fixes/02-article-book-schema.jsonld (datePublished omitted until confirmed)

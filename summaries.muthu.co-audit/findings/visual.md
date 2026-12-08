# Visual findings: summaries.muthu.co
Pages: / and /posts/biographies/american-mirror. Viewports 1920x1080 and 375x812 (also laptop, tablet for the article). Browser sandbox was on.

Screenshots (in ../screenshots/): home_desktop, home_mobile, article_desktop, article_laptop, article_tablet, article_mobile.

## Findings
- MEDIUM: Homepage has no search box, featured or latest books, or primary CTA. Above the fold shows only H1, a tagline and a category list. Users must pick from 36 categories. "Random" in the nav is the only discovery shortcut.
- MEDIUM: Touch targets are below 48px tall. 102 of 158 homepage links and 12 of 20 article links are under 48px high. All pass the WCAG 2.2 AA 24x24 minimum on the homepage. One article link, the author byline "Deborah Solomon", is 100x22, which fails SC 2.5.8 unless the spacing exception applies.
- LOW: Desktop homepage content is a narrow ~580px column in a 1920px viewport. The large empty margins are intentional but leave space unused. Category rows wrap unevenly in the 2-column grid.
- LOW: Small text. Category and meta text is 14-14.4px, under the 16px target. Body text is 16px.
- LOW: Article page is above-the-fold OK. H1, meta and hero image are visible on mobile, but the hero image takes about 70% of the mobile fold and pushes the content below it. The article reads "1 min read", which looks inconsistent with a full summary.
- LOW: Navigation is a plain text row with no hamburger. It fits at 375px with no wrapping. Nav links are about 30px high.
- PASS: No horizontal overflow (scrollWidth equals viewport width at both sizes). Viewport meta is correct. H1 is present and unique on both pages. Layout is clean with no overlap.
- Note: duplicate H1 "Book Summaries" across paginated homepage URLs (from crawl data).

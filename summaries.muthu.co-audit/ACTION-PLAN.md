# Action Plan: summaries.muthu.co

Baseline (GSC export): 46.2k impressions, 106 clicks, 0.23% CTR. Every item below names its surface, effort, dependency, check and leading indicator.

## Quick Wins (Days 1-7)

### 1. Rewrite snippets on 13 page-1 URLs

- **Priority:** High. **Surface:** Codebase/CMS. **Effort:** Low.
- **What to do:** apply `fixes/04-titles-and-descriptions.csv` as `pagetitle` and `description` front matter. Trim the titles over 60 characters first.
- **Depends on:** nothing. **Unblocks:** the CTR measurement.
- **Verify/Falsify:** after 28 days, compare GSC CTR on these URLs with the 0.23% baseline. If CTR is not above 1% while position is stable, the snippet was not the cause.
- **Leading indicator:** clicks on a-pattern-language and leading-without-authority.

### 2. Shorten the post title template

- **Priority:** High. **Surface:** Codebase/CMS. **Effort:** Low.
- **What to do:** in `layouts/_partials/head.html:2`, drop the author list from `<title>`. Keep the authors in the H1.
- **Depends on:** nothing. **Unblocks:** sitewide CTR.
- **Verify/Falsify:** the longest post `<title>` in `docs/` is 65 characters or fewer.
- **Leading indicator:** GSC average CTR, sitewide.

### 3. Make the /about sources claim true

- **Priority:** High. **Surface:** Codebase/CMS. **Effort:** Low.
- **What to do:** reword the claim now. Restore it when coverage reaches 100%.
- **Verify/Falsify:** the /about text matches the count from `grep`.
- **Leading indicator:** none. This is a trust fix.

### 4. Eager-load the first book card

- **Priority:** Medium. **Surface:** Codebase/CMS. **Effort:** Low.
- **What to do:** in `layouts/_partials/book-card.html:5`, load the first 1-2 cards eagerly with `fetchpriority=high`.
- **Verify/Falsify:** the Lighthouse LCP element is not lazy-loaded.

### 5. Fix accessibility and pagination details

- **Priority:** Medium. **Surface:** Codebase/CMS. **Effort:** Low.
- **What to do:**
  - Add `aria-label` to icon-only links.
  - Make the author link at least 24px tall.
  - Set the paginated `og:url` to the page itself.
  - Add "Page N" to the H1 on paginated pages.
- **Verify/Falsify:** `page_checks.py` reports no links-without-text and no duplicate H1.

## Strategic Investments (Weeks 2-8)

### 6. Add real dates

- **Priority:** High. **Surface:** Codebase/CMS. **Effort:** Medium.
- **What to do:**
  - Backfill `date:` from each `index.md`'s first git commit.
  - Turn on `enableGitInfo` so `lastmod` comes from git per file.
  - Emit `datePublished` in the JSON-LD.
- **Unblocks:** an accurate sitemap `lastmod` and a reliable "Updated" date.
- **Verify/Falsify:** the Rich Results Test shows `datePublished`. No `lastmod` value is shared by more than 5% of sitemap URLs.

### 7. Fix duplicate H1s in older posts

- **Priority:** Medium. **Surface:** Codebase/CMS. **Effort:** Low.
- **What to do:** script a rewrite that changes the leading `# ` to `## ` in each `index.md`.
- **Verify/Falsify:** each post has exactly one H1.

### 8. Rewrite the top-impression older posts

- **Priority:** High. **Surface:** Codebase/CMS. **Effort:** High.
- **Which posts:** leading-without-authority, a-pattern-language, security-analysis, 4DX, diana, passionate-marriage, autobiography-of-a-yogi.
- **What to add:** specifics, 3-5 question-style H2s with short direct answers, and a Sources section. For Diana, add an Andrew Morton background section.
- **Depends on:** #3, which sets the sources standard.
- **Verify/Falsify:** `content_quality.py` AI-pattern score is below 10. GSC position improves.
- **Leading indicator:** the average position of leading-without-authority, which is 18.1 now.

### 9. Strengthen the author and entity signals

- **Priority:** Medium. **Surface:** Codebase/CMS and Off-Site Accounts. **Effort:** Low.
- **What to do:**
  - Expand /about with a bio, the method and an editorial policy.
  - Add verified `sameAs` links.
  - Consider a more distinctive brand line.
- **Verify/Falsify:** the brand query cites the site in the WebSearch recheck.

### 10. Write category pillar intros

- **Priority:** Medium. **Surface:** Codebase/CMS. **Effort:** Medium.
- **What to do:** write an intro of 300-500 words with a recommended reading order for 7 categories. See `findings/cluster.md` for the hub plans.
- **Also:** resolve the 36 vs 37 category mismatch.

### 11. Put a CDN in front of GitHub Pages

- **Priority:** Medium. **Surface:** Hosting/DNS. **Effort:** Medium.
- **What to do:** add HSTS, nosniff and Referrer-Policy headers, and a long cache TTL for fingerprinted assets.
- **Verify/Falsify:** `curl -sI` shows the headers.

### 12. Smaller performance and agent items

- **Priority:** Low. **Surface:** Codebase/CMS. **Effort:** Low.
- **What to do:**
  - Self-host the Crimson Text font.
  - Cap hero images at 800w.
  - Replace the 168 KB favicon.
  - Add IndexNow.
  - Add `llms.txt` (`fixes/03-llms.txt`, after extending its category list).

## 30-Day Recheck Protocol: 2027-01-07

1. Re-run the 5 grounding queries in `findings/geo.md`. Success means 4 of 5 cite the site, including "quit like a millionaire summary".
2. Export a new GSC query report. Success means sitewide CTR is at least 0.6% and the 13 rewritten URLs have at least 1% CTR.
3. In the Rich Results Test, check 3 posts for `datePublished`.
4. Run Lighthouse mobile on a-pattern-language. Success is a score of 90 or more.
5. Run `curl -sI https://summaries.muthu.co/` and check for HSTS, if the CDN is in place.

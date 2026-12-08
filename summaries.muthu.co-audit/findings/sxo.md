# SXO Findings - summaries.muthu.co (2026-12-08)
Data: GSC Queries.csv (real), WebSearch SERPs (standard mode; live SERP features/PAA not visible), local HTML in docs/posts. Sample of 3 queries.

## Q1 "andrew norton diana" (846 impr, 8 clicks, pos 6.9, CTR 0.95%) + "andrew norton diana book" (202 impr, pos 6.7)
- Query is a misspelling of Andrew Morton. Google corrects; SERP is a mix: Wikipedia/IMDb/PBS (entity/biography), publisher/retail (Simon & Schuster, B&N), Shortform summary, news/celebrity (Hello, Yahoo, Daily Mail, Marie Claire). Dominant type: news/entity-informational (~60%); book summary ~10%.
- Page: /posts/biographies/diana-her-true-story/ = book summary (1331 words, 7 h2, Book+Article+Breadcrumb schema). Zero occurrences of "Norton"; meta description says "Morton" only.
- Mismatch: HIGH (summary vs. entity/news/author-bio intent; searcher wants "who is Andrew Morton / what did he reveal about Diana", not necessarily a summary). Ranking 6.9 despite this means page is fairly relevant; CTR is the leak.
- SERP features (inferred): knowledge panel (Morton/Diana), Top Stories/news, Shortform summary, retail results, Discussions unlikely. PAA: not visible; question-mining fallback (live PAA hidden): "Who is Andrew Morton?", "How did Morton get Diana's story?" (Colthurst tapes), "Is Diana: Her True Story accurate?"
- User stories: (awareness) As someone who half-remembers the author, I want to confirm who wrote Diana's biography so I know what I found [signal: Wikipedia/IMDb/GMA results]. (consideration) As a reader, I want to know how Morton got access (Colthurst intermediary) to judge reliability [signal: Woman&Home, Yahoo]. (decision) As a time-poor reader, I want a summary instead of buying the 1992 book [signal: Shortform, retail results].
- Personas (Rel/Clar/Trust/Action, /25 each): Curious Royal Follower 14/17/14/8 =53; Student/Essay Writer 16/18/12/10 =56; Summary Seeker 22/21/17/15 =75; Book Buyer 12/15/13/6 =46. Weakest: Book Buyer, Royal Follower -> add author box (who is Morton, how the Colthurst tapes worked, 1997 revelations/accuracy caveat), "Andrew Morton" spelled variants (natural "Norton" mention not advisable; use "Morton, often searched as Norton" once in FAQ), buy links.
- Fix: title "Diana: Her True Story by Andrew Morton - Summary & Author Background", 4-6 question FAQ with FAQPage-style markup (visible), author Person schema sameAs Wikipedia.

## Q2 "passionate marriage summary" (319 impr, 5 clicks, pos 9.9, CTR 1.57%)
- SERP: summaries.muthu.co itself appears (strong), plus Goodreads, retail/audiobook, Shortform book page, publisher; also a different Christian book "The Passionate Marriage" and generic marriage.com advice. Dominant: product/book-entity pages (~55%); summary ~15%; advice articles ~20%. Mismatch: MEDIUM (ambiguous query: Schnarch vs. Baker "The Passionate Marriage" vs. generic advice).
- Page: /posts/marriage_and_relationships/passionate-marriage/ 1258 words but only 2 h2, 6 images. Thin structure vs Shortform depth; weak scannability.
- SERP features: retail/audiobook listings, Goodreads ratings, possible PAA ("What is the main idea of Passionate Marriage?", "Is Passionate Marriage worth reading?", question-mining fallback). 
- Stories: (consideration) "Is this book worth reading / controversial?" [signal: review results criticizing uncited research]; (decision) "Key ideas fast" [signal: summary query + Shortform]; (awareness) "Which Passionate Marriage is this?" [signal: two distinct books in SERP].
- Personas: Couple in a rut 15/16/14/9=54; Therapist/Student 14/15/12/8=49; Summary Seeker 20/17/16/13=66; Book Buyer 13/14/14/7=48.
- Fix: add H2s (key ideas, differentiation, who it's for, critique, FAQ), disambiguation line "by David Schnarch (not the Bethany House title)", "Is it worth reading" verdict, Goodreads/Amazon links.

## Q3 "leading without authority summary" (1429 impr, 1 click, pos 18.1, CTR 0.07%)
- SERP: Blinkist x3, Shortform x2, getAbstract, plus PMI, ATD, HKS articles and Scroggins/Feldman books. Dominant: book summary (~65%) -> page type ALIGNED but outclassed by brand-authority summaries; ambiguity across 3 books/topics.
- Page: Ferrazzi summary; title "Leading Without Authority by Keith Ferrazzi - Summary". Biggest-impression page, page 2, almost no clicks: HIGH priority. Needs top-10 push: add "Key takeaways" block near top, co-elevation definition (featured-snippet target), "Ferrazzi vs Scroggins" disambiguation, actionable steps checklist, FAQ.
- Personas: Manager/IC leader 16/16/12/10=54; Student 15/16/12/9=52; Summary Seeker 20/18/14/12=64. Weakest: Trust (no authority signals vs Blinkist/Shortform).

## SXO Gap Score (sample pages avg, 100 pts)
Diana 58, Leading Without Authority 55, Passionate Marriage 52 (estimates).

## Severity findings
1. HIGH - Diana page: misspelling intent ("Norton") and entity/news intent not served; 1,048 impressions combined, CTR ~1%.
2. HIGH - Leading Without Authority: 1,429 impr at pos 18, 0.07% CTR; page 2 vs Blinkist/Shortform.
3. MEDIUM - Passionate Marriage: only 2 H2s; ambiguous title; add disambiguation and verdict.
4. MEDIUM - Site-wide: summary titles are formulaic "X by Y - Summary"; no query-specific hooks, no FAQ, no author pages with entity signals beyond schema. Meta descriptions are present and good but generic.
5. LOW - Long-tail "pdf"/"chapter summaries" queries (the-power-of-understanding-people pdf 20% CTR, obscene bird of night chapter summaries 25%) show chapter-level/pdf demand; add chapter headings.
6. LOW - Position 47-51 for classic titles (Richest Man in Babylon, Midnight's Children): strong competition from public-domain/study-guide pages; low ROI.

## Recommendations (cross-skill)
/seo content for E-E-A-T on authors; /seo schema for FAQPage/Review additions; /seo page on the three pages.

## Limitations
WebSearch does not expose live SERP features, PAA, AI Overviews, or positions; page-type shares are estimates from result titles/URLs. Only 3 queries analyzed; persona scores are heuristic, not user-tested. Freshness not assessed (no dateModified check). Page not re-rendered; used cached local docs HTML. No browser sandbox warning arose.

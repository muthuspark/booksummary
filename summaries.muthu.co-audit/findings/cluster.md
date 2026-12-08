# Cluster / Keyword Gap Findings (Audit Mode)

GSC rows from Queries.csv export (period not stated, ~1000 queries, 46,200 impressions, 106 clicks, overall CTR ~0.23%). WebSearch rows have null numeric fields. Autocomplete not used. 10 WebSearch queries used (live PAA boxes not exposed, so PAA is question-mining fallback; labelled by source_type).

## Keyword Opportunity Table

| keyword | cluster | intent | est_difficulty | opportunity | vol | diff | pos | impr | clicks | CTR | SERP features | action | target_url | source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| leading without authority summary | leadership | informational-book-summary | medium (Blinkist, Shortform, publisher pages hold top slots) | high | null | null | 18.11 | 1429 | 1 | 0.07% | organic; summary/PDF-summary results | Rewrite title/meta to lead with 'Leading Without Authority summary: Co-Elevation key takeaways'; add TL;DR, 5 key ideas, FAQ; push internal links from leadership hub and Ferrazzi author page | https://summaries.muthu.co/posts/leadership_and_influence/leading-without-authority | gsc |
| pattern language | architecture | informational-entity | high (Wikipedia, Harvard GSD, academic) | high | null | null | 8.58 | 1436 | 0 | 0% | organic; Wikipedia dominant | Page is on page 1 yet 0 clicks: title/snippet mismatched to a head term. Retitle 'A Pattern Language (Christopher Alexander): Summary of the 253 patterns'; add 'what is a pattern language' definition block and software-design-patterns section | https://summaries.muthu.co/posts/architecture_and_urban_planning/a-pattern-language | gsc |
| andrew norton diana | biographies | navigational/informational-book | low | high | null | null | 6.86 | 846 | 8 | 0.95% | organic | Improve title/snippet with 'Diana: Her True Story' author and book-edition cues; add 'About the book / author (Andrew Morton)' block, spelling variant handling (Norton vs Morton); link from biographies hub | https://summaries.muthu.co/posts/biographies/diana-her-true-story | gsc |
| andrew norton diana book | biographies | informational-book | low | medium | null | null | 6.67 | 202 | 5 | 2.48% | organic | Same page as above; do not create a second page (cannibalisation risk) | https://summaries.muthu.co/posts/biographies/diana-her-true-story | gsc |
| passionate marriage summary | relationships | informational-book-summary | medium | high | null | null | 9.9 | 319 | 5 | 1.57% | organic; Goodreads, publisher | Strengthen title/meta with 'differentiation of self' hook; add key-ideas list and exercises section; FAQ block | https://summaries.muthu.co/posts/marriage_and_relationships/passionate-marriage | gsc |
| love must be tough summary | relationships | informational-book-summary | low-medium | high | null | null | 9.31 | 202 | 3 | 1.49% | organic | Title/meta refresh; add TL;DR and quotes-free key-lessons list | https://summaries.muthu.co/posts/marriage_and_relationships/love-must-be-tough | gsc |
| the power of logical thinking | decision-making | informational-book | low-medium | medium | null | null | 11.47 | 164 | 3 | 1.83% | organic | Add 'summary' + author (Marilyn vos Savant) cues in title; add key examples | https://summaries.muthu.co/posts/decision_making_and_critical_thinking/the-power-of-logical-thinking | gsc |
| the decision book summary | decision-making | informational-book-summary | medium (Shortform, getAbstract, Actionable Books) | medium | null | null | 12.05 | 111 | 0 | 0% | organic; summary sites | Add a model-by-model table (50 models; highlight Eisenhower, Swiss Cheese, Personal Performance); unique angle vs paywalled summaries | https://summaries.muthu.co/posts/decision_making_and_critical_thinking/the-decision-book | gsc |
| the salt fix summary | health | informational-book-summary | low-medium | medium | null | null | 10.55 | 125 | 1 | 0.8% | organic | Title/meta refresh; add key claims vs evidence caveat (YMYL: add medical disclaimer and reviewer note) | https://summaries.muthu.co/posts/health_and_wellness/the-salt-fix | gsc |
| the recognitions summary | greatest-novels | informational-literary | medium (SparkNotes-style, Wikipedia) | medium | null | null | 9.49 | 85 | 0 | 0% | organic | Add plot overview, themes, characters, ending-explained sections; consolidate with bare 'the recognitions' query (87 imp, pos 13.36) on the same URL | https://summaries.muthu.co/posts/greatest_novels/the-recognitions | gsc |
| the obscene bird of night summary | greatest-novels | informational-literary | low | medium | null | null | 14.19 | 80 | 6 | 7.5% | organic | Already converting; add themes/characters sections and move up to top 10; template to other Latin American novels | https://summaries.muthu.co/posts/greatest_novels/the-obscene-bird-of-night | gsc |
| three pillars of zen summary | spirituality | informational-book-summary | low-medium | medium | null | null | 10.54 | 78 | 0 | 0% | organic | Add chapter-level takeaways + glossary (zazen, koan, satori); retitle | https://summaries.muthu.co/posts/spirituality_and_meaning/the-three-pillars-of-zen | gsc |
| the mind of the strategist summary | decision-making | informational-book-summary | low-medium | medium | null | null | 9 | 70 | 2 | 2.86% | organic | Title refresh; add 'Kenichi Ohmae 3Cs' framework block | https://summaries.muthu.co/posts/decision_making_and_critical_thinking/the-mind-of-the-strategist | gsc |
| the new rules of marriage summary | relationships | informational-book-summary | low | medium | null | null | 8.69 | 65 | 0 | 0% | organic | Title/meta refresh with Terrence Real; page-1 but zero clicks | https://summaries.muthu.co/posts/marriage_and_relationships/the-new-rules-of-marriage | gsc |
| quit like a millionaire summary | finance | informational-book-summary | medium | medium | null | null | 14.59 | 58 | 2 | 3.45% | organic | Add FIRE-related FAQ (what is FIRE, how much to retire early); internal link from wealth hub | https://summaries.muthu.co/posts/wealth_and_finance/quit-like-a-millionaire | gsc |
| patrick lencioni | leadership | navigational/author | high (author site, Wikipedia) | medium | null | null | 9.49 | 99 | 0 | 0% | organic | Strengthen author page /authors/patrick-lencioni: add bio, list of all Lencioni summaries, link to Five Dysfunctions of a Team | https://summaries.muthu.co/posts/leadership_and_influence/the-five-dysfunctions-of-a-team | gsc |
| rohinton mistry | greatest-novels | navigational/author | high | low-medium | null | null | 9.25 | 89 | 0 | 0% | organic | Create/expand author page with all Mistry titles reviewed; thin author pages (<300 words) flagged in crawl | null | gsc |
| joel greenblatt and [name] (62 query variants, 3,787 impressions combined) | finance | name-pair/entity (likely scraped co-mention) | n/a | low | null | null | ~6.9-10.6 (varied) | 3787 | 0 | 0% | none | Low-value, zero-click long tail that suggests a page lists many names beside Greenblatt. Do not chase. Check which page matches; if boilerplate, reduce name lists, and keep Greenblatt content on The Little Book That Still Beats the Market page | https://summaries.muthu.co/posts/wealth_and_finance/the-little-book-that-still-beats-the-market | gsc |
| free book summaries | hub | commercial-investigation | high (listicles, Four Minute Books, SoBrief, QuickRead) | medium | null | null | null | null | null | null | listicles; brand sites | Homepage/about: add positioning copy (free, no signup, 900+ titles, ASD-STE100 plain English) and a /how-we-write page | https://summaries.muthu.co/ | websearch_serp_inference |
| book summaries by category / nonfiction book summaries list | hub | navigational-commercial | high | medium | null | null | null | null | null | null | brand sites | Build 5-8 priority category hubs with intro copy, top picks, and reading-order | https://summaries.muthu.co/categories | websearch_serp_inference |
| blinkist alternatives free | hub | commercial | high | medium | null | null | null | null | null | null | listicles (MakeUseOf etc.) | Write 'Free Blinkist alternative' comparison page (honest scope: full-length plain-English text, no app/audio) | new page | websearch_serp_inference |
| shortform vs blinkist (and free alternative) | hub | commercial-comparison | very high (brand-owned content) | low | null | null | null | null | null | null | brand blog posts | Low priority; capture via alternatives page instead | new page | websearch_serp_inference |
| best books on leadership summaries | leadership | commercial-investigation | medium-high | medium | null | null | null | null | null | null | listicles | Leadership hub page ranking top 15 books with one-line takeaways | https://summaries.muthu.co/categories/leadership-and-influence | websearch_serp_inference |
| best value investing books summary | finance | commercial-investigation | medium-high | medium | null | null | null | null | null | null | listicles; Blinkist/Shortform pages for Greenblatt | Wealth hub plus 'value investing reading path' linking Little Book trio (Greenblatt, Common Sense Investing, Value Investing) | https://summaries.muthu.co/categories/wealth-and-finance | websearch_serp_inference |

## PAA / Questions (question-mining fallback, live PAA not visible)

| question | source_type | intent | funnel | answered_on_site | target | format |
|---|---|---|---|---|---|---|
| What is the central idea of Leading Without Authority (co-elevation)? | autocomplete_or_forum | informational | awareness | partial | https://summaries.muthu.co/posts/leadership_and_influence/leading-without-authority | paragraph + list |
| What is a pattern language and how is it used in software design? | inferred_question | informational | awareness | partial | https://summaries.muthu.co/posts/architecture_and_urban_planning/a-pattern-language | definition paragraph |
| How many patterns are in A Pattern Language? | inferred_question | informational | awareness | verify | a-pattern-language (answer: 253) | featured snippet/short answer |
| What is differentiation of self in Passionate Marriage? | inferred_question | informational | consideration | partial | https://summaries.muthu.co/posts/marriage_and_relationships/passionate-marriage | paragraph |
| What are the 50 models in The Decision Book? | inferred_question | informational | consideration | unknown | https://summaries.muthu.co/posts/decision_making_and_critical_thinking/the-decision-book | list/table |
| Is the Magic Formula in The Little Book That Beats the Market still worth using? | inferred_question | informational/commercial | consideration | unknown | https://summaries.muthu.co/posts/wealth_and_finance/the-little-book-that-still-beats-the-market | paragraph |
| Are there free alternatives to Blinkist? | autocomplete_or_forum | commercial | consideration | no | new page | listicle |
| How are the summaries on this site written (human or AI)? | inferred_question | navigational/trust | consideration | partial (about page thin) | https://summaries.muthu.co/about | paragraph |
| Is Shortform worth it compared to free summaries? | autocomplete_or_forum | commercial | decision | no | new page | comparison table |
| Are the Salt Fix claims backed by evidence? | inferred_question | informational | consideration | unknown | https://summaries.muthu.co/posts/health_and_wellness/the-salt-fix | paragraph |
| What is the ending of The Obscene Bird of Night explained? | inferred_question | informational | awareness | unknown | https://summaries.muthu.co/posts/greatest_novels/the-obscene-bird-of-night | paragraph |
| Which Patrick Lencioni book should I read first? | inferred_question | commercial | consideration | no | author page | list |

## Competitor Snapshot

Selection: Competitors named in WebSearch SERPs; not fetched

| competitor | pages | depth | proof | schema | tools/assets | pricing |
|---|---|---|---|---|---|---|
| Four Minute Books (fourminutebooks.com) | 1,200+ summaries (per listicle) | Short, ~4 min, one-page per book | Established brand, mentioned by multiple roundups | not checked | free PDFs/ newsletter (per listicles; unverified) | Free |
| SoBrief (sobrief.com) | very large directory | Text + audio, chapter-style | Frequently cited as one of the largest free sites | not checked | audio | Free |
| Shortform / Blinkist (paid) | 1,000-1,500 (Shortform) / ~6,500 (Blinkist) titles per vendor claims | Shortform deepest, with commentary/exercises; Blinkist short | App store reviews, brand | not checked | apps, audio, PDF | Paywalled (~$24/mo Shortform per a review) |
| This site | ~916 summaries across 39 categories | Full text, plain English | Author pages are thin (<300 words), about page is thin | not assessed here | none (no audio/PDF/quiz) | Free, not stated prominently |

## Content Gap Matrix

| topic | gap_type | funnel | why | format | priority | effort |
|---|---|---|---|---|---|---|
| Title/snippet optimisation for page-1 zero-click pages (pattern language, leading without authority, passionate marriage etc.) | on-page/CTR | consideration | 1,400+ impressions at pos 8.6 and 0 clicks; fastest traffic win | Rewrite title and meta; add TL;DR block | P1 | S |
| Category hubs for top 6-8 categories | architecture/hub | awareness-consideration | Category pages are unlikely to carry intro/curation; hubs capture 'best X books' queries | Hub page with intro, ranked picks, reading path | P1 | M |
| Author hub pages are thin (<300 words) | entity/content | awareness | Author queries (Lencioni, Mistry, Shane Parrish) rank pos 7-9 yet 0 clicks | Expand to bio + all summaries + links | P1 | M |
| Free-alternative/comparison page | commercial | consideration | Capture 'free Blinkist alternative' intent; pitch plain-English full text | Comparison page, honest limits | P2 | S |
| Site trust: about/how-we-write page (E-E-A-T) | trust | decision | Summaries of summaries criticism in SERPs; show method and sources | About page with method, sourcing, update policy | P2 | S |
| Model/framework tables for framework books (Decision Book, Mind of the Strategist) | depth | consideration | Differentiates from paywalled competitors | Table/list inside post | P2 | M |
| Name-pair noise (Greenblatt + executives) | cleanup/cannibalisation | n/a | 62 queries with zero clicks suggest boilerplate name lists; dilutes relevance | Audit source page; trim | P3 | S |
| Reading-path/topic bundles (value investing trio, relationships) | internal linking | consideration | Raises pages per session and spreads authority | Curated path posts | P2 | M |

## Hub/Spoke Recommendations

- **/categories/leadership-and-influence** pillar: Best Leadership Books: Summaries and Reading Order; spokes: leading-without-authority, the-five-dysfunctions-of-a-team, the-heart-of-business, the-4-disciplines-of-execution. Hub links to all, each spoke links back and to 2 peers
- **/categories/wealth-and-finance** pillar: Best Money and Investing Books: Summaries; spokes: the-little-book-that-still-beats-the-market, the-little-book-of-value-investing, the-little-book-of-common-sense-investing, quit-like-a-millionaire, smart-women-finish-rich. Value-investing sub-cluster (first three) and FIRE sub-cluster
- **/categories/decision-making-and-critical-thinking** pillar: Decision-Making Books: Frameworks Compared; spokes: the-decision-book, the-mind-of-the-strategist, the-power-of-logical-thinking. Pair with framework tables
- **/categories/marriage-and-relationships** pillar: Best Relationship Books: Summaries; spokes: passionate-marriage, love-must-be-tough, the-new-rules-of-marriage. Three spokes already show page-1 impressions
- **/categories/biographies** pillar: Best Biographies Summarised; spokes: diana-her-true-story. Needs more spokes; author alias handling
- **/categories/spirituality-and-meaning** pillar: Spiritual Classics: Summaries; spokes: autobiography-of-a-yogi, the-three-pillars-of-zen. Add glossary
- **/categories/greatest-novels** pillar: Greatest Novels: Plot, Themes and Endings Explained; spokes: the-recognitions, the-obscene-bird-of-night. Literary summary template with themes/characters

Every spoke links to hub and 2+ peers; hub links to all spokes. Category slugs in crawl use hyphens (/categories/...). Word counts are topical coverage floors, not ranking targets.

## Cannibalization
No two target rows share a URL unless variants of same query (andrew norton diana x2; the recognitions x2); keyword-discovery cannibalization_candidates not re-reviewed here
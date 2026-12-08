# GEO Findings: summaries.muthu.co (2026-12-08)
Heuristic checklist score, not a predicted citation rate.

**GEO Readiness 66/100** | Citability 72 | Structural 78 | Multi-modal 65 | Authority/Brand 45 | Technical 72

## AI crawler access (robots.txt)
Single `User-agent: *` group, Allow /, disallow /search.json and /listings.json only. OAI-SearchBot (ChatGPT Search), Claude-SearchBot, PerplexityBot: allowed. Training bots (GPTBot, ClaudeBot, CCBot, Google-Extended, Applebot-Extended, cohere-ai): allowed (policy choice). Googlebot/Applebot govern AIO/Siri: allowed. No RSL 1.0.
## llms.txt: missing (404). Low; optional, no Google ranking weight.
## Citability (passionate-marriage, mind-of-the-strategist, love-must-be-tough)
Strengths: short STE-style sentences, direct opening definition, hedged claims, Article+Book+Breadcrumb JSON-LD, full static HTML (no CSR risk), updated dates visible. Weaknesses: few H2s (passionate-marriage has one content H2), headings are not question-based, no cited external sources/stats.
## Entity clarity
Organization + Person (Muthu) with @id, AboutPage exists, but no sameAs, jobTitle or credentials; generic brand name "Book Summaries" is ambiguous.
## Search & Entity Grounding Check (WebSearch Proxy), recheck 2027-01-07
Point-in-time; varies by model/session/location.
| Query | Type | Appeared | Domain cited | Sources | Errors |
|---|---|---|---|---|---|
| passionate marriage summary Schnarch | use-case | Yes | Yes | muthu.co, goodreads, metapsychology, sheknows, norton | none |
| the mind of the strategist summary | category | Yes | Yes | muthu.co, supersummary, slideshare, princeton | none |
| love must be tough summary James Dobson key ideas | use-case | Yes | Yes | muthu.co, shortform, goodreads | none |
| quit like a millionaire summary | category | No | No | blinkist, shortform, fourminutebooks, audible, PRH | n/a |
| summaries.muthu.co book summaries | brand | No | No | ashishb, jamesclear, fourminutebooks | n/a |
Note: GSC shows "quit like a millionaire summary" at pos ~14.6; site is outranked by Blinkist/Shortform.
## Off-Site Entity Matrix
No sameAs declared; no off-site profiles found or invented. Matrix empty; fact_contradictions: none.
## Top 5 changes
1. Add sameAs (real profiles only) to Person/Organization; add jobTitle/bio (Off-Site + Codebase, 1h)
2. Add 3-5 question-style H2s with 40-60 word direct answers to templates (Codebase, 3h)
3. Add "Sources/Further reading" with publisher links to summaries (Codebase, 2h)
4. Expand /about and author pages above 300 words with methodology (Codebase/CMS, 3h)
5. Add optional /llms.txt (Codebase, 30m); consider a more distinctive brand name, e.g. "Muthu's Book Summaries" (Codebase, 1h)

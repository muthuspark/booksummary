# Agentic readiness: summaries.muthu.co (checked 2026-12-08)

- Lighthouse Agentic Browsing: unavailable. PSI HTTP 429 quota (mobile and desktop). Rerun with an API key.
- Agent-UX heuristic: 100/100, complete (122 named links, 0 unnamed interactive, 43 landmarks, 0 buttons, 0 forms). Separate from Lighthouse.
- Server rendering: pass (1171 words without JS). robots.txt 200. Unknown URLs return real 404.
- Access policy: training: allowed (no named group, falls to `*`); search: allowed; user-triggered: allowed (no blocks; Claude-User honours robots, Perplexity-User/Google-Agent generally ignore).
- Disallow: /search.json, /listings.json only.

## Findings
- P1 (low): no llms.txt (404). Draft: fixes/03-llms.txt (removed unstable Random link and TODO section from the generated draft; draft's category list is partial, 28 of 36 shown).
- P1 (low): no Content-Signal (draft standard, checked 2026-09-23; Google ignores). Draft: fixes/03-robots.txt uses ai-train=no as placeholder, owner must decide.
- Info: no Markdown delivery (opportunity, no ranking promise).
- Info: no WebMCP (draft, W3C CG), no ai-catalog.json (draft; path returns 503), no other /.well-known docs. WebMCP irrelevant: no forms or transactions.
- Note: page was rendered without the Chromium sandbox (Ubuntu blocks unprivileged user namespaces).

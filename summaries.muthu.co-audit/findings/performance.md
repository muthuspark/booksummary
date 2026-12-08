# Performance findings (LAB data only)
Source: local Lighthouse 13.5.0, one run per page/strategy; PSI keyless was rate-limited. No CrUX/field data exists here; none is claimed. Only category scores were extracted, so LCP/TBT/CLS values are not reported.

| Page | Mobile | Desktop |
|---|---|---|
| Home | 92 | 100 |
| /posts/architecture_and_urban_planning/a-pattern-language/ | 81 | 100 |
| /posts/greatest_novels/1984/ | 96 | 100 |

Overall score: 82/100 (lab-derived, penalized for cache TTL and font/hero issues).
Measured: TTFB ~47 ms (Fastly), gzip HTML 9-18 KB, max-age=600 on everything, logo.png 168 KB, a-pattern-language hero 104/268/596 KB at 480/800/1254w, 1984 hero 62 KB.

## Findings
- MEDIUM P1: large-hero article scores 81 on mobile; 596 KB hero. Cap widths, recompress/AVIF.
- MEDIUM P2: render-blocking Google Fonts CSS for Crimson Text (4 styles). Self-host latin woff2, preload, trim variants.
- MEDIUM P3: max-age=600 even on hashed assets (GitHub Pages limit). Use CDN with long TTL.
- LOW P4: 168 KB logo.png as favicon.
- LOW P5: async gtag third party.
- LOW P6: 36 sized lazy thumbnails on home, fine.
- INFO P7: strengths: low TTFB, HTTP/2, webp+srcset, dimensions set, fetchpriority hero, deferred JS. No Brotli.
CLS risk low (dimensions set); INP risk low (minimal JS), TBT not measured.

# AGENTS.md — Mac mini Deal Radar

## Project

Single-file HTML app (`index.html`, no dependencies, no build step) that judges
used Mac mini listings: filter out out-of-stock listings (ghost inventory)
first, then compare in-stock prices against real transaction-price lines, rank
true deals, and explain each verdict in one line. "Only true deals" may
legitimately show empty — better empty than ghost.

Built for the GeeksforGeeks x OpenAI Build with Codex workshop (26 Dec 2026).
Demo data is real price-watch records from 23–25 Dec 2026 (JD Paipai /
Aihuishou), not live listings. See `README.md` for the deal lines and
`EVIDENCE.md` for the workshop prompt and problem statement.

## How Codex / AI assistance was used

- **Planning**: broke the problem into stock-first filtering, transaction-price
  comparison, ranking, and one-line verdicts before writing code.
- **Implementation**: generated the single-file app (dark UI, Chinese labels)
  from the prompt recorded in `EVIDENCE.md`.
- **Verification**: checked the demo verdicts against the source records —
  the ¥2,799 M4 16+256 and ¥2,199 M2 16+512 listings were out of stock and
  must be filtered as ghost inventory; in-stock Aihuishou M2 units are
  "in stock but not cheap"; the M6 line is 10% below the ¥6,419.50 median
  (¥5,778). Data errors found during review were corrected before publishing.
- **Documentation**: README and evidence pack written alongside the code.

## Development conventions

- Keep it a single self-contained `index.html`: inline CSS/JS, no external
  dependencies, no build step. It must run by opening the file in a browser
  and as a static GitHub Pages site.
- Stock status is checked before price. Never report an out-of-stock listing
  as a deal, however cheap.
- Deal lines come from real transaction prices, not listing medians (except
  the M6 line, which is median-based and labelled as such). When a line
  changes, update `index.html`, `README.md`, and this file together.
- Demo data must stay honest: label records with their source and date, never
  present stale records as live listings, and never invent prices or stock.
- Every listing gets a one-line verdict explaining why it passed or failed.
- UI labels in Chinese, dark theme, readable at mobile width.
- Verify before committing: open the page, check the ghost listings are
  filtered, check "only true deals" can be empty, and confirm no console
  errors.

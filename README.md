# Mac mini Deal Radar

I kept getting alerted to cheap Mac minis that were already sold out. This radar checks stock first, then compares against real transaction prices, so it never reports a ghost deal.

## How it works
1. Filter out out-of-stock listings (ghost inventory) first.
2. Compare in-stock prices against real transaction-price lines:
   - M4 16+256 < ¥3,300
   - M2 16+256 < ¥2,700
   - M2 16+512 < ¥3,000
   - M6 16+256 at least 10% below median (¥5,778 line)
3. Rank true deals and explain each verdict in one line.

Demo data: real price-watch records from 23-25 Dec 2026 (JD Paipai / Aihuishou), not live listings. The ¥2,799 M4 and ¥2,199 M2 listings were out of stock and are filtered as ghost inventory; in-stock Aihuishou M2 units are judged "in stock but not cheap". Clicking "only true deals" shows empty - by design: better empty than ghost.

## Run
Open `index.html` in any browser. Single file, no dependencies.

Built for GeeksforGeeks x OpenAI Build with Codex workshop, 26 Dec 2026.

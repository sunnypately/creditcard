# Card Optimizer

A single-file credit card benefits tracker and purchase optimizer.

## What it does

- **Purchase Optimizer** — type what you're buying ("dinner at a steakhouse", "Costco gas", "flight to Tokyo") and get the optimal card recommended, with alternatives ranked by effective cents-per-dollar value
- **All Cards** — full benefit and earning rate breakdown for 8 cards (Amex Platinum 2025 refresh, Amex Gold 2026 refresh, Chase Freedom Unlimited, Amazon Prime Visa, Citi Custom Cash, Costco Anywhere Visa, Southwest Rapid Rewards, Fidelity 2%)
- **Quarterly Calendar** — tracks Resy, Lululemon, hotel, and other quarterly/semi-annual credits with use-by deadlines, highlighting the current quarter
- **Cheat Sheet** — 26-row category-to-card lookup with strategic footnotes (MR vs cash valuation, Companion Pass mechanics, etc.)

## Deploy to GitHub Pages

1. Create a new repo on GitHub (e.g. `card-optimizer`)
2. Upload `index.html` to the repo root
3. Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/ (root)` → Save
4. Site lives at `https://<your-username>.github.io/card-optimizer/`

That's it. Single static HTML file, no build step, no dependencies (fonts load from Google Fonts CDN).

## Editing card data

All card data lives in the `CARDS` array near the top of the `<script>` tag. Each card has:
- `rewards` — earning rate categories
- `benefits` — annual credits and perks
- `useWhen` — one-line strategic summary

The optimizer logic is in the `optimize(query)` function below — each category is a regex-matched block that pushes candidate cards with a `valueCpp` (cents-per-dollar value) used for ranking.

## Notes

- Card data current as of May 2026
- MR points valued at ~2cpp (premium travel redemption)
- RR points valued at ~1.4cpp
- Cash-back valued at 1cpp
- Not financial advice

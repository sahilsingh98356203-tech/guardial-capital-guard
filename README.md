# GUARDIAL — Capital Protection Tools

Paper-only crypto risk-management tools built by Sahil, a 3rd-year BTech student.

GUARDIAL does **not** predict price, does **not** place orders, and does **not** connect to any exchange account. It answers a different question: *given my account, my limits, and today's market range, is this trade sized safely — or should I stop?*

## Live site

**https://sahilsingh98356203-tech.github.io/guardial-capital-guard/**

## Live tools

- **Capital Guard** (`capital-guard.html`) — "Can I open this trade?" Daily/weekly/monthly loss limits, max open risk, leverage cap, cooldown/lock, mandatory trade reason, gate log, paper journal, habit review and weekly review. Ships with self-tests in the file.
- **Risk Terminal** (`risk-terminal.html`) — today's range band, position sizer, "will normal noise hit my stop?" table, paper book, correlated book stress test, and a 14-day report card.
- **Landing page** (`index.html`) — links both tools.

## How it works

- Single-file HTML/CSS/JS. No build step, no backend, no dependencies to install.
- Public Binance market data only (`data-api.binance.vision`, public futures premium/liquidation streams).
- No API keys, no login, no live orders. Paper positions, journal and settings stay in your browser's `localStorage`.
- Clearing browser storage erases the paper book/journal and bypasses local limits — this is a guard, not an unbreakable lock.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://127.0.0.1:8000
```

## Deploy with GitHub Pages

1. Push this folder to a GitHub repository (files at the repo root).
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Choose branch `main`, folder `/ (root)`, and save.
4. The site appears at `https://<username>.github.io/<repo>/`.

## Disclaimer

Educational and research use only. Not financial advice, not a signal service, and not a guarantee against losses. Range/stop statistics describe past behaviour and do not guarantee future results. Never trade money you cannot afford to lose.

## Status

Research-stage project. No verified trading edge is claimed. Current goal: validate whether traders actually use the guard weekly to avoid oversized, emotional, and limit-breaking trades.

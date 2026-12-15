# GUARDIAL — Capital Protection & Evidence Tools

Paper-only crypto risk-management and signal-evaluation tools built by Sahil, a 3rd-year BTech student.

GUARDIAL does **not** predict price, does **not** place orders, and does **not** connect to any exchange account. It answers different questions: *given my account, my limits, and today's market range, is this trade sized safely — or should I stop?* And: *does this alert actually predict anything, after costs?*

## Live site

**https://sahilsingh98356203-tech.github.io/guardial-capital-guard/**

## Live tools

- **Capital Guard** (`capital-guard.html`) — "Can I open this trade?" Daily/weekly/monthly loss limits, max open risk, leverage cap, cooldown/lock, mandatory trade reason, gate log, paper journal, habit review and weekly review. Ships with self-tests in the file.
- **Risk Terminal** (`risk-terminal.html`) — today's range band, position sizer, "will normal noise hit my stop?" table, paper book, correlated book stress test, and a 14-day report card.
- **Sovereign Alert Evaluation Log** (`sovereign-eval.html`) — "Does this alert actually predict anything?" Append-only alert log with outcomes finalized from Binance public candle closes at pre-registered horizons (+15m/+1h/+4h/+24h), net of 0.22% round-trip costs, hit rate with Wilson confidence interval, market base-rate comparison, and a verdict that stays at INSUFFICIENT EVIDENCE until the data earns more. Opens with 4 real example alerts (Dec 2026): hits 2/4, mean net −0.04% per alert at +4h — no edge claimed. Ships with self-tests in the file.
- **Landing page** (`index.html`) — links all tools.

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

Research-stage project. No verified trading edge is claimed — the evaluation log currently says INSUFFICIENT EVIDENCE about its own alerts, which is the point. Current goals: validate whether traders actually use the guard weekly to avoid oversized, emotional, and limit-breaking trades, and accumulate enough finalized alerts (30+ over 10+ days, both sides) for the evaluation verdict to mean something.

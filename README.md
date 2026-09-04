# Wealth

A personal net worth tracker that runs on your phone. One HTML file, no build step, no accounts, no server. Data stays in your browser.

## What it tracks

- **Net worth** = assets − liabilities, with change since your last snapshot.
- **Liquid runway** = liquid assets ÷ monthly spend (months you could live without income).
- **Savings rate** = (income − spend) ÷ income.
- **Allocation vs target** per category (Cash, Investments, Retirement, Property, Crypto, Business, Other) with drift in percentage points and currency.
- **Monthly snapshots** and a net worth line over time.

## Install on your phone

1. Enable GitHub Pages for this repo: Settings → Pages → Source: `main` branch, root folder.
2. Open `https://<your-user>.github.io/cash-flow/` on your phone.
3. Add to home screen:
   - iPhone Safari: Share → Add to Home Screen.
   - Android Chrome: menu → Install app.

It works offline after the first load.

You can also open `index.html` straight from disk on a laptop. Everything works except the offline cache.

## Monthly ritual

1. Open Holdings and update each value (5 minutes).
2. Open Overview and tap **Take snapshot**.
3. Read the drift column. Anything more than ±5 points off target is your next allocation decision.
4. Settings → Export JSON, and keep the file somewhere safe. This is your only backup.

## Data

Stored under the `wealth.v1` key in `localStorage`. Export produces a JSON file you can re-import on any device. Clearing browser data deletes it, so export after every snapshot.

## Files

- `index.html` – the whole app (markup, styles, logic).
- `manifest.json` – makes it installable.
- `sw.js` – offline cache. Bump `CACHE` in it when you change `index.html` so installed phones refresh.
- `icon.svg` – home screen icon.

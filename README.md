# MarketLab V3

Educational app to **learn investing** and practice process with **paper trades**.

Not a broker. Not investment advice. No real money.

## What you learn

**Investing core**
- Investing vs trading
- Emergency fund and time horizon
- Compounding (interactive long-term growth demo)
- Diversification, index funds / ETFs, costs
- Asset allocation mix demo (stocks vs bonds/cash-like)
- Common investing mistakes (chase performance, panic selling, ignoring fees…)
- Uncertainty: plans still have ugly years

**Practice desk (optional)**
- Paper trades on stocks, ETFs, crypto, forex (mostly synthetic data)
- Live public crypto ticker (Coinbase) optional
- Charts, SMA/EMA, volume, support/resistance zones
- Position sizing & risk/reward helpers
- Trade journal, strategy review, replay & demo backtest

## Run locally

```bash
# quick preview
open index.html

# for PWA install + offline cache, serve over localhost/HTTPS
npx serve .
# or
python -m http.server 8080
```

## GitHub Pages

1. Push these files to a repo root (or `/docs`).
2. Enable **Pages** from the main branch.
3. Open the HTTPS URL; optionally Install as an app.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Full app |
| `manifest.webmanifest` | PWA |
| `sw.js` | Offline shell |
| `icon.svg` | Icon |
| `README.md` | This file |

## Data limits

- Default prices are **synthetic**.
- Crypto can use Coinbase’s public ticker WebSocket.
- Stocks/ETFs/forex need a **secure backend** for real quotes (placeholder in Settings). Never put private API keys in a public frontend.

## Disclaimer

MarketLab is for education only. Illustrative returns and paper P/L are not evidence you will profit in live markets. Do your own research and consider professional advice for real money decisions.

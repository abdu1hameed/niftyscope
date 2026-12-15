# Niftyscope 📈

**Niftyscope — daily Indian market research.**

A self-updating research dashboard for the Indian stock market. Every trading day it collects NSE data, news and
investor flows, writes a short plain-English brief of the day, and publishes everything as a static website on Vercel.
No server to run and nothing to keep switched on.

**Live:** https://niftyscope-tau.vercel.app

> For learning only. Nothing here is investment advice or a buy/sell recommendation.

## What's on the page

| Section | What it shows |
|---|---|
| **Weekend edition** | Sat & Sun only: a weekend brief, the week's key news by topic and an **IPO watch** with open, upcoming and recently listed main-board IPOs |
| **Today's brief** | ~150-word summary of the day, written by an AI model when a key is set, otherwise from rules |
| **What changed** | Nifty, breadth zone, VIX, PCR, sector quadrant moves and swing-list changes vs the previous session |
| **Snapshot** | Nifty, Bank Nifty, Nifty 500, India VIX, USD-INR, Brent, gold, US futures, Asia + floor-pivot levels |
| **Nifty 50 heatmap** | Every Nifty 50 stock grouped by industry, sized by market value, coloured by the day's change |
| **Money flows** | FPI/FII/DII flows with a calendar heatmap, F&O positioning, delivery spikes, top movers, F&O ban list, results calendar |
| **Breadth** | 0–100 health score for the Nifty 500, % of stocks above 20/50/200-DMA, 52-week highs vs lows |
| **Sector rotation** | Rotation chart of NSE sector indices with 4-week trails, plus Leading / Improving / Weakening / Lagging lists |
| **Options** | Nifty & Bank Nifty PCR, max pain, call/put OI walls, expected range to expiry |
| **Swing screener** | Trend-template candidates with entry, stop, risk % and 2R target (study material) |
| **Corporate actions** | Splits, bonuses, demergers and rights issues with their price effect |
| **News** | Headlines from free RSS feeds, tagged by topic |
| **ⓘ explainers** | Market terms (PCR, max pain, breadth, delivery %, FII positioning…) explained in plain English |

## How it works

```
GitHub Actions (Mon–Fri)               data/<date>/*.json            Vercel
  8:15 PM IST  full run     ───────▶   pulse, breadth, sectors, ───▶  site/ (static HTML + JS)
 11:15 PM IST  news + brief            options, swing, heatmap,       reads the JSON in the browser
  8:30 AM IST  news + brief + global   participant_oi, news, summary
               prices (US close, Asia)

(Sat & Sun)                            data/weekend/<Saturday>/
 10:00 AM Sat  weekend     ───────▶    news (7 days), ipo,      ───▶  "Weekend edition" at the top,
  6:00 PM Sun  weekend                 summary                        until Monday's first update
```

1. The **Timekeeper** workflow wakes every 30 minutes and starts **Daily market data** at the right IST time.
2. `pipeline/run_daily.py` runs every data step and writes `data/<IST date>/`. Each step runs on its own, so a
   failing source only blanks its own section.
3. The workflow commits the new JSON. Vercel sees the push and redeploys the site automatically.
4. `vercel.json` serves `site/index.html` at `/`, and the page reads the JSON files under `/data/`.

- **Data:** NSE archives & public APIs, Yahoo Finance, public RSS feeds — all free, no API keys
- **Brief:** Groq or OpenRouter models if `GROQ_API_KEY` / `OPENROUTER_API_KEY` repo secrets are set; otherwise
  the brief is written from rules, so no secret is required
- **History:** each day is kept in `data/<date>/`, so any past day can be opened from the date picker

## Run it locally

Needs [uv](https://docs.astral.sh/uv/):

```bash
uv run pipeline/run_daily.py
```

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765/site/

| Path | What |
|---|---|
| `pipeline/run_daily.py` | Runs every step, writes `data/<IST date>/` and `status.json` |
| `pipeline/scripts/` | NSE pulse, breadth, sector rotation, option chain and swing screener scripts |
| `pipeline/participant_oi.py` · `heatmap.py` · `levels.py` · `news.py` · `summarize.py` | F&O positioning · Nifty 50 heatmap · pivots · headlines · brief |
| `pipeline/ipo.py` | IPO watch from NSE (weekend edition) |
| `state/` | Flow and participant-OI history |
| `site/` | The dashboard (`index.html`, `app.js`, `style.css`) |
| `.github/workflows/` | `daily.yml` (data updates), `timekeeper.yml` (timing), `check-sources.yml` |
| `vercel.json` | Static hosting on Vercel |

## License

Code is [MIT](LICENSE). See the LICENSE file for copyright notices. Market data in `data/`
and `state/` comes from NSE, Yahoo Finance and news publishers and remains subject to their terms.

## Disclaimer

Data is provisional and may be delayed or wrong; sources can change or block access without notice. This project is
for education. It is not investment advice, and the author is not a SEBI-registered adviser.

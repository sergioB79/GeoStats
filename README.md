# GeoStats : WallPaper via Wallpaper Engine

> Your own intelligence terminal. 27 sources. One command. Zero cloud.

**Node.js 22+ · License: AGPL-3.0 · Based on [Crucix](https://github.com/calesthio/Crucix) by calesthio**

---

GeoStats is a full-screen intelligence dashboard built on top of Crucix. It pulls satellite fire detection, flight tracking, radiation monitoring, satellite constellation tracking, economic indicators, live market prices, conflict data, sanctions lists, and social sentiment from 27 open-source intelligence feeds — in parallel, every 15 minutes — and renders everything in a locked viewport HUD with no scrolling required.

Designed to run as a live desktop wallpaper via Wallpaper Engine (Web Wallpaper type, pointed at `http://localhost:3117`). Everything fits the screen. Nothing overflows.

---
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/edf7d74f-a456-42a0-a1ee-2e2ae95410d8" />

---
## What's Different from Crucix

GeoStats is a substantial redesign of the original Crucix dashboard. The data pipeline and source architecture are unchanged — all credit for that goes to [calesthio](https://github.com/calesthio/Crucix). What changed:

- **Blue/amber color theme** — replaces the original green/teal palette with a high-contrast intelligence terminal aesthetic
- **Locked viewport layout** — the entire dashboard fits within the visible screen at all times; no scroll, no overflow, designed for passive ambient display
- **New topbar market ticker** — live price strip across the top of the screen for indexes, crypto, energy, and commodities
- **Restructured 3-column layout** — left column for OSINT and alerts, center for globe/map and risk gauges, right column for market data and space watch
- **Delta sidebar** — persistent sweep delta panel showing what changed since the last cycle, always visible without needing to scroll
- **OSINT modal** — Telegram intelligence feed opens in an overlay rather than taking up panel space
- **Bug fix** — resolved a `??` operator issue affecting VIX data rendering

---

## Wallpaper Engine Setup

1. Start the server: `npm run dev`
2. Open Wallpaper Engine → Create Wallpaper → Web
3. Set URL to `http://localhost:3117`
4. Set to run on startup if you want it always live

The dashboard auto-refreshes via SSE every 15 minutes. No manual interaction needed.

---

## Quick Start

```bash
# 1. Clone
git clone https://github.com/sergioB79/GeoStats.git
cd geostats

# 2. Install dependencies
npm install

# 3. Configure
cp .env.example .env
# Add your API keys (see below)

# 4. Start
npm run dev
```

Dashboard opens at `http://localhost:3117`.

If `npm run dev` exits silently, run Node directly:

```bash
node --trace-warnings server.mjs
```

Or run the diagnostic script:

```bash
node diag.mjs
```

**Requires Node.js 22+**

---

## API Keys

### Recommended (free, high value)

| Key | Source | Notes |
|-----|--------|-------|
| `FRED_API_KEY` | [fred.stlouisfed.org](https://fred.stlouisfed.org) | Economic indicators — yield curve, CPI, M2 |
| `FIRMS_MAP_KEY` | [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov) | Satellite fire/thermal detection |
| `EIA_API_KEY` | [api.eia.gov](https://api.eia.gov) | WTI/Brent crude, natural gas, inventories |

### Optional

| Key | Source |
|-----|--------|
| `ACLED_EMAIL` + `ACLED_PASSWORD` | Armed conflict events |
| `AISSTREAM_API_KEY` | Maritime AIS vessel tracking |
| `ADSB_API_KEY` | Unfiltered flight tracking (RapidAPI) |

### LLM (optional)

Set `LLM_PROVIDER` to `anthropic`, `openai`, `gemini`, or `codex`.

| Provider | Key | Model |
|----------|-----|-------|
| anthropic | `LLM_API_KEY` | claude-sonnet-4-6 |
| openai | `LLM_API_KEY` | gpt-4o |
| gemini | `LLM_API_KEY` | gemini-pro |
| codex | none | via `npx @openai/codex login` |

### Telegram / Discord

See the original [Crucix README](https://github.com/calesthio/Crucix) for full bot setup instructions — the configuration is identical.

---

## Data Sources (27)

Unchanged from Crucix. See the [original README](https://github.com/calesthio/Crucix) for the full source table.

**Tier 1 — OSINT & Geopolitical:** GDELT, OpenSky, NASA FIRMS, Maritime/AIS, Safecast, ACLED, ReliefWeb, WHO, OFAC, OpenSanctions, ADS-B Exchange

**Tier 2 — Economic & Financial:** FRED, US Treasury, BLS, EIA, GSCPI, USAspending, UN Comtrade

**Tier 3 — Environment, Social, SIGINT:** NOAA/NWS, EPA RadNet, USPTO Patents, Bluesky, Reddit, Telegram, KiwiSDR

**Tier 4 — Space:** CelesTrak

**Tier 5 — Markets:** Yahoo Finance

Zero API keys needed to run. 18+ sources require no authentication.

---

## npm Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `npm run dev` | `node --trace-warnings server.mjs` | Start dashboard |
| `npm run sweep` | `node apis/briefing.mjs` | Single sweep to stdout |
| `npm run inject` | `node dashboard/inject.mjs` | Inject data into static HTML |
| `npm run diag` | `node diag.mjs` | Diagnostics |

---

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3117` | Server port |
| `REFRESH_INTERVAL_MINUTES` | `15` | Sweep interval |
| `LLM_PROVIDER` | `disabled` | LLM provider |
| `LLM_API_KEY` | — | API key |
| `TELEGRAM_BOT_TOKEN` | `disabled` | Telegram alerts |
| `TELEGRAM_CHAT_ID` | — | Your chat ID |
| `DISCORD_BOT_TOKEN` | `disabled` | Discord alerts |
| `DISCORD_CHANNEL_ID` | — | Discord channel |

Delta thresholds configurable in `crucix.config.mjs`.

---

## Troubleshooting

**Silent exit on `npm run dev`**
Run `node --trace-warnings server.mjs` directly — npm can swallow errors on Windows PowerShell.

**Empty dashboard on first load**
Normal. First sweep takes 30–60 seconds across 27 sources. Dashboard populates automatically.

**Source errors**
Expected for sources without API keys. Check the Source Integrity panel in the dashboard.

**Port conflict**
```powershell
netstat -ano | findstr 3117
taskkill /F /PID <pid>
```

---

## Attribution

GeoStats is a fork of [Crucix](https://github.com/calesthio/Crucix) by [calesthio](https://github.com/calesthio), licensed under AGPL-3.0.

The full data pipeline, source architecture, LLM integration, alert system, and bot infrastructure are the work of the original author. GeoStats modifies only the dashboard frontend and fixes one rendering bug. All credit for the intelligence engine goes to calesthio.

---

## License

AGPL-3.0 — same as the original. If you distribute a modified version, the source must remain open.

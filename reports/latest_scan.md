## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-11-26 18:46:09`
- **India VIX:** `16.83`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-11-26` | `2026-11-26` |
| **Spot / 20-DMA** | `25,884.50` (ABOVE 20-DMA: `24,724.30`) | `63,535.30` (ABOVE 20-DMA: `59,683.78`) |
| **Intraday Benchmark** | `25,875.15` (TWAP) | `63,754.21` (TWAP) |
| **CLV / Day Body / Late Surge** | `62.5%` / `+0.04%` / `+0.17%` | `26.2%` / `-0.52%` / `-0.06%` |
| **Heavyweight Sync** | `62.3%` | `41.5%` |
| **BTST Score & Signal** | **`+54.0 / 100`** — MODERATE BTST (Bullish) | **`-15.1 / 100`** — NO TRADE / NEUTRAL |
| **Paper Trade Structure** | Bull Call Debit Spread (25900/26200 CE) (`111.82` pts) | Stay in Cash (no directional edge) (`0.00` pts) |
| **Stop-Loss** | Break below 3:00-3:30 PM Low (25,884.50) | - |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap open | - |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 63%`, `RELIANCE: 87%`, `ICICIBANK: 14%`, `INFY: 94%`, `TCS: 100%`, `AXISBANK: 16%`, `SBIN: 29%`, `KOTAKBANK: 84%`
- **Bank Nifty:** `HDFCBANK: 63%`, `ICICIBANK: 14%`, `SBIN: 29%`, `AXISBANK: 16%`, `KOTAKBANK: 84%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `134` sessions (`134` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `85` (`26W / 59L`, **30.59%** win rate)
- **Cumulative Option P&L:** **`₹-59,759.70`** (`-6.15%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-11-25 | Nifty 50 | +54.5 | Bull Call Debit Spread (25800/26150 CE) | 25,819.25 | 25,873.20 | +0.21% | ₹+684.26 | +6.75% | WIN |
| 2026-11-25 | Bank Nifty | +20.1 | Stay in Cash (no directional edge) | 63,703.25 | 63,869.05 | +0.26% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-23 | Nifty 50 | -36.0 | Bear Put Debit Spread (25350/25050 PE) | 25,349.65 | 25,658.35 | +1.22% | ₹-6,431.56 | -78.21% | LOSS |
| 2026-11-23 | Bank Nifty | -37.6 | Bear Put Debit Spread (62600/61300 PE) | 62,585.35 | 63,408.60 | +1.32% | ₹-5,745.57 | -40.12% | LOSS |
| 2026-11-20 | Nifty 50 | +52.2 | Bull Call Debit Spread (25800/26100 CE) | 25,800.60 | 25,929.15 | +0.50% | ₹+2,043.81 | +23.85% | WIN |
| 2026-11-20 | Bank Nifty | +53.1 | Bull Call Debit Spread (64600/66300 CE) | 64,635.20 | 65,003.70 | +0.57% | ₹+2,841.85 | +14.76% | WIN |
| 2026-11-19 | Nifty 50 | +55.9 | Slightly ITM Call (25400 CE) | 25,514.30 | 25,367.90 | -0.57% | ₹-8,480.46 | -47.11% | LOSS |
| 2026-11-19 | Bank Nifty | +59.3 | Slightly ITM Call (62500 CE) | 63,063.00 | 62,648.65 | -0.66% | ₹-9,644.28 | -26.63% | LOSS |
| 2026-11-18 | Nifty 50 | -14.1 | Stay in Cash (no directional edge) | 25,227.95 | 25,186.80 | -0.16% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-18 | Bank Nifty | -2.3 | Stay in Cash (no directional edge) | 62,038.65 | 62,060.75 | +0.04% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-17 | Nifty 50 | -4.1 | Stay in Cash (no directional edge) | 25,387.40 | 25,323.15 | -0.25% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-17 | Bank Nifty | +50.0 | Slightly ITM Call (61700 CE) | 62,273.25 | 62,231.75 | -0.07% | ₹-2,996.19 | -8.26% | LOSS |
| 2026-11-16 | Nifty 50 | +63.1 | Slightly ITM Call (25150 CE) | 25,291.10 | 25,277.30 | -0.05% | ₹-2,775.24 | -14.52% | LOSS |
| 2026-11-16 | Bank Nifty | +62.2 | Slightly ITM Call (61000 CE) | 61,575.90 | 61,561.00 | -0.02% | ₹-1,987.83 | -5.56% | LOSS |
| 2026-11-13 | Nifty 50 | +43.9 | Bull Call Debit Spread (25150/25450 CE) | 25,144.30 | 25,206.15 | +0.25% | ₹-690.37 | -8.34% | LOSS |

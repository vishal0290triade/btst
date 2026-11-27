## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-11-27 18:43:11`
- **India VIX:** `16.55`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-11-27` | `2026-11-27` |
| **Spot / 20-DMA** | `25,607.20` (ABOVE 20-DMA: `24,869.72`) | `63,040.90` (ABOVE 20-DMA: `60,122.46`) |
| **Intraday Benchmark** | `25,713.50` (TWAP) | `63,350.70` (TWAP) |
| **CLV / Day Body / Late Surge** | `12.0%` / `-0.90%` / `-0.27%` | `8.3%` / `-0.47%` / `-0.34%` |
| **Heavyweight Sync** | `13.9%` | `9.0%` |
| **BTST Score & Signal** | **`-42.2 / 100`** — MODERATE STBT (Bearish) | **`-49.2 / 100`** — MODERATE STBT (Bearish) |
| **Paper Trade Structure** | Bear Put Debit Spread (25600/25350 PE) (`92.88` pts) | Bear Put Debit Spread (63000/61800 PE) (`428.81` pts) |
| **Stop-Loss** | Break above 3:00-3:30 PM High (25,628.60) | Break above 3:00-3:30 PM High (63,152.30) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap-down open | Book 50-100% at 9:15-9:20 AM gap-down open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 10%`, `RELIANCE: 37%`, `ICICIBANK: 18%`, `INFY: 0%`, `TCS: 12%`, `AXISBANK: 0%`, `SBIN: 1%`, `KOTAKBANK: 1%`
- **Bank Nifty:** `HDFCBANK: 10%`, `ICICIBANK: 18%`, `SBIN: 1%`, `AXISBANK: 0%`, `KOTAKBANK: 1%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `136` sessions (`136` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `86` (`26W / 60L`, **30.23%** win rate)
- **Cumulative Option P&L:** **`₹-61,763.58`** (`-6.33%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-11-26 | Nifty 50 | +54.0 | Bull Call Debit Spread (25900/26250 CE) | 25,884.50 | 25,839.25 | -0.17% | ₹-2,003.88 | -21.23% | LOSS |
| 2026-11-26 | Bank Nifty | -15.1 | Stay in Cash (no directional edge) | 63,535.30 | 63,339.85 | -0.31% | ₹+0.00 | +0.00% | NO_TRADE |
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

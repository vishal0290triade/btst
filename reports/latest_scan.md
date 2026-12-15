## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-15 12:31:05`
- **India VIX:** `14.55`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-15` | `2026-12-15` |
| **Spot / 20-DMA** | `25,925.15` (ABOVE 20-DMA: `25,748.49`) | `64,119.25` (ABOVE 20-DMA: `63,733.03`) |
| **Intraday Benchmark** | `25,891.30` (TWAP) | `64,205.52` (TWAP) |
| **CLV / Day Body / Late Surge** | `46.9%` / `-0.35%` / `+0.00%` | `19.0%` / `-0.52%` / `+0.00%` |
| **Heavyweight Sync** | `44.4%` | `39.9%` |
| **BTST Score & Signal** | **`+30.9 / 100`** — MODERATE BTST (Bullish) | **`-17.6 / 100`** — NO TRADE / NEUTRAL |
| **Paper Trade Structure** | Bull Call Debit Spread (25950/26200 CE) (`92.29` pts) | Stay in Cash (no directional edge) (`0.00` pts) |
| **Stop-Loss** | Break below 3:00-3:30 PM Low (25,815.45) | - |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap open | - |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 41%`, `RELIANCE: 11%`, `ICICIBANK: 42%`, `INFY: 81%`, `TCS: 93%`, `AXISBANK: 53%`, `SBIN: 55%`, `KOTAKBANK: 4%`
- **Bank Nifty:** `HDFCBANK: 41%`, `ICICIBANK: 42%`, `SBIN: 55%`, `AXISBANK: 53%`, `KOTAKBANK: 4%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `158` sessions (`156` settled, `2` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `101` (`30W / 71L`, **29.70%** win rate)
- **Cumulative Option P&L:** **`₹-91,982.05`** (`-7.36%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-15 | Nifty 50 | +30.9 | Bull Call Debit Spread (25950/26200 CE) | 25,925.15 | - | - | - | - | OPEN |
| 2026-12-15 | Bank Nifty | -17.6 | Stay in Cash (no directional edge) | 64,119.25 | - | - | - | - | NO_TRADE_OPEN |
| 2026-12-11 | Nifty 50 | +45.0 | Bull Call Debit Spread (25900/26200 CE) | 25,921.80 | 25,989.15 | +0.26% | ₹+42.47 | +0.48% | WIN |
| 2026-12-11 | Bank Nifty | +53.5 | Bull Call Debit Spread (64600/66100 CE) | 64,552.90 | 64,626.55 | +0.11% | ₹-440.26 | -2.63% | LOSS |
| 2026-12-10 | Nifty 50 | -41.6 | Bear Put Debit Spread (25700/25500 PE) | 25,719.45 | 25,590.35 | -0.50% | ₹+1,968.19 | +35.86% | WIN |
| 2026-12-10 | Bank Nifty | -46.7 | Slightly ITM Put (64800 PE) | 63,869.55 | 63,531.55 | -0.53% | ₹+5,605.43 | +15.66% | WIN |
| 2026-12-09 | Nifty 50 | +55.3 | Slightly ITM Call (25850 CE) | 25,963.35 | 25,899.80 | -0.24% | ₹-5,130.80 | -29.65% | LOSS |
| 2026-12-09 | Bank Nifty | +44.4 | Slightly ITM Call (63800 CE) | 64,295.95 | 64,102.45 | -0.30% | ₹-5,649.88 | -16.72% | LOSS |
| 2026-12-08 | Nifty 50 | -27.3 | Stay in Cash (no directional edge) | 25,935.35 | 25,923.50 | -0.05% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-08 | Bank Nifty | -34.1 | Slightly ITM Put (65100 PE) | 64,155.65 | 64,196.70 | +0.06% | ₹-3,081.66 | -8.38% | LOSS |
| 2026-12-07 | Nifty 50 | +90.3 | Slightly ITM Call (25800 CE) | 25,921.20 | 25,883.30 | -0.15% | ₹-4,117.12 | -22.70% | LOSS |
| 2026-12-07 | Bank Nifty | +86.7 | Slightly ITM Call (63700 CE) | 64,265.60 | 64,271.85 | +0.01% | ₹-2,007.07 | -5.57% | LOSS |
| 2026-12-04 | Nifty 50 | +27.7 | Stay in Cash (no directional edge) | 25,698.90 | 25,726.90 | +0.11% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-04 | Bank Nifty | +47.4 | Bull Call Debit Spread (64100/65700 CE) | 64,118.75 | 64,194.50 | +0.12% | ₹-488.40 | -2.70% | LOSS |
| 2026-12-03 | Nifty 50 | +31.1 | Bull Call Debit Spread (25650/25950 CE) | 25,648.50 | 25,677.65 | +0.11% | ₹+69.89 | +0.83% | WIN |

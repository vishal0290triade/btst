## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-15 01:35:59`
- **India VIX:** `14.85`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-14` | `2026-12-14` |
| **Spot / 20-DMA** | `25,931.50` (ABOVE 20-DMA: `25,716.79`) | `64,391.65` (ABOVE 20-DMA: `63,605.86`) |
| **Intraday Benchmark** | `25,879.28` (TWAP) | `64,186.43` (TWAP) |
| **CLV / Day Body / Late Surge** | `54.0%` / `-0.22%` / `+0.37%` | `63.9%` / `-0.36%` / `+0.43%` |
| **Heavyweight Sync** | `52.6%` | `63.0%` |
| **BTST Score & Signal** | **`+52.3 / 100`** — MODERATE BTST (Bullish) | **`+63.5 / 100`** — STRONG BTST (Bullish) |
| **Paper Trade Structure** | Bull Call Debit Spread (25950/26250 CE) (`106.65` pts) | Slightly ITM Call (63800 CE) (`1208.95` pts) |
| **Stop-Loss** | Break below 3:00-3:30 PM Low (25,832.60) | Break below 3:00-3:30 PM Low (64,116.85) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap open | Book 50-100% at 9:15-9:20 AM gap open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 67%`, `RELIANCE: 38%`, `ICICIBANK: 76%`, `INFY: 37%`, `TCS: 28%`, `AXISBANK: 24%`, `SBIN: 53%`, `KOTAKBANK: 70%`
- **Bank Nifty:** `HDFCBANK: 67%`, `ICICIBANK: 76%`, `SBIN: 53%`, `AXISBANK: 24%`, `KOTAKBANK: 70%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `156` sessions (`156` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `101` (`30W / 71L`, **29.70%** win rate)
- **Cumulative Option P&L:** **`₹-91,982.05`** (`-7.36%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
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
| 2026-12-03 | Bank Nifty | -8.0 | Stay in Cash (no directional edge) | 63,275.70 | 63,284.50 | +0.01% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-02 | Nifty 50 | -17.3 | Stay in Cash (no directional edge) | 25,603.50 | 25,779.85 | +0.69% | ₹+0.00 | +0.00% | NO_TRADE |

## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-16 20:26:35`
- **India VIX:** `14.58`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-16` | `2026-12-16` |
| **Spot / 20-DMA** | `25,666.70` (BELOW 20-DMA: `25,761.23`) | `63,250.95` (BELOW 20-DMA: `63,780.04`) |
| **Intraday Benchmark** | `25,727.39` (TWAP) | `63,361.01` (TWAP) |
| **CLV / Day Body / Late Surge** | `12.0%` / `-0.48%` / `-0.10%` | `19.2%` / `-0.90%` / `-0.16%` |
| **Heavyweight Sync** | `30.5%` | `38.1%` |
| **BTST Score & Signal** | **`-69.3 / 100`** — STRONG STBT (Bearish) | **`-64.1 / 100`** — STRONG STBT (Bearish) |
| **Paper Trade Structure** | Slightly ITM Put (25850 PE) (`252.81` pts) | Slightly ITM Put (64200 PE) (`1202.40` pts) |
| **Stop-Loss** | Break above 3:00-3:30 PM High (25,691.80) | Break above 3:00-3:30 PM High (63,344.75) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap-down open | Book 50-100% at 9:15-9:20 AM gap-down open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 89%`, `RELIANCE: 5%`, `ICICIBANK: 0%`, `INFY: 28%`, `TCS: 0%`, `AXISBANK: 20%`, `SBIN: 1%`, `KOTAKBANK: 41%`
- **Bank Nifty:** `HDFCBANK: 89%`, `ICICIBANK: 0%`, `SBIN: 1%`, `AXISBANK: 20%`, `KOTAKBANK: 41%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `160` sessions (`158` settled, `2` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `102` (`30W / 72L`, **29.41%** win rate)
- **Cumulative Option P&L:** **`₹-95,123.25`** (`-7.74%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-16 | Nifty 50 | -15.3 | Stay in Cash (no directional edge) | 25,755.40 | - | - | - | - | NO_TRADE_OPEN |
| 2026-12-16 | Bank Nifty | -52.8 | Slightly ITM Put (64400 PE) | 63,473.65 | - | - | - | - | OPEN |
| 2026-12-15 | Nifty 50 | +30.9 | Bull Call Debit Spread (25950/26200 CE) | 25,925.15 | 25,791.15 | -0.52% | ₹-3,141.20 | -45.38% | LOSS |
| 2026-12-15 | Bank Nifty | -17.6 | Stay in Cash (no directional edge) | 64,119.25 | 63,828.50 | -0.45% | ₹+0.00 | +0.00% | NO_TRADE |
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

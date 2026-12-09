## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-09 22:56:14`
- **India VIX:** `14.43`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-09` | `2026-12-09` |
| **Spot / 20-DMA** | `25,963.35` (ABOVE 20-DMA: `25,623.09`) | `64,295.95` (ABOVE 20-DMA: `63,132.41`) |
| **Intraday Benchmark** | `25,926.02` (TWAP) | `64,251.29` (TWAP) |
| **CLV / Day Body / Late Surge** | `61.1%` / `+0.15%` / `+0.27%` | `53.1%` / `+0.15%` / `+0.24%` |
| **Heavyweight Sync** | `58.5%` | `46.0%` |
| **BTST Score & Signal** | **`+55.3 / 100`** — STRONG BTST (Bullish) | **`+44.4 / 100`** — MODERATE BTST (Bullish) |
| **Paper Trade Structure** | Slightly ITM Call (25850 CE) (`230.74` pts) | Slightly ITM Call (63800 CE) (`1126.43` pts) |
| **Stop-Loss** | Break below 3:00-3:30 PM Low (25,902.55) | Break below 3:00-3:30 PM Low (64,140.30) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap open | Book 50-100% at 9:15-9:20 AM gap open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 52%`, `RELIANCE: 96%`, `ICICIBANK: 40%`, `INFY: 83%`, `TCS: 27%`, `AXISBANK: 13%`, `SBIN: 53%`, `KOTAKBANK: 69%`
- **Bank Nifty:** `HDFCBANK: 52%`, `ICICIBANK: 40%`, `SBIN: 53%`, `AXISBANK: 13%`, `KOTAKBANK: 69%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `150` sessions (`150` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `95` (`27W / 68L`, **28.42%** win rate)
- **Cumulative Option P&L:** **`₹-88,377.20`** (`-7.86%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-08 | Nifty 50 | -27.3 | Stay in Cash (no directional edge) | 25,935.35 | 25,923.50 | -0.05% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-08 | Bank Nifty | -34.1 | Slightly ITM Put (65100 PE) | 64,155.65 | 64,196.70 | +0.06% | ₹-3,081.66 | -8.38% | LOSS |
| 2026-12-07 | Nifty 50 | +90.3 | Slightly ITM Call (25800 CE) | 25,921.20 | 25,883.30 | -0.15% | ₹-4,117.12 | -22.70% | LOSS |
| 2026-12-07 | Bank Nifty | +86.7 | Slightly ITM Call (63700 CE) | 64,265.60 | 64,271.85 | +0.01% | ₹-2,007.07 | -5.57% | LOSS |
| 2026-12-04 | Nifty 50 | +27.7 | Stay in Cash (no directional edge) | 25,698.90 | 25,726.90 | +0.11% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-04 | Bank Nifty | +47.4 | Bull Call Debit Spread (64100/65700 CE) | 64,118.75 | 64,194.50 | +0.12% | ₹-488.40 | -2.70% | LOSS |
| 2026-12-03 | Nifty 50 | +31.1 | Bull Call Debit Spread (25650/25950 CE) | 25,648.50 | 25,677.65 | +0.11% | ₹+69.89 | +0.83% | WIN |
| 2026-12-03 | Bank Nifty | -8.0 | Stay in Cash (no directional edge) | 63,275.70 | 63,284.50 | +0.01% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-02 | Nifty 50 | -17.3 | Stay in Cash (no directional edge) | 25,603.50 | 25,779.85 | +0.69% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-02 | Bank Nifty | -11.7 | Stay in Cash (no directional edge) | 63,441.45 | 64,036.60 | +0.94% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-30 | Nifty 50 | +59.2 | Bull Call Debit Spread (26150/26500 CE) | 26,150.55 | 26,031.70 | -0.45% | ₹-3,459.64 | -36.04% | LOSS |
| 2026-11-30 | Bank Nifty | +60.9 | Bull Call Debit Spread (64800/66500 CE) | 64,787.15 | 64,362.15 | -0.66% | ₹-4,323.15 | -22.76% | LOSS |
| 2026-11-27 | Nifty 50 | -42.2 | Bear Put Debit Spread (25600/25350 PE) | 25,607.20 | 25,765.95 | +0.62% | ₹-5,241.70 | -74.80% | LOSS |
| 2026-11-27 | Bank Nifty | -49.2 | Bear Put Debit Spread (63000/61800 PE) | 63,040.90 | 63,527.85 | +0.77% | ₹-3,964.77 | -30.60% | LOSS |
| 2026-11-26 | Nifty 50 | +54.0 | Bull Call Debit Spread (25900/26250 CE) | 25,884.50 | 25,839.25 | -0.17% | ₹-2,003.88 | -21.23% | LOSS |

## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-11-30 20:08:17`
- **India VIX:** `16.16`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-11-30` | `2026-11-30` |
| **Spot / 20-DMA** | `26,150.55` (ABOVE 20-DMA: `25,030.41`) | `64,787.15` (ABOVE 20-DMA: `60,616.33`) |
| **Intraday Benchmark** | `25,896.22` (TWAP) | `63,991.42` (TWAP) |
| **CLV / Day Body / Late Surge** | `100.0%` / `+1.49%` / `+0.85%` | `100.0%` / `+1.98%` / `+1.42%` |
| **Heavyweight Sync** | `77.9%` | `84.2%` |
| **BTST Score & Signal** | **`+59.2 / 100`** — STRONG BTST (Bullish) | **`+60.9 / 100`** — STRONG BTST (Bullish) |
| **Paper Trade Structure** | Bull Call Debit Spread (26150/26450 CE) (`114.85` pts) | Bull Call Debit Spread (64800/66400 CE) (`605.05` pts) |
| **Stop-Loss** | Break below 3:00-3:30 PM Low (25,933.80) | Break below 3:00-3:30 PM Low (64,037.70) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap open | Book 50-100% at 9:15-9:20 AM gap open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 100%`, `RELIANCE: 56%`, `ICICIBANK: 100%`, `INFY: 74%`, `TCS: 69%`, `AXISBANK: 16%`, `SBIN: 100%`, `KOTAKBANK: 52%`
- **Bank Nifty:** `HDFCBANK: 100%`, `ICICIBANK: 100%`, `SBIN: 100%`, `AXISBANK: 16%`, `KOTAKBANK: 52%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `138` sessions (`138` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `88` (`26W / 62L`, **29.55%** win rate)
- **Cumulative Option P&L:** **`₹-70,970.05`** (`-7.38%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-11-27 | Nifty 50 | -42.2 | Bear Put Debit Spread (25600/25350 PE) | 25,607.20 | 25,765.95 | +0.62% | ₹-5,241.70 | -74.80% | LOSS |
| 2026-11-27 | Bank Nifty | -49.2 | Bear Put Debit Spread (63000/61800 PE) | 63,040.90 | 63,527.85 | +0.77% | ₹-3,964.77 | -30.60% | LOSS |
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

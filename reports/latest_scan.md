## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-04 10:21:17`
- **India VIX:** `15.58`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-04` | `2026-12-04` |
| **Spot / 20-DMA** | `25,714.40` (ABOVE 20-DMA: `25,463.45`) | `63,889.90` (ABOVE 20-DMA: `62,315.15`) |
| **Intraday Benchmark** | `25,649.62` (TWAP) | `63,387.64` (TWAP) |
| **CLV / Day Body / Late Surge** | `95.3%` / `+0.14%` / `+0.00%` | `95.5%` / `+0.96%` / `+0.00%` |
| **Heavyweight Sync** | `75.4%` | `92.5%` |
| **BTST Score & Signal** | **`+72.4 / 100`** — STRONG BTST (Bullish) | **`+79.3 / 100`** — STRONG BTST (Bullish) |
| **Paper Trade Structure** | Bull Call Debit Spread (25700/26000 CE) (`116.76` pts) | Bull Call Debit Spread (63900/65500 CE) (`596.86` pts) |
| **Stop-Loss** | Break below 3:00-3:30 PM Low (25,457.15) | Break below 3:00-3:30 PM Low (62,618.45) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap open | Book 50-100% at 9:15-9:20 AM gap open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 86%`, `RELIANCE: 25%`, `ICICIBANK: 96%`, `INFY: 69%`, `TCS: 82%`, `AXISBANK: 99%`, `SBIN: 100%`, `KOTAKBANK: 89%`
- **Bank Nifty:** `HDFCBANK: 86%`, `ICICIBANK: 96%`, `SBIN: 100%`, `AXISBANK: 99%`, `KOTAKBANK: 89%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `144` sessions (`144` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `91` (`27W / 64L`, **29.67%** win rate)
- **Cumulative Option P&L:** **`₹-78,682.95`** (`-7.77%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-03 | Nifty 50 | +31.1 | Bull Call Debit Spread (25650/25950 CE) | 25,648.50 | 25,677.65 | +0.11% | ₹+69.89 | +0.83% | WIN |
| 2026-12-03 | Bank Nifty | -8.0 | Stay in Cash (no directional edge) | 63,275.70 | 63,284.50 | +0.01% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-02 | Nifty 50 | -17.3 | Stay in Cash (no directional edge) | 25,603.50 | 25,779.85 | +0.69% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-02 | Bank Nifty | -11.7 | Stay in Cash (no directional edge) | 63,441.45 | 64,036.60 | +0.94% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-30 | Nifty 50 | +59.2 | Bull Call Debit Spread (26150/26500 CE) | 26,150.55 | 26,031.70 | -0.45% | ₹-3,459.64 | -36.04% | LOSS |
| 2026-11-30 | Bank Nifty | +60.9 | Bull Call Debit Spread (64800/66500 CE) | 64,787.15 | 64,362.15 | -0.66% | ₹-4,323.15 | -22.76% | LOSS |
| 2026-11-27 | Nifty 50 | -42.2 | Bear Put Debit Spread (25600/25350 PE) | 25,607.20 | 25,765.95 | +0.62% | ₹-5,241.70 | -74.80% | LOSS |
| 2026-11-27 | Bank Nifty | -49.2 | Bear Put Debit Spread (63000/61800 PE) | 63,040.90 | 63,527.85 | +0.77% | ₹-3,964.77 | -30.60% | LOSS |
| 2026-11-26 | Nifty 50 | +54.0 | Bull Call Debit Spread (25900/26250 CE) | 25,884.50 | 25,839.25 | -0.17% | ₹-2,003.88 | -21.23% | LOSS |
| 2026-11-26 | Bank Nifty | -15.1 | Stay in Cash (no directional edge) | 63,535.30 | 63,339.85 | -0.31% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-25 | Nifty 50 | +54.5 | Bull Call Debit Spread (25800/26150 CE) | 25,819.25 | 25,873.20 | +0.21% | ₹+684.26 | +6.75% | WIN |
| 2026-11-25 | Bank Nifty | +20.1 | Stay in Cash (no directional edge) | 63,703.25 | 63,869.05 | +0.26% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-23 | Nifty 50 | -36.0 | Bear Put Debit Spread (25350/25050 PE) | 25,349.65 | 25,658.35 | +1.22% | ₹-6,431.56 | -78.21% | LOSS |
| 2026-11-23 | Bank Nifty | -37.6 | Bear Put Debit Spread (62600/61300 PE) | 62,585.35 | 63,408.60 | +1.32% | ₹-5,745.57 | -40.12% | LOSS |
| 2026-11-20 | Nifty 50 | +52.2 | Bull Call Debit Spread (25800/26100 CE) | 25,800.60 | 25,929.15 | +0.50% | ₹+2,043.81 | +23.85% | WIN |

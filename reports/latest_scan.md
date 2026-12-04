## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-04 23:50:07`
- **India VIX:** `15.06`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-04` | `2026-12-04` |
| **Spot / 20-DMA** | `25,698.90` (ABOVE 20-DMA: `25,462.67`) | `64,118.75` (ABOVE 20-DMA: `62,326.59`) |
| **Intraday Benchmark** | `25,704.58` (TWAP) | `63,965.80` (TWAP) |
| **CLV / Day Body / Late Surge** | `70.0%` / `+0.08%` / `+0.07%` | `85.5%` / `+1.32%` / `+0.21%` |
| **Heavyweight Sync** | `70.2%` | `72.4%` |
| **BTST Score & Signal** | **`+27.7 / 100`** — NO TRADE / NEUTRAL | **`+47.4 / 100`** — MODERATE BTST (Bullish) |
| **Paper Trade Structure** | Stay in Cash (no directional edge) (`0.00` pts) | Bull Call Debit Spread (64100/65700 CE) (`600.56` pts) |
| **Stop-Loss** | - | Break below 3:00-3:30 PM Low (64,118.75) |
| **Morning Exit** | - | Book 50-100% at 9:15-9:20 AM gap open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 62%`, `RELIANCE: 80%`, `ICICIBANK: 88%`, `INFY: 58%`, `TCS: 56%`, `AXISBANK: 69%`, `SBIN: 71%`, `KOTAKBANK: 69%`
- **Bank Nifty:** `HDFCBANK: 62%`, `ICICIBANK: 88%`, `SBIN: 71%`, `AXISBANK: 69%`, `KOTAKBANK: 69%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `146` sessions (`144` settled, `2` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `91` (`27W / 64L`, **29.67%** win rate)
- **Cumulative Option P&L:** **`₹-78,682.95`** (`-7.77%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-04 | Nifty 50 | +27.7 | Stay in Cash (no directional edge) | 25,698.90 | - | - | - | - | NO_TRADE_OPEN |
| 2026-12-04 | Bank Nifty | +47.4 | Bull Call Debit Spread (64100/65700 CE) | 64,118.75 | - | - | - | - | OPEN |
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

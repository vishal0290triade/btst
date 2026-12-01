## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-02 03:29:30`
- **India VIX:** `16.16`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-01` | `2026-12-01` |
| **Spot / 20-DMA** | `25,893.25` (ABOVE 20-DMA: `25,172.42`) | `64,168.05` (ABOVE 20-DMA: `61,090.39`) |
| **Intraday Benchmark** | `25,933.43` (TWAP) | `64,300.98` (TWAP) |
| **CLV / Day Body / Late Surge** | `13.6%` / `-0.53%` / `-0.11%` | `23.1%` / `-0.30%` / `-0.19%` |
| **Heavyweight Sync** | `43.6%` | `42.0%` |
| **BTST Score & Signal** | **`-23.5 / 100`** — NO TRADE / NEUTRAL | **`-21.6 / 100`** — NO TRADE / NEUTRAL |
| **Paper Trade Structure** | Stay in Cash (no directional edge) (`0.00` pts) | Stay in Cash (no directional edge) (`0.00` pts) |
| **Stop-Loss** | - | - |
| **Morning Exit** | - | - |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 50%`, `RELIANCE: 6%`, `ICICIBANK: 29%`, `INFY: 70%`, `TCS: 97%`, `AXISBANK: 70%`, `SBIN: 5%`, `KOTAKBANK: 63%`
- **Bank Nifty:** `HDFCBANK: 50%`, `ICICIBANK: 29%`, `SBIN: 5%`, `AXISBANK: 70%`, `KOTAKBANK: 63%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `140` sessions (`140` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `90` (`26W / 64L`, **28.89%** win rate)
- **Cumulative Option P&L:** **`₹-78,752.84`** (`-7.87%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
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
| 2026-11-20 | Bank Nifty | +53.1 | Bull Call Debit Spread (64600/66300 CE) | 64,635.20 | 65,003.70 | +0.57% | ₹+2,841.85 | +14.76% | WIN |
| 2026-11-19 | Nifty 50 | +55.9 | Slightly ITM Call (25400 CE) | 25,514.30 | 25,367.90 | -0.57% | ₹-8,480.46 | -47.11% | LOSS |
| 2026-11-19 | Bank Nifty | +59.3 | Slightly ITM Call (62500 CE) | 63,063.00 | 62,648.65 | -0.66% | ₹-9,644.28 | -26.63% | LOSS |
| 2026-11-18 | Nifty 50 | -14.1 | Stay in Cash (no directional edge) | 25,227.95 | 25,186.80 | -0.16% | ₹+0.00 | +0.00% | NO_TRADE |

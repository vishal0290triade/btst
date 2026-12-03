## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-03 17:30:34`
- **India VIX:** `15.31`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-03` | `2026-12-03` |
| **Spot / 20-DMA** | `25,648.50` (ABOVE 20-DMA: `25,375.76`) | `63,275.70` (ABOVE 20-DMA: `61,916.34`) |
| **Intraday Benchmark** | `25,601.51` (TWAP) | `63,288.99` (TWAP) |
| **CLV / Day Body / Late Surge** | `49.5%` / `-0.51%` / `+0.16%` | `30.0%` / `-1.19%` / `+0.18%` |
| **Heavyweight Sync** | `26.3%` | `30.8%` |
| **BTST Score & Signal** | **`+31.1 / 100`** — MODERATE BTST (Bullish) | **`-8.0 / 100`** — NO TRADE / NEUTRAL |
| **Paper Trade Structure** | Bull Call Debit Spread (25650/25950 CE) (`111.86` pts) | Stay in Cash (no directional edge) (`0.00` pts) |
| **Stop-Loss** | Break below 3:00-3:30 PM Low (25,567.80) | - |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap open | - |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 39%`, `RELIANCE: 17%`, `ICICIBANK: 24%`, `INFY: 20%`, `TCS: 21%`, `AXISBANK: 22%`, `SBIN: 13%`, `KOTAKBANK: 52%`
- **Bank Nifty:** `HDFCBANK: 39%`, `ICICIBANK: 24%`, `SBIN: 13%`, `AXISBANK: 22%`, `KOTAKBANK: 52%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `144` sessions (`142` settled, `2` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `90` (`26W / 64L`, **28.89%** win rate)
- **Cumulative Option P&L:** **`₹-78,752.84`** (`-7.87%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-03 | Nifty 50 | +31.1 | Bull Call Debit Spread (25650/25950 CE) | 25,648.50 | - | - | - | - | OPEN |
| 2026-12-03 | Bank Nifty | -8.0 | Stay in Cash (no directional edge) | 63,275.70 | - | - | - | - | NO_TRADE_OPEN |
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

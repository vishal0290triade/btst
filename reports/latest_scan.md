## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-28 18:03:59`
- **India VIX:** `12.94`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-28` | `2026-12-28` |
| **Spot / 20-DMA** | `25,390.65` (BELOW 20-DMA: `25,731.74`) | `63,391.75` (BELOW 20-DMA: `63,774.69`) |
| **Intraday Benchmark** | `25,304.02` (TWAP) | `63,063.83` (TWAP) |
| **CLV / Day Body / Late Surge** | `100.0%` / `+0.44%` / `+0.31%` | `98.7%` / `+0.82%` / `+0.31%` |
| **Heavyweight Sync** | `72.9%` | `77.7%` |
| **BTST Score & Signal** | **`+45.7 / 100`** — MODERATE BTST (Bullish) | **`+46.8 / 100`** — MODERATE BTST (Bullish) |
| **Paper Trade Structure** | Bull Call Debit Spread (25400/25650 CE) (`92.04` pts) | Slightly ITM Call (62900 CE) (`1041.70` pts) |
| **Stop-Loss** | Break below 3:00-3:30 PM Low (25,331.15) | Break below 3:00-3:30 PM Low (63,306.30) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap open | Book 50-100% at 9:15-9:20 AM gap open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 60%`, `RELIANCE: 53%`, `ICICIBANK: 79%`, `INFY: 73%`, `TCS: 100%`, `AXISBANK: 87%`, `SBIN: 100%`, `KOTAKBANK: 91%`
- **Bank Nifty:** `HDFCBANK: 60%`, `ICICIBANK: 79%`, `SBIN: 100%`, `AXISBANK: 87%`, `KOTAKBANK: 91%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `172` sessions (`172` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `111` (`32W / 79L`, **28.83%** win rate)
- **Cumulative Option P&L:** **`₹-106,595.06`** (`-7.76%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-24 | Nifty 50 | -61.5 | Slightly ITM Put (25450 PE) | 25,280.40 | 25,280.05 | -0.00% | ₹-4,043.36 | -24.15% | LOSS |
| 2026-12-24 | Bank Nifty | -36.6 | Slightly ITM Put (63800 PE) | 62,977.10 | 62,878.80 | -0.16% | ₹-370.73 | -1.20% | LOSS |
| 2026-12-23 | Nifty 50 | +35.6 | Bull Call Debit Spread (25550/25800 CE) | 25,526.00 | 25,490.45 | -0.14% | ₹-1,415.11 | -21.28% | LOSS |
| 2026-12-23 | Bank Nifty | +31.9 | Slightly ITM Call (62500 CE) | 62,990.50 | 62,902.10 | -0.14% | ₹-3,597.70 | -11.51% | LOSS |
| 2026-12-22 | Nifty 50 | +17.5 | Stay in Cash (no directional edge) | 25,465.20 | 25,406.20 | -0.23% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-22 | Bank Nifty | +21.1 | Stay in Cash (no directional edge) | 62,739.00 | 62,603.55 | -0.22% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-21 | Nifty 50 | -65.1 | Slightly ITM Put (25700 PE) | 25,562.55 | 25,570.90 | +0.03% | ₹-1,872.01 | -11.85% | LOSS |
| 2026-12-21 | Bank Nifty | -51.5 | Slightly ITM Put (63800 PE) | 62,906.95 | 62,898.05 | -0.01% | ₹-929.91 | -2.80% | LOSS |
| 2026-12-18 | Nifty 50 | -4.6 | Stay in Cash (no directional edge) | 25,728.55 | 25,730.15 | +0.01% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-18 | Bank Nifty | +48.6 | Bull Call Debit Spread (63900/65300 CE) | 63,909.60 | 63,796.15 | -0.18% | ₹-2,246.03 | -14.06% | LOSS |
| 2026-12-17 | Nifty 50 | +26.0 | Stay in Cash (no directional edge) | 25,660.25 | 25,709.60 | +0.19% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-17 | Bank Nifty | +20.7 | Stay in Cash (no directional edge) | 63,579.75 | 63,697.20 | +0.18% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-16 | Nifty 50 | -69.3 | Slightly ITM Put (25850 PE) | 25,666.70 | 25,596.20 | -0.27% | ₹+2,482.13 | +13.26% | WIN |
| 2026-12-16 | Bank Nifty | -64.1 | Slightly ITM Put (64200 PE) | 63,250.95 | 63,175.45 | -0.12% | ₹+520.91 | +1.46% | WIN |
| 2026-12-15 | Nifty 50 | +30.9 | Bull Call Debit Spread (25950/26200 CE) | 25,925.15 | 25,791.15 | -0.52% | ₹-3,141.20 | -45.38% | LOSS |

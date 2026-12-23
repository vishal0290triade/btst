## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-23 16:29:32`
- **India VIX:** `13.07`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-23` | `2026-12-23` |
| **Spot / 20-DMA** | `25,526.00` (BELOW 20-DMA: `25,790.47`) | `62,990.50` (BELOW 20-DMA: `63,833.27`) |
| **Intraday Benchmark** | `25,416.94` (TWAP) | `62,660.99` (TWAP) |
| **CLV / Day Body / Late Surge** | `100.0%` / `+0.47%` / `+0.07%` | `95.2%` / `+0.62%` / `-0.03%` |
| **Heavyweight Sync** | `70.3%` | `77.4%` |
| **BTST Score & Signal** | **`+35.6 / 100`** — MODERATE BTST (Bullish) | **`+31.9 / 100`** — MODERATE BTST (Bullish) |
| **Paper Trade Structure** | Bull Call Debit Spread (25550/25800 CE) (`88.68` pts) | Slightly ITM Call (62500 CE) (`1042.29` pts) |
| **Stop-Loss** | Break below 3:00-3:30 PM Low (25,425.55) | Break below 3:00-3:30 PM Low (62,773.70) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap open | Book 50-100% at 9:15-9:20 AM gap open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 94%`, `RELIANCE: 96%`, `ICICIBANK: 72%`, `INFY: 25%`, `TCS: 14%`, `AXISBANK: 59%`, `SBIN: 100%`, `KOTAKBANK: 36%`
- **Bank Nifty:** `HDFCBANK: 94%`, `ICICIBANK: 72%`, `SBIN: 100%`, `AXISBANK: 59%`, `KOTAKBANK: 36%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `168` sessions (`168` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `107` (`32W / 75L`, **29.91%** win rate)
- **Cumulative Option P&L:** **`₹-97,168.16`** (`-7.51%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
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
| 2026-12-15 | Bank Nifty | -17.6 | Stay in Cash (no directional edge) | 64,119.25 | 63,828.50 | -0.45% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-11 | Nifty 50 | +45.0 | Bull Call Debit Spread (25900/26200 CE) | 25,921.80 | 25,989.15 | +0.26% | ₹+42.47 | +0.48% | WIN |
| 2026-12-11 | Bank Nifty | +53.5 | Bull Call Debit Spread (64600/66100 CE) | 64,552.90 | 64,626.55 | +0.11% | ₹-440.26 | -2.63% | LOSS |
| 2026-12-10 | Nifty 50 | -41.6 | Bear Put Debit Spread (25700/25500 PE) | 25,719.45 | 25,590.35 | -0.50% | ₹+1,968.19 | +35.86% | WIN |

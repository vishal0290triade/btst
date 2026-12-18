## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-18 21:26:11`
- **India VIX:** `13.39`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-18` | `2026-12-18` |
| **Spot / 20-DMA** | `25,728.55` (BELOW 20-DMA: `25,793.56`) | `63,909.60` (ABOVE 20-DMA: `63,899.43`) |
| **Intraday Benchmark** | `25,723.27` (TWAP) | `63,736.77` (TWAP) |
| **CLV / Day Body / Late Surge** | `67.2%` / `+0.07%` / `-0.20%` | `84.3%` / `+0.33%` / `-0.06%` |
| **Heavyweight Sync** | `44.1%` | `38.0%` |
| **BTST Score & Signal** | **`-4.6 / 100`** — NO TRADE / NEUTRAL | **`+48.6 / 100`** — MODERATE BTST (Bullish) |
| **Paper Trade Structure** | Stay in Cash (no directional edge) (`0.00` pts) | Bull Call Debit Spread (63900/65300 CE) (`532.32` pts) |
| **Stop-Loss** | - | Break below 3:00-3:30 PM Low (63,909.60) |
| **Morning Exit** | - | Book 50-100% at 9:15-9:20 AM gap open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 60%`, `RELIANCE: 31%`, `ICICIBANK: 0%`, `INFY: 52%`, `TCS: 100%`, `AXISBANK: 0%`, `SBIN: 100%`, `KOTAKBANK: 37%`
- **Bank Nifty:** `HDFCBANK: 60%`, `ICICIBANK: 0%`, `SBIN: 100%`, `AXISBANK: 0%`, `KOTAKBANK: 37%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `164` sessions (`162` settled, `2` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `104` (`32W / 72L`, **30.77%** win rate)
- **Cumulative Option P&L:** **`₹-92,120.21`** (`-7.45%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-18 | Nifty 50 | -4.6 | Stay in Cash (no directional edge) | 25,728.55 | - | - | - | - | NO_TRADE_OPEN |
| 2026-12-18 | Bank Nifty | +48.6 | Bull Call Debit Spread (63900/65300 CE) | 63,909.60 | - | - | - | - | OPEN |
| 2026-12-17 | Nifty 50 | +26.0 | Stay in Cash (no directional edge) | 25,660.25 | 25,709.60 | +0.19% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-17 | Bank Nifty | +20.7 | Stay in Cash (no directional edge) | 63,579.75 | 63,697.20 | +0.18% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-16 | Nifty 50 | -69.3 | Slightly ITM Put (25850 PE) | 25,666.70 | 25,596.20 | -0.27% | ₹+2,482.13 | +13.26% | WIN |
| 2026-12-16 | Bank Nifty | -64.1 | Slightly ITM Put (64200 PE) | 63,250.95 | 63,175.45 | -0.12% | ₹+520.91 | +1.46% | WIN |
| 2026-12-15 | Nifty 50 | +30.9 | Bull Call Debit Spread (25950/26200 CE) | 25,925.15 | 25,791.15 | -0.52% | ₹-3,141.20 | -45.38% | LOSS |
| 2026-12-15 | Bank Nifty | -17.6 | Stay in Cash (no directional edge) | 64,119.25 | 63,828.50 | -0.45% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-11 | Nifty 50 | +45.0 | Bull Call Debit Spread (25900/26200 CE) | 25,921.80 | 25,989.15 | +0.26% | ₹+42.47 | +0.48% | WIN |
| 2026-12-11 | Bank Nifty | +53.5 | Bull Call Debit Spread (64600/66100 CE) | 64,552.90 | 64,626.55 | +0.11% | ₹-440.26 | -2.63% | LOSS |
| 2026-12-10 | Nifty 50 | -41.6 | Bear Put Debit Spread (25700/25500 PE) | 25,719.45 | 25,590.35 | -0.50% | ₹+1,968.19 | +35.86% | WIN |
| 2026-12-10 | Bank Nifty | -46.7 | Slightly ITM Put (64800 PE) | 63,869.55 | 63,531.55 | -0.53% | ₹+5,605.43 | +15.66% | WIN |
| 2026-12-09 | Nifty 50 | +55.3 | Slightly ITM Call (25850 CE) | 25,963.35 | 25,899.80 | -0.24% | ₹-5,130.80 | -29.65% | LOSS |
| 2026-12-09 | Bank Nifty | +44.4 | Slightly ITM Call (63800 CE) | 64,295.95 | 64,102.45 | -0.30% | ₹-5,649.88 | -16.72% | LOSS |
| 2026-12-08 | Nifty 50 | -27.3 | Stay in Cash (no directional edge) | 25,935.35 | 25,923.50 | -0.05% | ₹+0.00 | +0.00% | NO_TRADE |

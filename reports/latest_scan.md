## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-21 16:45:47`
- **India VIX:** `13.61`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-21` | `2026-12-21` |
| **Spot / 20-DMA** | `25,562.55` (BELOW 20-DMA: `25,781.65`) | `62,906.95` (BELOW 20-DMA: `63,813.01`) |
| **Intraday Benchmark** | `25,580.54` (TWAP) | `63,133.36` (TWAP) |
| **CLV / Day Body / Late Surge** | `13.1%` / `-0.65%` / `+0.07%` | `2.7%` / `-1.39%` / `-0.03%` |
| **Heavyweight Sync** | `23.3%` | `13.4%` |
| **BTST Score & Signal** | **`-65.1 / 100`** — STRONG STBT (Bearish) | **`-51.5 / 100`** — MODERATE STBT (Bearish) |
| **Paper Trade Structure** | Slightly ITM Put (25700 PE) (`212.95` pts) | Slightly ITM Put (63800 PE) (`1116.90` pts) |
| **Stop-Loss** | Break above 3:00-3:30 PM High (25,578.10) | Break above 3:00-3:30 PM High (62,998.55) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap-down open | Book 50-100% at 9:15-9:20 AM gap-down open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 0%`, `RELIANCE: 36%`, `ICICIBANK: 7%`, `INFY: 51%`, `TCS: 42%`, `AXISBANK: 15%`, `SBIN: 18%`, `KOTAKBANK: 60%`
- **Bank Nifty:** `HDFCBANK: 0%`, `ICICIBANK: 7%`, `SBIN: 18%`, `AXISBANK: 15%`, `KOTAKBANK: 60%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `164` sessions (`164` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `105` (`32W / 73L`, **30.48%** win rate)
- **Cumulative Option P&L:** **`₹-94,366.24`** (`-7.51%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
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
| 2026-12-10 | Bank Nifty | -46.7 | Slightly ITM Put (64800 PE) | 63,869.55 | 63,531.55 | -0.53% | ₹+5,605.43 | +15.66% | WIN |
| 2026-12-09 | Nifty 50 | +55.3 | Slightly ITM Call (25850 CE) | 25,963.35 | 25,899.80 | -0.24% | ₹-5,130.80 | -29.65% | LOSS |
| 2026-12-09 | Bank Nifty | +44.4 | Slightly ITM Call (63800 CE) | 64,295.95 | 64,102.45 | -0.30% | ₹-5,649.88 | -16.72% | LOSS |
| 2026-12-08 | Nifty 50 | -27.3 | Stay in Cash (no directional edge) | 25,935.35 | 25,923.50 | -0.05% | ₹+0.00 | +0.00% | NO_TRADE |

## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-29 17:15:44`
- **India VIX:** `13.10`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-29` | `2026-12-29` |
| **Spot / 20-DMA** | `25,274.85` (BELOW 20-DMA: `25,687.95`) | `62,849.75` (BELOW 20-DMA: `63,677.82`) |
| **Intraday Benchmark** | `25,258.47` (TWAP) | `62,939.92` (TWAP) |
| **CLV / Day Body / Late Surge** | `46.3%` / `-0.29%` / `+0.39%` | `31.4%` / `-0.95%` / `+0.22%` |
| **Heavyweight Sync** | `40.8%` | `31.7%` |
| **BTST Score & Signal** | **`+3.9 / 100`** — NO TRADE / NEUTRAL | **`-45.2 / 100`** — MODERATE STBT (Bearish) |
| **Paper Trade Structure** | Stay in Cash (no directional edge) (`0.00` pts) | Slightly ITM Put (63700 PE) (`1063.76` pts) |
| **Stop-Loss** | - | Break above 3:00-3:30 PM High (62,849.75) |
| **Morning Exit** | - | Book 50-100% at 9:15-9:20 AM gap-down open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 32%`, `RELIANCE: 46%`, `ICICIBANK: 23%`, `INFY: 74%`, `TCS: 49%`, `AXISBANK: 32%`, `SBIN: 32%`, `KOTAKBANK: 53%`
- **Bank Nifty:** `HDFCBANK: 32%`, `ICICIBANK: 23%`, `SBIN: 32%`, `AXISBANK: 32%`, `KOTAKBANK: 53%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `174` sessions (`174` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `113` (`32W / 81L`, **28.32%** win rate)
- **Cumulative Option P&L:** **`₹-108,412.37`** (`-7.83%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-28 | Nifty 50 | +45.7 | Bull Call Debit Spread (25400/25650 CE) | 25,390.65 | 25,348.25 | -0.17% | ₹-1,505.38 | -21.96% | LOSS |
| 2026-12-28 | Bank Nifty | +46.8 | Slightly ITM Call (63000 CE) | 63,391.75 | 63,451.10 | +0.09% | ₹-311.93 | -1.08% | LOSS |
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

## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-24 16:28:45`
- **India VIX:** `12.65`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-24` | `2026-12-24` |
| **Spot / 20-DMA** | `25,280.40` (BELOW 20-DMA: `25,742.56`) | `62,977.10` (BELOW 20-DMA: `63,757.15`) |
| **Intraday Benchmark** | `25,321.20` (TWAP) | `62,984.09` (TWAP) |
| **CLV / Day Body / Late Surge** | `11.1%` / `-0.82%` / `+0.02%` | `54.5%` / `+0.12%` / `-0.03%` |
| **Heavyweight Sync** | `40.0%` | `42.6%` |
| **BTST Score & Signal** | **`-61.5 / 100`** — STRONG STBT (Bearish) | **`-36.6 / 100`** — MODERATE STBT (Bearish) |
| **Paper Trade Structure** | Slightly ITM Put (25450 PE) (`223.15` pts) | Slightly ITM Put (63800 PE) (`1025.85` pts) |
| **Stop-Loss** | Break above 3:00-3:30 PM High (25,280.40) | Break above 3:00-3:30 PM High (62,989.55) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap-down open | Book 50-100% at 9:15-9:20 AM gap-down open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 56%`, `RELIANCE: 47%`, `ICICIBANK: 35%`, `INFY: 15%`, `TCS: 34%`, `AXISBANK: 24%`, `SBIN: 62%`, `KOTAKBANK: 20%`
- **Bank Nifty:** `HDFCBANK: 56%`, `ICICIBANK: 35%`, `SBIN: 62%`, `AXISBANK: 24%`, `KOTAKBANK: 20%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `170` sessions (`170` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `109` (`32W / 77L`, **29.36%** win rate)
- **Cumulative Option P&L:** **`₹-102,180.97`** (`-7.67%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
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
| 2026-12-15 | Bank Nifty | -17.6 | Stay in Cash (no directional edge) | 64,119.25 | 63,828.50 | -0.45% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-11 | Nifty 50 | +45.0 | Bull Call Debit Spread (25900/26200 CE) | 25,921.80 | 25,989.15 | +0.26% | ₹+42.47 | +0.48% | WIN |

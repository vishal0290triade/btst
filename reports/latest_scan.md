## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-11 00:29:19`
- **India VIX:** `14.45`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-10` | `2026-12-10` |
| **Spot / 20-DMA** | `25,719.45` (ABOVE 20-DMA: `25,646.31`) | `63,869.55` (ABOVE 20-DMA: `63,286.27`) |
| **Intraday Benchmark** | `25,833.12` (TWAP) | `64,156.16` (TWAP) |
| **CLV / Day Body / Late Surge** | `4.9%` / `-0.70%` / `-0.20%` | `5.4%` / `-0.36%` / `-0.30%` |
| **Heavyweight Sync** | `19.5%` | `16.3%` |
| **BTST Score & Signal** | **`-41.6 / 100`** — MODERATE STBT (Bearish) | **`-46.7 / 100`** — MODERATE STBT (Bearish) |
| **Paper Trade Structure** | Bear Put Debit Spread (25700/25500 PE) (`73.06` pts) | Slightly ITM Put (64800 PE) (`1189.61` pts) |
| **Stop-Loss** | Break above 3:00-3:30 PM High (25,766.60) | Break above 3:00-3:30 PM High (64,018.05) |
| **Morning Exit** | Book 50-100% at 9:15-9:20 AM gap-down open | Book 50-100% at 9:15-9:20 AM gap-down open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 0%`, `RELIANCE: 8%`, `ICICIBANK: 21%`, `INFY: 40%`, `TCS: 49%`, `AXISBANK: 62%`, `SBIN: 19%`, `KOTAKBANK: 2%`
- **Bank Nifty:** `HDFCBANK: 0%`, `ICICIBANK: 21%`, `SBIN: 19%`, `AXISBANK: 62%`, `KOTAKBANK: 2%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `152` sessions (`152` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `97` (`27W / 70L`, **27.84%** win rate)
- **Cumulative Option P&L:** **`₹-99,157.88`** (`-8.18%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 2026-12-09 | Nifty 50 | +55.3 | Slightly ITM Call (25850 CE) | 25,963.35 | 25,899.80 | -0.24% | ₹-5,130.80 | -29.65% | LOSS |
| 2026-12-09 | Bank Nifty | +44.4 | Slightly ITM Call (63800 CE) | 64,295.95 | 64,102.45 | -0.30% | ₹-5,649.88 | -16.72% | LOSS |
| 2026-12-08 | Nifty 50 | -27.3 | Stay in Cash (no directional edge) | 25,935.35 | 25,923.50 | -0.05% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-08 | Bank Nifty | -34.1 | Slightly ITM Put (65100 PE) | 64,155.65 | 64,196.70 | +0.06% | ₹-3,081.66 | -8.38% | LOSS |
| 2026-12-07 | Nifty 50 | +90.3 | Slightly ITM Call (25800 CE) | 25,921.20 | 25,883.30 | -0.15% | ₹-4,117.12 | -22.70% | LOSS |
| 2026-12-07 | Bank Nifty | +86.7 | Slightly ITM Call (63700 CE) | 64,265.60 | 64,271.85 | +0.01% | ₹-2,007.07 | -5.57% | LOSS |
| 2026-12-04 | Nifty 50 | +27.7 | Stay in Cash (no directional edge) | 25,698.90 | 25,726.90 | +0.11% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-04 | Bank Nifty | +47.4 | Bull Call Debit Spread (64100/65700 CE) | 64,118.75 | 64,194.50 | +0.12% | ₹-488.40 | -2.70% | LOSS |
| 2026-12-03 | Nifty 50 | +31.1 | Bull Call Debit Spread (25650/25950 CE) | 25,648.50 | 25,677.65 | +0.11% | ₹+69.89 | +0.83% | WIN |
| 2026-12-03 | Bank Nifty | -8.0 | Stay in Cash (no directional edge) | 63,275.70 | 63,284.50 | +0.01% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-02 | Nifty 50 | -17.3 | Stay in Cash (no directional edge) | 25,603.50 | 25,779.85 | +0.69% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-12-02 | Bank Nifty | -11.7 | Stay in Cash (no directional edge) | 63,441.45 | 64,036.60 | +0.94% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-30 | Nifty 50 | +59.2 | Bull Call Debit Spread (26150/26500 CE) | 26,150.55 | 26,031.70 | -0.45% | ₹-3,459.64 | -36.04% | LOSS |
| 2026-11-30 | Bank Nifty | +60.9 | Bull Call Debit Spread (64800/66500 CE) | 64,787.15 | 64,362.15 | -0.66% | ₹-4,323.15 | -22.76% | LOSS |
| 2026-11-27 | Nifty 50 | -42.2 | Bear Put Debit Spread (25600/25350 PE) | 25,607.20 | 25,765.95 | +0.62% | ₹-5,241.70 | -74.80% | LOSS |

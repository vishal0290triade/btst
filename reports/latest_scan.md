## BTST / STBT Automated Scan Report
- **Run Time (IST):** `2026-12-08 20:27:37`
- **India VIX:** `14.43`

| Metric | Nifty 50 (`^NSEI`) | Bank Nifty (`^NSEBANK`) |
| :--- | :--- | :--- |
| **Session Date** | `2026-12-08` | `2026-12-08` |
| **Spot / 20-DMA** | `25,935.35` (ABOVE 20-DMA: `25,577.15`) | `64,155.65` (ABOVE 20-DMA: `62,904.67`) |
| **Intraday Benchmark** | `26,014.32` (TWAP) | `64,324.95` (TWAP) |
| **CLV / Day Body / Late Surge** | `22.2%` / `+0.20%` / `-0.20%` | `9.0%` / `-0.18%` / `-0.07%` |
| **Heavyweight Sync** | `29.8%` | `20.0%` |
| **BTST Score & Signal** | **`-27.3 / 100`** — NO TRADE / NEUTRAL | **`-34.1 / 100`** — MODERATE STBT (Bearish) |
| **Paper Trade Structure** | Stay in Cash (no directional edge) (`0.00` pts) | Slightly ITM Put (65100 PE) (`1200.53` pts) |
| **Stop-Loss** | - | Break above 3:00-3:30 PM High (64,224.00) |
| **Morning Exit** | - | Book 50-100% at 9:15-9:20 AM gap-down open |

### Heavyweight Constituent CLV Breakdown
- **Nifty 50:** `HDFCBANK: 31%`, `RELIANCE: 29%`, `ICICIBANK: 30%`, `INFY: 46%`, `TCS: 62%`, `AXISBANK: 0%`, `SBIN: 0%`, `KOTAKBANK: 7%`
- **Bank Nifty:** `HDFCBANK: 31%`, `ICICIBANK: 30%`, `SBIN: 0%`, `AXISBANK: 0%`, `KOTAKBANK: 7%`

---

## Paper Trading Cumulative Summary
- **Retained Dataset:** `148` sessions (`148` settled, `0` open) — see [paper_trades.csv](paper_trades.csv) & [paper_trades_summary.md](paper_trades_summary.md)
- **Active Trades Taken:** `94` (`27W / 67L`, **28.72%** win rate)
- **Cumulative Option P&L:** **`₹-85,295.54`** (`-7.85%` avg ROI/trade)

### Recent 15 Paper Trades

| Date | Index | Score | Structure | Entry Spot | Exit Open | Gap % | Option P&L (INR) | ROI % | Status |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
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
| 2026-11-27 | Bank Nifty | -49.2 | Bear Put Debit Spread (63000/61800 PE) | 63,040.90 | 63,527.85 | +0.77% | ₹-3,964.77 | -30.60% | LOSS |
| 2026-11-26 | Nifty 50 | +54.0 | Bull Call Debit Spread (25900/26250 CE) | 25,884.50 | 25,839.25 | -0.17% | ₹-2,003.88 | -21.23% | LOSS |
| 2026-11-26 | Bank Nifty | -15.1 | Stay in Cash (no directional edge) | 63,535.30 | 63,339.85 | -0.31% | ₹+0.00 | +0.00% | NO_TRADE |
| 2026-11-25 | Nifty 50 | +54.5 | Bull Call Debit Spread (25800/26150 CE) | 25,819.25 | 25,873.20 | +0.21% | ₹+684.26 | +6.75% | WIN |

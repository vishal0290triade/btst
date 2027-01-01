# BTST / STBT Paper Trading Ledger & Testing Dataset

- **Total Sessions Retained:** `182` (`180` settled, `2` open)
- **Active Trades Taken (`|Score| >= 30`):** `118` (`33W / 85L`, **27.97%** win rate)
- **Cumulative Option P&L:** **`₹-127,548.40`** (`-3083.86` option pts | `-8.33%` avg ROI/trade)

## Performance Breakdown by Index

| Index | Lot Size | Trades Taken | Wins | Win Rate | Directional Gap Pts | Avg ROI / Trade | Option P&L (INR) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Nifty 50 | 75 | 60 | 17 | 28.33% | -360.15 | -11.73% | ₹-58,388.51 |
| Bank Nifty | 30 | 58 | 16 | 27.59% | -477.55 | -4.80% | ₹-69,159.89 |

## Complete Paper Trade Log (Newest First)

| Entry Date | Index | Score | Signal | Structure | Entry Spot | Exit Open | Gap % | Entry Prem | Exit Prem | ROI % | P&L (INR) | Status |
| :--- | :--- | ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| 2027-01-01 (Fri) | Nifty 50 | -23.3 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,275.50 | - | - | 0.00 | - | - | - | NO_TRADE_OPEN |
| 2027-01-01 (Fri) | Bank Nifty | +9.1 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 62,838.00 | - | - | 0.00 | - | - | - | NO_TRADE_OPEN |
| 2026-12-31 (Thu) | Nifty 50 | +51.3 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25300/25550 CE) | 25,309.90 | 25,206.30 | -0.41% | 97.94 | 61.03 | -37.69% | ₹-2,768.24 | LOSS |
| 2026-12-31 (Thu) | Bank Nifty | +51.2 | MODERATE BTST (Bullish) | Slightly ITM Call (62500 CE) | 62,959.55 | 62,603.45 | -0.57% | 1036.89 | 753.94 | -27.29% | ₹-8,488.52 | LOSS |
| 2026-12-30 (Wed) | Nifty 50 | -75.8 | STRONG STBT (Bearish) | Slightly ITM Put (25250 PE) | 25,078.65 | 25,111.85 | +0.13% | 230.43 | 187.98 | -18.42% | ₹-3,183.78 | LOSS |
| 2026-12-30 (Wed) | Bank Nifty | -67.0 | STRONG STBT (Bearish) | Slightly ITM Put (63500 PE) | 62,653.45 | 62,569.85 | -0.13% | 1073.38 | 1082.39 | +0.84% | ₹+270.38 | WIN |
| 2026-12-29 (Tue) | Nifty 50 | +3.9 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,274.85 | 25,322.30 | +0.19% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-29 (Tue) | Bank Nifty | -45.2 | MODERATE STBT (Bearish) | Slightly ITM Put (63700 PE) | 62,849.75 | 63,032.80 | +0.29% | 1063.76 | 898.23 | -15.56% | ₹-4,965.87 | LOSS |
| 2026-12-28 (Mon) | Nifty 50 | +45.7 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25400/25650 CE) | 25,390.65 | 25,348.25 | -0.17% | 91.39 | 71.32 | -21.96% | ₹-1,505.38 | LOSS |
| 2026-12-28 (Mon) | Bank Nifty | +46.8 | MODERATE BTST (Bullish) | Slightly ITM Call (63000 CE) | 63,391.75 | 63,451.10 | +0.09% | 964.28 | 953.88 | -1.08% | ₹-311.93 | LOSS |
| 2026-12-24 (Thu) | Nifty 50 | -61.5 | STRONG STBT (Bearish) | Slightly ITM Put (25450 PE) | 25,280.40 | 25,280.05 | -0.00% | 223.19 | 169.28 | -24.15% | ₹-4,043.36 | LOSS |
| 2026-12-24 (Thu) | Bank Nifty | -36.6 | MODERATE STBT (Bearish) | Slightly ITM Put (63800 PE) | 62,977.10 | 62,878.80 | -0.16% | 1026.08 | 1013.72 | -1.20% | ₹-370.73 | LOSS |
| 2026-12-23 (Wed) | Nifty 50 | +35.6 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25550/25800 CE) | 25,526.00 | 25,490.45 | -0.14% | 88.68 | 69.81 | -21.28% | ₹-1,415.11 | LOSS |
| 2026-12-23 (Wed) | Bank Nifty | +31.9 | MODERATE BTST (Bullish) | Slightly ITM Call (62500 CE) | 62,990.50 | 62,902.10 | -0.14% | 1042.29 | 922.37 | -11.51% | ₹-3,597.70 | LOSS |
| 2026-12-22 (Tue) | Nifty 50 | +17.5 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,465.20 | 25,406.20 | -0.23% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-22 (Tue) | Bank Nifty | +21.1 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 62,739.00 | 62,603.55 | -0.22% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-21 (Mon) | Nifty 50 | -65.1 | STRONG STBT (Bearish) | Slightly ITM Put (25700 PE) | 25,562.55 | 25,570.90 | +0.03% | 210.67 | 185.71 | -11.85% | ₹-1,872.01 | LOSS |
| 2026-12-21 (Mon) | Bank Nifty | -51.5 | MODERATE STBT (Bearish) | Slightly ITM Put (63800 PE) | 62,906.95 | 62,898.05 | -0.01% | 1106.35 | 1075.35 | -2.80% | ₹-929.91 | LOSS |
| 2026-12-18 (Fri) | Nifty 50 | -4.6 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,728.55 | 25,730.15 | +0.01% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-18 (Fri) | Bank Nifty | +48.6 | MODERATE BTST (Bullish) | Bull Call Debit Spread (63900/65300 CE) | 63,909.60 | 63,796.15 | -0.18% | 532.32 | 457.45 | -14.06% | ₹-2,246.03 | LOSS |
| 2026-12-17 (Thu) | Nifty 50 | +26.0 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,660.25 | 25,709.60 | +0.19% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-17 (Thu) | Bank Nifty | +20.7 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 63,579.75 | 63,697.20 | +0.18% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-16 (Wed) | Nifty 50 | -69.3 | STRONG STBT (Bearish) | Slightly ITM Put (25850 PE) | 25,666.70 | 25,596.20 | -0.27% | 249.59 | 282.69 | +13.26% | ₹+2,482.13 | WIN |
| 2026-12-16 (Wed) | Bank Nifty | -64.1 | STRONG STBT (Bearish) | Slightly ITM Put (64200 PE) | 63,250.95 | 63,175.45 | -0.12% | 1186.96 | 1204.32 | +1.46% | ₹+520.91 | WIN |
| 2026-12-15 (Tue) | Nifty 50 | +30.9 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25950/26200 CE) | 25,925.15 | 25,791.15 | -0.52% | 92.29 | 50.41 | -45.38% | ₹-3,141.20 | LOSS |
| 2026-12-15 (Tue) | Bank Nifty | -17.6 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 64,119.25 | 63,828.50 | -0.45% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-11 (Fri) | Nifty 50 | +45.0 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25900/26200 CE) | 25,921.80 | 25,989.15 | +0.26% | 117.68 | 118.25 | +0.48% | ₹+42.47 | WIN |
| 2026-12-11 (Fri) | Bank Nifty | +53.5 | MODERATE BTST (Bullish) | Bull Call Debit Spread (64600/66100 CE) | 64,552.90 | 64,626.55 | +0.11% | 557.18 | 542.50 | -2.63% | ₹-440.26 | LOSS |
| 2026-12-10 (Thu) | Nifty 50 | -41.6 | MODERATE STBT (Bearish) | Bear Put Debit Spread (25700/25500 PE) | 25,719.45 | 25,590.35 | -0.50% | 73.19 | 99.43 | +35.86% | ₹+1,968.19 | WIN |
| 2026-12-10 (Thu) | Bank Nifty | -46.7 | MODERATE STBT (Bearish) | Slightly ITM Put (64800 PE) | 63,869.55 | 63,531.55 | -0.53% | 1192.96 | 1379.81 | +15.66% | ₹+5,605.43 | WIN |
| 2026-12-09 (Wed) | Nifty 50 | +55.3 | STRONG BTST (Bullish) | Slightly ITM Call (25850 CE) | 25,963.35 | 25,899.80 | -0.24% | 230.71 | 162.30 | -29.65% | ₹-5,130.80 | LOSS |
| 2026-12-09 (Wed) | Bank Nifty | +44.4 | MODERATE BTST (Bullish) | Slightly ITM Call (63800 CE) | 64,295.95 | 64,102.45 | -0.30% | 1126.31 | 937.98 | -16.72% | ₹-5,649.88 | LOSS |
| 2026-12-08 (Tue) | Nifty 50 | -27.3 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,935.35 | 25,923.50 | -0.05% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-08 (Tue) | Bank Nifty | -34.1 | MODERATE STBT (Bearish) | Slightly ITM Put (65100 PE) | 64,155.65 | 64,196.70 | +0.06% | 1225.93 | 1123.21 | -8.38% | ₹-3,081.66 | LOSS |
| 2026-12-07 (Mon) | Nifty 50 | +90.3 | STRONG BTST (Bullish) | Slightly ITM Call (25800 CE) | 25,921.20 | 25,883.30 | -0.15% | 241.82 | 186.93 | -22.70% | ₹-4,117.12 | LOSS |
| 2026-12-07 (Mon) | Bank Nifty | +86.7 | STRONG BTST (Bullish) | Slightly ITM Call (63700 CE) | 64,265.60 | 64,271.85 | +0.01% | 1200.65 | 1133.75 | -5.57% | ₹-2,007.07 | LOSS |
| 2026-12-04 (Fri) | Nifty 50 | +27.7 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,698.90 | 25,726.90 | +0.11% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-04 (Fri) | Bank Nifty | +47.4 | MODERATE BTST (Bullish) | Bull Call Debit Spread (64100/65700 CE) | 64,118.75 | 64,194.50 | +0.12% | 603.22 | 586.94 | -2.70% | ₹-488.40 | LOSS |
| 2026-12-03 (Thu) | Nifty 50 | +31.1 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25650/25950 CE) | 25,648.50 | 25,677.65 | +0.11% | 111.86 | 112.79 | +0.83% | ₹+69.89 | WIN |
| 2026-12-03 (Thu) | Bank Nifty | -8.0 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 63,275.70 | 63,284.50 | +0.01% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-02 (Wed) | Nifty 50 | -17.3 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,603.50 | 25,779.85 | +0.69% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-12-02 (Wed) | Bank Nifty | -11.7 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 63,441.45 | 64,036.60 | +0.94% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-11-30 (Mon) | Nifty 50 | +59.2 | STRONG BTST (Bullish) | Bull Call Debit Spread (26150/26500 CE) | 26,150.55 | 26,031.70 | -0.45% | 128.01 | 81.88 | -36.04% | ₹-3,459.64 | LOSS |
| 2026-11-30 (Mon) | Bank Nifty | +60.9 | STRONG BTST (Bullish) | Bull Call Debit Spread (64800/66500 CE) | 64,787.15 | 64,362.15 | -0.66% | 633.22 | 489.12 | -22.76% | ₹-4,323.15 | LOSS |
| 2026-11-27 (Fri) | Nifty 50 | -42.2 | MODERATE STBT (Bearish) | Bear Put Debit Spread (25600/25350 PE) | 25,607.20 | 25,765.95 | +0.62% | 93.43 | 23.54 | -74.80% | ₹-5,241.70 | LOSS |
| 2026-11-27 (Fri) | Bank Nifty | -49.2 | MODERATE STBT (Bearish) | Bear Put Debit Spread (63000/61800 PE) | 63,040.90 | 63,527.85 | +0.77% | 431.84 | 299.68 | -30.60% | ₹-3,964.77 | LOSS |
| 2026-11-26 (Thu) | Nifty 50 | +54.0 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25900/26250 CE) | 25,884.50 | 25,839.25 | -0.17% | 125.86 | 99.14 | -21.23% | ₹-2,003.88 | LOSS |
| 2026-11-26 (Thu) | Bank Nifty | -15.1 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 63,535.30 | 63,339.85 | -0.31% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-11-25 (Wed) | Nifty 50 | +54.5 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25800/26150 CE) | 25,819.25 | 25,873.20 | +0.21% | 135.16 | 144.28 | +6.75% | ₹+684.26 | WIN |
| 2026-11-25 (Wed) | Bank Nifty | +20.1 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 63,703.25 | 63,869.05 | +0.26% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-11-23 (Mon) | Nifty 50 | -36.0 | MODERATE STBT (Bearish) | Bear Put Debit Spread (25350/25050 PE) | 25,349.65 | 25,658.35 | +1.22% | 109.65 | 23.90 | -78.21% | ₹-6,431.56 | LOSS |
| 2026-11-23 (Mon) | Bank Nifty | -37.6 | MODERATE STBT (Bearish) | Bear Put Debit Spread (62600/61300 PE) | 62,585.35 | 63,408.60 | +1.32% | 477.41 | 285.89 | -40.12% | ₹-5,745.57 | LOSS |
| 2026-11-20 (Fri) | Nifty 50 | +52.2 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25800/26100 CE) | 25,800.60 | 25,929.15 | +0.50% | 114.28 | 141.53 | +23.85% | ₹+2,043.81 | WIN |
| 2026-11-20 (Fri) | Bank Nifty | +53.1 | MODERATE BTST (Bullish) | Bull Call Debit Spread (64600/66300 CE) | 64,635.20 | 65,003.70 | +0.57% | 641.93 | 736.66 | +14.76% | ₹+2,841.85 | WIN |
| 2026-11-19 (Thu) | Nifty 50 | +55.9 | STRONG BTST (Bullish) | Slightly ITM Call (25400 CE) | 25,514.30 | 25,367.90 | -0.57% | 240.03 | 126.96 | -47.11% | ₹-8,480.46 | LOSS |
| 2026-11-19 (Thu) | Bank Nifty | +59.3 | STRONG BTST (Bullish) | Slightly ITM Call (62500 CE) | 63,063.00 | 62,648.65 | -0.66% | 1207.40 | 885.92 | -26.63% | ₹-9,644.28 | LOSS |
| 2026-11-18 (Wed) | Nifty 50 | -14.1 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,227.95 | 25,186.80 | -0.16% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-11-18 (Wed) | Bank Nifty | -2.3 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 62,038.65 | 62,060.75 | +0.04% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-11-17 (Tue) | Nifty 50 | -4.1 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,387.40 | 25,323.15 | -0.25% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-11-17 (Tue) | Bank Nifty | +50.0 | MODERATE BTST (Bullish) | Slightly ITM Call (61700 CE) | 62,273.25 | 62,231.75 | -0.07% | 1208.45 | 1108.58 | -8.26% | ₹-2,996.19 | LOSS |
| 2026-11-16 (Mon) | Nifty 50 | +63.1 | STRONG BTST (Bullish) | Slightly ITM Call (25150 CE) | 25,291.10 | 25,277.30 | -0.05% | 254.88 | 217.88 | -14.52% | ₹-2,775.24 | LOSS |
| 2026-11-16 (Mon) | Bank Nifty | +62.2 | STRONG BTST (Bullish) | Slightly ITM Call (61000 CE) | 61,575.90 | 61,561.00 | -0.02% | 1192.43 | 1126.17 | -5.56% | ₹-1,987.83 | LOSS |
| 2026-11-13 (Fri) | Nifty 50 | +43.9 | MODERATE BTST (Bullish) | Bull Call Debit Spread (25150/25450 CE) | 25,144.30 | 25,206.15 | +0.25% | 110.35 | 101.15 | -8.34% | ₹-690.37 | LOSS |
| 2026-11-13 (Fri) | Bank Nifty | +45.9 | MODERATE BTST (Bullish) | Bull Call Debit Spread (61000/62500 CE) | 61,034.10 | 61,229.90 | +0.32% | 575.14 | 606.10 | +5.38% | ₹+928.65 | WIN |
| 2026-11-12 (Thu) | Nifty 50 | +61.3 | STRONG BTST (Bullish) | Bull Call Debit Spread (25300/25600 CE) | 25,299.35 | 25,201.90 | -0.39% | 114.22 | 78.97 | -30.86% | ₹-2,643.42 | LOSS |
| 2026-11-12 (Thu) | Bank Nifty | +80.6 | STRONG BTST (Bullish) | Bull Call Debit Spread (61500/63100 CE) | 61,518.50 | 61,300.55 | -0.35% | 607.24 | 525.33 | -13.49% | ₹-2,457.23 | LOSS |
| 2026-11-11 (Wed) | Nifty 50 | +3.7 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 25,255.05 | 25,213.50 | -0.16% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-11-11 (Wed) | Bank Nifty | -3.8 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 60,792.40 | 60,807.90 | +0.03% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-11-09 (Mon) | Nifty 50 | +71.4 | STRONG BTST (Bullish) | Bull Call Debit Spread (25050/25400 CE) | 25,044.65 | 25,337.80 | +1.17% | 126.43 | 224.85 | +77.85% | ₹+7,381.57 | WIN |
| 2026-11-09 (Mon) | Bank Nifty | +89.5 | STRONG BTST (Bullish) | Bull Call Debit Spread (59700/61400 CE) | 59,741.25 | 60,471.05 | +1.22% | 639.04 | 859.43 | +34.49% | ₹+6,611.67 | WIN |
| 2026-11-06 (Fri) | Nifty 50 | +61.4 | STRONG BTST (Bullish) | Bull Call Debit Spread (25050/25350 CE) | 25,030.35 | 25,073.65 | +0.17% | 110.75 | 93.20 | -15.85% | ₹-1,316.15 | LOSS |
| 2026-11-06 (Fri) | Bank Nifty | +64.8 | STRONG BTST (Bullish) | Bull Call Debit Spread (59100/60700 CE) | 59,086.00 | 59,219.95 | +0.23% | 597.46 | 612.44 | +2.51% | ₹+449.48 | WIN |
| 2026-11-05 (Thu) | Nifty 50 | +68.6 | STRONG BTST (Bullish) | Slightly ITM Call (24400 CE) | 24,536.60 | 24,518.20 | -0.07% | 247.85 | 207.08 | -16.45% | ₹-3,057.49 | LOSS |
| 2026-11-05 (Thu) | Bank Nifty | +79.3 | STRONG BTST (Bullish) | Slightly ITM Call (57300 CE) | 57,773.65 | 57,692.25 | -0.14% | 1079.95 | 966.75 | -10.48% | ₹-3,396.06 | LOSS |
| 2026-11-04 (Wed) | Nifty 50 | +76.7 | STRONG BTST (Bullish) | Slightly ITM Call (23850 CE) | 23,960.60 | 24,378.05 | +1.74% | 223.85 | 546.37 | +144.08% | ₹+24,189.13 | WIN |
| 2026-11-04 (Wed) | Bank Nifty | +65.7 | STRONG BTST (Bullish) | Slightly ITM Call (55400 CE) | 55,913.60 | 57,086.70 | +2.10% | 1063.84 | 1923.55 | +80.81% | ₹+25,791.39 | WIN |
| 2026-11-03 (Tue) | Nifty 50 | +91.2 | STRONG BTST (Bullish) | Slightly ITM Call (23700 CE) | 23,810.85 | 23,734.15 | -0.32% | 228.02 | 153.14 | -32.84% | ₹-5,616.20 | LOSS |
| 2026-11-03 (Tue) | Bank Nifty | +58.2 | STRONG BTST (Bullish) | Slightly ITM Call (55000 CE) | 55,540.05 | 55,485.10 | -0.10% | 1097.90 | 1003.47 | -8.60% | ₹-2,832.91 | LOSS |
| 2026-11-02 (Mon) | Nifty 50 | +85.8 | STRONG BTST (Bullish) | Slightly ITM Call (23300 CE) | 23,440.80 | 23,573.05 | +0.56% | 242.77 | 316.32 | +30.30% | ₹+5,516.23 | WIN |
| 2026-11-02 (Mon) | Bank Nifty | +80.4 | STRONG BTST (Bullish) | Slightly ITM Call (54500 CE) | 55,002.20 | 55,432.30 | +0.78% | 1057.30 | 1304.93 | +23.42% | ₹+7,428.79 | WIN |
| 2026-10-30 (Fri) | Nifty 50 | +53.1 | MODERATE BTST (Bullish) | Bull Call Debit Spread (23050/23300 CE) | 23,053.10 | 23,239.45 | +0.81% | 96.69 | 159.65 | +65.11% | ₹+4,721.84 | WIN |
| 2026-10-30 (Fri) | Bank Nifty | -48.2 | MODERATE STBT (Bearish) | Bear Put Debit Spread (54700/53700 PE) | 54,686.95 | 54,866.15 | +0.33% | 360.63 | 300.63 | -16.64% | ₹-1,800.09 | LOSS |
| 2026-10-29 (Thu) | Nifty 50 | +69.3 | STRONG BTST (Bullish) | Slightly ITM Call (22800 CE) | 22,936.75 | 22,964.50 | +0.12% | 233.56 | 227.53 | -2.58% | ₹-451.94 | LOSS |
| 2026-10-29 (Thu) | Bank Nifty | +22.3 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 54,909.65 | 54,895.65 | -0.03% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-28 (Wed) | Nifty 50 | +56.0 | STRONG BTST (Bullish) | Bull Call Debit Spread (22700/23000 CE) | 22,698.85 | 22,690.65 | -0.04% | 109.13 | 97.84 | -10.34% | ₹-846.61 | LOSS |
| 2026-10-28 (Wed) | Bank Nifty | +25.8 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 54,267.40 | 54,167.80 | -0.18% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-27 (Tue) | Nifty 50 | +48.7 | MODERATE BTST (Bullish) | Bull Call Debit Spread (22750/23050 CE) | 22,749.75 | 22,678.00 | -0.32% | 109.80 | 78.96 | -28.08% | ₹-2,312.74 | LOSS |
| 2026-10-27 (Tue) | Bank Nifty | -76.3 | STRONG STBT (Bearish) | Bear Put Debit Spread (54000/52900 PE) | 53,974.90 | 53,836.75 | -0.26% | 397.37 | 420.83 | +5.90% | ₹+703.69 | WIN |
| 2026-10-26 (Mon) | Nifty 50 | +86.5 | STRONG BTST (Bullish) | Bull Call Debit Spread (22750/23050 CE) | 22,753.20 | 22,707.55 | -0.20% | 112.28 | 90.26 | -19.61% | ₹-1,651.57 | LOSS |
| 2026-10-26 (Mon) | Bank Nifty | +35.2 | MODERATE BTST (Bullish) | Bull Call Debit Spread (54400/55800 CE) | 54,366.70 | 54,402.05 | +0.07% | 523.99 | 519.89 | -0.78% | ₹-122.92 | LOSS |
| 2026-10-23 (Fri) | Nifty 50 | +6.8 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 22,600.00 | 22,524.40 | -0.33% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-23 (Fri) | Bank Nifty | -5.1 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 54,287.35 | 54,267.00 | -0.04% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-22 (Thu) | Nifty 50 | +8.7 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 22,687.65 | 22,743.15 | +0.24% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-22 (Thu) | Bank Nifty | +25.1 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 54,925.70 | 54,980.40 | +0.10% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-21 (Wed) | Nifty 50 | +6.6 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 22,811.35 | 22,687.75 | -0.54% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-21 (Wed) | Bank Nifty | -30.3 | MODERATE STBT (Bearish) | Slightly ITM Put (55800 PE) | 54,976.90 | 54,725.45 | -0.46% | 1089.48 | 1216.87 | +11.69% | ₹+3,821.60 | WIN |
| 2026-10-19 (Mon) | Nifty 50 | -24.0 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 22,888.95 | 23,016.00 | +0.56% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-19 (Mon) | Bank Nifty | -16.2 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 55,488.10 | 55,702.60 | +0.39% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-16 (Fri) | Nifty 50 | +82.6 | STRONG BTST (Bullish) | Bull Call Debit Spread (23150/23400 CE) | 23,146.15 | 23,150.85 | +0.02% | 92.75 | 62.22 | -32.92% | ₹-2,289.81 | LOSS |
| 2026-10-16 (Fri) | Bank Nifty | +61.8 | STRONG BTST (Bullish) | Bull Call Debit Spread (55800/57100 CE) | 55,844.00 | 55,797.00 | -0.08% | 500.08 | 451.82 | -9.65% | ₹-1,447.66 | LOSS |
| 2026-10-15 (Thu) | Nifty 50 | +44.2 | MODERATE BTST (Bullish) | Bull Call Debit Spread (23000/23250 CE) | 22,997.35 | 23,049.55 | +0.23% | 92.80 | 102.68 | +10.65% | ₹+741.17 | WIN |
| 2026-10-15 (Thu) | Bank Nifty | +67.5 | STRONG BTST (Bullish) | Slightly ITM Call (55400 CE) | 55,810.50 | 55,858.65 | +0.09% | 948.17 | 923.21 | -2.63% | ₹-748.72 | LOSS |
| 2026-10-14 (Wed) | Nifty 50 | -51.5 | MODERATE STBT (Bearish) | Bear Put Debit Spread (22600/22400 PE) | 22,622.70 | 22,671.30 | +0.21% | 69.70 | 53.09 | -23.82% | ₹-1,245.42 | LOSS |
| 2026-10-14 (Wed) | Bank Nifty | -54.2 | MODERATE STBT (Bearish) | Slightly ITM Put (56100 PE) | 55,316.00 | 55,445.75 | +0.23% | 1023.44 | 895.89 | -12.46% | ₹-3,826.60 | LOSS |
| 2026-10-13 (Tue) | Nifty 50 | +35.0 | MODERATE BTST (Bullish) | Bull Call Debit Spread (22700/22950 CE) | 22,721.95 | 22,715.75 | -0.03% | 99.38 | 91.15 | -8.28% | ₹-616.91 | LOSS |
| 2026-10-13 (Tue) | Bank Nifty | +86.1 | STRONG BTST (Bullish) | Slightly ITM Call (55000 CE) | 55,481.05 | 55,406.50 | -0.13% | 992.97 | 887.99 | -10.57% | ₹-3,149.47 | LOSS |
| 2026-10-12 (Mon) | Nifty 50 | -56.0 | STRONG STBT (Bearish) | Slightly ITM Put (22500 PE) | 22,363.35 | 22,364.15 | +0.00% | 211.16 | 189.75 | -10.14% | ₹-1,605.67 | LOSS |
| 2026-10-12 (Mon) | Bank Nifty | -10.9 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 54,918.00 | 54,876.75 | -0.08% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-09 (Fri) | Nifty 50 | +14.8 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 22,520.45 | 22,593.20 | +0.32% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-09 (Fri) | Bank Nifty | +16.4 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 55,256.65 | 55,328.40 | +0.13% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-08 (Thu) | Nifty 50 | -42.8 | MODERATE STBT (Bearish) | Bear Put Debit Spread (22250/22000 PE) | 22,231.80 | 22,316.80 | +0.38% | 92.51 | 62.89 | -32.01% | ₹-2,221.16 | LOSS |
| 2026-10-08 (Thu) | Bank Nifty | -58.9 | STRONG STBT (Bearish) | Slightly ITM Put (55300 PE) | 54,515.05 | 54,759.30 | +0.45% | 1043.46 | 846.02 | -18.92% | ₹-5,923.16 | LOSS |
| 2026-10-07 (Wed) | Nifty 50 | -57.5 | STRONG STBT (Bearish) | Slightly ITM Put (22750 PE) | 22,603.05 | 22,599.05 | -0.02% | 207.08 | 191.05 | -7.74% | ₹-1,201.90 | LOSS |
| 2026-10-07 (Wed) | Bank Nifty | -11.3 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 55,055.55 | 55,042.90 | -0.02% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-06 (Tue) | Nifty 50 | +51.2 | MODERATE BTST (Bullish) | Bull Call Debit Spread (22800/23000 CE) | 22,776.10 | 22,690.45 | -0.38% | 73.90 | 46.45 | -37.15% | ₹-2,059.12 | LOSS |
| 2026-10-06 (Tue) | Bank Nifty | +32.1 | MODERATE BTST (Bullish) | Slightly ITM Call (54700 CE) | 55,128.40 | 54,958.15 | -0.31% | 933.74 | 769.72 | -17.57% | ₹-4,920.46 | LOSS |
| 2026-10-05 (Mon) | Nifty 50 | +4.8 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 22,555.75 | 22,603.25 | +0.21% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-05 (Mon) | Bank Nifty | -50.4 | MODERATE STBT (Bearish) | Slightly ITM Put (55500 PE) | 54,714.10 | 54,906.55 | +0.35% | 1025.32 | 859.06 | -16.21% | ₹-4,987.67 | LOSS |
| 2026-10-01 (Thu) | Nifty 50 | -17.4 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 22,421.95 | 22,532.40 | +0.49% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-10-01 (Thu) | Bank Nifty | -33.4 | MODERATE STBT (Bearish) | Slightly ITM Put (55200 PE) | 54,450.75 | 54,840.65 | +0.72% | 985.78 | 657.16 | -33.34% | ₹-9,858.61 | LOSS |
| 2026-09-30 (Wed) | Nifty 50 | -71.5 | STRONG STBT (Bearish) | Slightly ITM Put (22750 PE) | 22,620.45 | 22,543.70 | -0.34% | 192.35 | 228.90 | +19.00% | ₹+2,741.22 | WIN |
| 2026-09-30 (Wed) | Bank Nifty | -54.1 | MODERATE STBT (Bearish) | Slightly ITM Put (55400 PE) | 54,633.05 | 54,576.50 | -0.10% | 959.16 | 956.45 | -0.28% | ₹-81.44 | LOSS |
| 2026-09-29 (Tue) | Nifty 50 | +23.2 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 22,716.20 | 22,664.95 | -0.23% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-29 (Tue) | Bank Nifty | +16.8 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 54,259.95 | 54,246.70 | -0.02% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-28 (Mon) | Nifty 50 | -74.6 | STRONG STBT (Bearish) | Slightly ITM Put (22900 PE) | 22,780.25 | 22,732.45 | -0.21% | 188.28 | 201.56 | +7.05% | ₹+995.97 | WIN |
| 2026-09-28 (Mon) | Bank Nifty | -50.6 | MODERATE STBT (Bearish) | Slightly ITM Put (55200 PE) | 54,471.65 | 54,312.05 | -0.29% | 938.56 | 1005.43 | +7.12% | ₹+2,006.09 | WIN |
| 2026-09-25 (Fri) | Nifty 50 | +27.2 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 23,140.50 | 23,064.90 | -0.33% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-25 (Fri) | Bank Nifty | -3.5 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 55,580.40 | 55,386.65 | -0.35% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-24 (Thu) | Nifty 50 | -69.3 | STRONG STBT (Bearish) | Slightly ITM Put (23200 PE) | 23,063.10 | 23,035.00 | -0.12% | 192.03 | 194.12 | +1.09% | ₹+156.98 | WIN |
| 2026-09-24 (Thu) | Bank Nifty | -64.4 | STRONG STBT (Bearish) | Slightly ITM Put (56200 PE) | 55,438.50 | 55,373.75 | -0.12% | 929.12 | 933.41 | +0.46% | ₹+128.65 | WIN |
| 2026-09-23 (Wed) | Nifty 50 | +12.0 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 23,446.80 | 23,220.25 | -0.97% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-23 (Wed) | Bank Nifty | +7.5 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 56,548.90 | 55,682.60 | -1.53% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-22 (Tue) | Nifty 50 | -73.1 | STRONG STBT (Bearish) | Slightly ITM Put (23450 PE) | 23,329.00 | 23,352.15 | +0.10% | 167.52 | 135.99 | -18.82% | ₹-2,364.96 | LOSS |
| 2026-09-22 (Tue) | Bank Nifty | -74.7 | STRONG STBT (Bearish) | Slightly ITM Put (56900 PE) | 56,215.55 | 56,228.45 | +0.02% | 813.06 | 765.86 | -5.81% | ₹-1,416.15 | LOSS |
| 2026-09-21 (Mon) | Nifty 50 | +13.1 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 23,429.00 | 23,454.05 | +0.11% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-21 (Mon) | Bank Nifty | -5.4 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 56,494.90 | 56,512.10 | +0.03% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-18 (Fri) | Nifty 50 | -4.5 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 23,346.40 | 23,330.20 | -0.07% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-18 (Fri) | Bank Nifty | +2.4 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 56,358.70 | 56,361.90 | +0.01% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-17 (Thu) | Nifty 50 | -50.3 | MODERATE STBT (Bearish) | Bear Put Debit Spread (23250/23100 PE) | 23,270.60 | 23,334.70 | +0.28% | 53.58 | 36.68 | -31.54% | ₹-1,267.50 | LOSS |
| 2026-09-17 (Thu) | Bank Nifty | -83.4 | STRONG STBT (Bearish) | Slightly ITM Put (56800 PE) | 56,055.75 | 56,198.60 | +0.25% | 905.64 | 771.49 | -14.81% | ₹-4,024.54 | LOSS |
| 2026-09-16 (Wed) | Nifty 50 | -31.1 | MODERATE STBT (Bearish) | Bear Put Debit Spread (23200/23000 PE) | 23,217.60 | 23,195.25 | -0.10% | 68.38 | 69.05 | +0.97% | ₹+49.99 | WIN |
| 2026-09-16 (Wed) | Bank Nifty | +28.3 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 56,292.45 | 56,132.10 | -0.28% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-15 (Tue) | Nifty 50 | -62.7 | STRONG STBT (Bearish) | Slightly ITM Put (23250 PE) | 23,118.60 | 23,201.05 | +0.36% | 195.40 | 125.75 | -35.65% | ₹-5,223.98 | LOSS |
| 2026-09-15 (Tue) | Bank Nifty | -62.3 | STRONG STBT (Bearish) | Slightly ITM Put (56600 PE) | 55,794.75 | 55,994.35 | +0.36% | 991.71 | 819.95 | -17.32% | ₹-5,152.72 | LOSS |
| 2026-09-11 (Fri) | Nifty 50 | +10.2 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 23,398.10 | 23,576.15 | +0.76% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-11 (Fri) | Bank Nifty | +35.4 | MODERATE BTST (Bullish) | Bull Call Debit Spread (56600/57700 CE) | 56,606.55 | 56,928.55 | +0.57% | 427.09 | 504.60 | +18.15% | ₹+2,325.34 | WIN |
| 2026-09-10 (Thu) | Nifty 50 | +32.1 | MODERATE BTST (Bullish) | Bull Call Debit Spread (23500/23700 CE) | 23,477.80 | 23,270.90 | -0.88% | 71.73 | 18.87 | -73.70% | ₹-3,964.86 | LOSS |
| 2026-09-10 (Thu) | Bank Nifty | +25.4 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 56,471.95 | 55,970.15 | -0.89% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-09 (Wed) | Nifty 50 | -94.3 | STRONG STBT (Bearish) | Slightly ITM Put (23550 PE) | 23,431.50 | 23,446.60 | +0.06% | 174.74 | 147.15 | -15.79% | ₹-2,069.17 | LOSS |
| 2026-09-09 (Wed) | Bank Nifty | -94.9 | STRONG STBT (Bearish) | Slightly ITM Put (57000 PE) | 56,295.55 | 56,262.35 | -0.06% | 865.47 | 847.59 | -2.07% | ₹-536.26 | LOSS |
| 2026-09-08 (Tue) | Nifty 50 | -74.2 | STRONG STBT (Bearish) | Slightly ITM Put (23750 PE) | 23,635.10 | 23,522.05 | -0.48% | 166.88 | 235.48 | +41.11% | ₹+5,145.16 | WIN |
| 2026-09-08 (Tue) | Bank Nifty | -70.2 | STRONG STBT (Bearish) | Slightly ITM Put (57400 PE) | 56,777.55 | 56,498.85 | -0.49% | 785.93 | 939.74 | +19.57% | ₹+4,614.43 | WIN |
| 2026-09-07 (Mon) | Nifty 50 | -55.4 | STRONG STBT (Bearish) | Slightly ITM Put (23900 PE) | 23,779.15 | 23,746.75 | -0.14% | 170.62 | 176.88 | +3.67% | ₹+469.54 | WIN |
| 2026-09-07 (Mon) | Bank Nifty | -61.4 | STRONG STBT (Bearish) | Slightly ITM Put (57800 PE) | 57,088.30 | 56,990.40 | -0.17% | 843.56 | 872.72 | +3.46% | ₹+874.76 | WIN |
| 2026-09-04 (Fri) | Nifty 50 | -80.4 | STRONG STBT (Bearish) | Bear Put Debit Spread (23900/23750 PE) | 23,897.70 | 23,881.90 | -0.07% | 55.77 | 48.27 | -13.45% | ₹-562.68 | LOSS |
| 2026-09-04 (Fri) | Bank Nifty | -77.5 | STRONG STBT (Bearish) | Bear Put Debit Spread (57400/56700 PE) | 57,369.65 | 57,343.35 | -0.05% | 249.36 | 243.94 | -2.17% | ₹-162.47 | LOSS |
| 2026-09-03 (Thu) | Nifty 50 | -87.1 | STRONG STBT (Bearish) | Slightly ITM Put (24000 PE) | 23,873.45 | 23,915.45 | +0.18% | 176.36 | 132.03 | -25.14% | ₹-3,324.64 | LOSS |
| 2026-09-03 (Thu) | Bank Nifty | -91.2 | STRONG STBT (Bearish) | Slightly ITM Put (58100 PE) | 57,380.60 | 57,492.65 | +0.20% | 858.25 | 744.18 | -13.29% | ₹-3,422.19 | LOSS |
| 2026-09-02 (Wed) | Nifty 50 | +27.7 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 23,914.45 | 23,997.95 | +0.35% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-02 (Wed) | Bank Nifty | +15.0 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 57,172.00 | 57,530.30 | +0.63% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-01 (Tue) | Nifty 50 | +18.3 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 24,055.80 | 23,825.20 | -0.96% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-09-01 (Tue) | Bank Nifty | -26.6 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 57,409.60 | 57,015.15 | -0.69% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-31 (Mon) | Nifty 50 | +14.7 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 24,080.40 | 24,077.05 | -0.01% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-31 (Mon) | Bank Nifty | +83.3 | STRONG BTST (Bullish) | Slightly ITM Call (57700 CE) | 58,024.95 | 57,560.30 | -0.80% | 796.88 | 471.48 | -40.83% | ₹-9,761.90 | LOSS |
| 2026-08-28 (Fri) | Nifty 50 | +35.9 | MODERATE BTST (Bullish) | Bull Call Debit Spread (24200/24400 CE) | 24,175.65 | 24,117.10 | -0.24% | 69.48 | 19.70 | -71.65% | ₹-3,733.62 | LOSS |
| 2026-08-28 (Fri) | Bank Nifty | +17.7 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 57,496.30 | 57,373.25 | -0.21% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-27 (Thu) | Nifty 50 | -88.2 | STRONG STBT (Bearish) | Slightly ITM Put (24200 PE) | 24,090.85 | 24,132.75 | +0.17% | 163.52 | 119.93 | -26.66% | ₹-3,269.14 | LOSS |
| 2026-08-27 (Thu) | Bank Nifty | -82.4 | STRONG STBT (Bearish) | Slightly ITM Put (58200 PE) | 57,509.95 | 57,470.45 | -0.07% | 828.04 | 815.26 | -1.54% | ₹-383.26 | LOSS |
| 2026-08-26 (Wed) | Nifty 50 | -84.1 | STRONG STBT (Bearish) | Slightly ITM Put (24350 PE) | 24,207.75 | 24,277.60 | +0.29% | 180.98 | 119.26 | -34.10% | ₹-4,628.94 | LOSS |
| 2026-08-26 (Wed) | Bank Nifty | -7.4 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 57,783.75 | 57,959.65 | +0.30% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-25 (Tue) | Nifty 50 | +54.7 | MODERATE BTST (Bullish) | Bull Call Debit Spread (24350/24550 CE) | 24,334.55 | 24,343.05 | +0.03% | 72.95 | 68.69 | -5.84% | ₹-319.78 | LOSS |
| 2026-08-25 (Tue) | Bank Nifty | +26.7 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 57,514.20 | 57,638.50 | +0.22% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-24 (Mon) | Nifty 50 | -4.0 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 24,219.05 | 24,184.45 | -0.14% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-24 (Mon) | Bank Nifty | +0.2 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 57,525.95 | 57,360.65 | -0.29% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-21 (Fri) | Nifty 50 | +4.8 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 24,252.00 | 24,285.05 | +0.14% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-21 (Fri) | Bank Nifty | +67.8 | STRONG BTST (Bullish) | Bull Call Debit Spread (57800/58800 CE) | 57,761.95 | 57,827.15 | +0.11% | 383.16 | 375.55 | -1.99% | ₹-228.29 | LOSS |
| 2026-08-20 (Thu) | Nifty 50 | -3.2 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 24,231.85 | 24,282.00 | +0.21% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-20 (Thu) | Bank Nifty | -13.5 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 57,495.90 | 57,613.20 | +0.20% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-19 (Wed) | Nifty 50 | -7.3 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 24,078.30 | 24,225.20 | +0.61% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-19 (Wed) | Bank Nifty | +16.6 | NO TRADE / NEUTRAL | Stay in Cash (no directional edge) | 57,239.75 | 57,567.05 | +0.57% | 0.00 | 0.00 | +0.00% | ₹+0.00 | NO_TRADE |
| 2026-08-18 (Tue) | Nifty 50 | -81.1 | STRONG STBT (Bearish) | Slightly ITM Put (24300 PE) | 24,154.90 | 24,163.05 | +0.03% | 190.20 | 168.03 | -11.66% | ₹-1,662.83 | LOSS |
| 2026-08-18 (Tue) | Bank Nifty | -73.1 | STRONG STBT (Bearish) | Slightly ITM Put (57900 PE) | 57,262.40 | 57,312.10 | +0.09% | 805.95 | 732.53 | -9.11% | ₹-2,202.47 | LOSS |

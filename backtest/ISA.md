# Daily strategies for a sterling ISA (2017-01-31 to 2026-12-17)

## The funds checked (WisdomTree and Leverage Shares, London-listed, in pence)

WisdomTree's 3x index funds trade every day since 2012. Leverage Shares' 3x sector funds list in London from December 2021, but Yahoo has no prices for them from December 2022 to April 2024, so they enter in April 2024. Signals: the US ETF at the US close for US markets (QQQ, SPY, SMH, GDX), the fund's own London prices for the FTSE 100, DAX and EURO STOXX 50; every trade at the next London open.

| Fund | Tracks | Issuer | Used from | Median GBP traded a day (last year) | Split / consolidation fixed | Untraded days repriced (backtest years) |
|---|---|---|---|---|---|---|
| LQQ3 | Nasdaq-100 3x | WisdomTree | before 2017 | 8,183,497 | - | 107 (2017: 17, 2018: 89, 2020: 1) |
| 3LUS | S&P 500 3x | WisdomTree | before 2017 | 536,786 | - | 121 (2017: 24, 2018: 94, 2020: 3) |
| 3UKL | FTSE 100 3x | WisdomTree | before 2017 | 955,869 | 2026-05-11 x0.05 | 1 (2018: 1) |
| 3LDE | DAX 3x | WisdomTree | before 2017 | 68,277 | 2026-05-11 x0.05 | 32 (2017: 6, 2018: 19, 2019: 2, 2020: 3, 2024: 1, 2025: 1) |
| 3LEU | EURO STOXX 50 3x | WisdomTree | before 2017 | 21,054 | 2026-05-11 x0.04 | 176 (2017: 32, 2018: 123, 2019: 4, 2020: 15, 2025: 2) |
| 3SMH | Semiconductors (SMH) 3x | Leverage Shares | 2024-04-16 | 110,757 | - | 1 (2025: 1) |
| 3GDX | Gold miners (GDX) 3x | Leverage Shares | 2024-04-16 | 339,747 | - | 1 (2024: 1) |
| 3UKS | FTSE 100 -3x | WisdomTree | before 2017 | 1,202,640 | - | 1 (2018: 1) |

Left out: 3XLF: barely trades (about GBP 300 a day; no price range on 26% of days); 3XLE: barely trades (about GBP 8,000 a day; no price range on 17% of days); 3ULS: S&P 500 -3x: its December 2022 consolidation ratio cannot be pinned down from the prices; 3LSI / 3LOI: silver and oil: one day of pence prices, or broken history from late 2020.

## Answer

Benchmark: the S&P 500 in pounds, 13.8% a year (16.3% in 2017-21, 11.3% in 2022-26). 390 settings on these funds; 2 beat it by 15% or more in both 2017-21 and 2022-26 with at least 60% winning trades.

**Recommended: US indices (2), one slot each: IBS < 0.1; sell close > 5-day avg.** Half the ISA in LQQ3 (Nasdaq-100 3x) and half in 3LUS (S&P 500 3x): buy a fund at the London open after its index (QQQ for LQQ3, SPY for 3LUS) closes in the bottom 10% of its day's range, sell at the London open after the index closes above its 5-day average, cash in between. It was picked after seeing the results, but 5 of the 6 IBS < 0.1 settings on these two funds beat the S&P in both halves and none trailed it by more than 1.3% in either half. The European index funds and the short funds made results worse; Leverage Shares' semiconductor and gold miner funds (prices only from April 2024) did not improve it.

Rows: the recommendation; the rule fixed in advance from the US nine-fund test (backtest/DAILY.md), before any London price was seen (the honest out-of-sample test of that idea); the setting with the best 2017-21 return among those that won at least 60% of their 2017-21 trades; then the settings that beat the S&P by 15% or more in both halves:

| Setting | CAGR | vs S&P 500 | 2017-21 vs S&P | 2022-26 vs S&P | Win rate | Trades per year | Avg hold (sessions) | Max drawdown | Worst year |
|---|---|---|---|---|---|---|---|---|---|
| US indices (2), one slot each: IBS < 0.1; sell close > 5-day avg | 32.0% | +18.3% | +22.4% | +14.4% | 70.4% | 37 | 3 | -33.0% | -4.5% |
| indices + semis and gold miners (7), one slot each: IBS < 0.1; sell close > prior high | 12.7% | -1.0% | -7.7% | +5.7% | 61.0% | 133 | 3 | -34.8% | -14.5% |
| US indices (2), one slot each: IBS < 0.2; sell RSI(2) > 70 | 28.3% | +14.5% | +30.3% | +1.1% | 67.6% | 52 | 4 | -49.1% | -26.2% |
| US indices (2), one slot each: IBS < 0.1; sell RSI(2) > 70 | 36.1% | +22.3% | +26.4% | +18.6% | 70.0% | 34 | 4 | -42.6% | -17.9% |
| US indices + semis and gold miners (4), up to 2 at a time: IBS < 0.1; sell RSI(2) > 70 | 30.8% | +17.0% | +17.4% | +16.6% | 67.4% | 36 | 4 | -50.1% | -25.2% |

By fund set and number of places:

| Funds and places | Settings | Median CAGR | Median vs S&P | Median 2017-21 vs S&P | Median 2022-26 vs S&P | Median win rate | Median max drawdown |
|---|---|---|---|---|---|---|---|
| US indices (2), one slot each | 30 | 20.9% | +7.1% | +4.9% | +3.6% | 69.8% | -41.6% |
| US indices + semis and gold miners (4), one slot each | 30 | 17.9% | +4.2% | -5.3% | +13.6% | 69.0% | -28.5% |
| US indices + semis and gold miners (4), up to 2 at a time | 30 | 23.3% | +9.5% | +3.0% | +15.0% | 68.2% | -47.6% |
| US indices + semis and gold miners (4), up to 3 at a time | 30 | 20.5% | +6.8% | -1.0% | +12.5% | 68.5% | -36.9% |
| WisdomTree indices (5), one slot each | 30 | 8.6% | -5.2% | -7.3% | -2.7% | 63.5% | -43.8% |
| WisdomTree indices (5), up to 2 at a time | 30 | 9.9% | -3.9% | -2.5% | -2.6% | 63.5% | -62.2% |
| WisdomTree indices (5), up to 3 at a time | 30 | 11.2% | -2.6% | -4.5% | -2.3% | 63.3% | -59.0% |
| indices + semis and gold miners (7), one slot each | 30 | 10.8% | -3.0% | -9.4% | +4.3% | 64.2% | -32.2% |
| indices + semis and gold miners (7), up to 2 at a time | 30 | 10.8% | -3.0% | -2.0% | -0.4% | 63.5% | -62.5% |
| indices + semis and gold miners (7), up to 3 at a time | 30 | 13.5% | -0.3% | -2.0% | +2.5% | 63.9% | -58.1% |
| 7 longs + FTSE 100 short (8), one slot each | 30 | 8.7% | -5.0% | -10.4% | +0.9% | 63.0% | -31.4% |
| 7 longs + FTSE 100 short (8), up to 2 at a time | 30 | 5.1% | -8.7% | -6.8% | -10.0% | 61.8% | -62.9% |
| 7 longs + FTSE 100 short (8), up to 3 at a time | 30 | 9.2% | -4.6% | -4.5% | -2.5% | 62.6% | -56.4% |

Adding the FTSE 100 3x short fund (bought after short rises while the FTSE is below its 200-day average) changed the yearly return by -3.1% (median over 90 settings; 0% improved) and the max drawdown by -0.5%.

Calendar years:

| Year | Recommended | Rule fixed in advance (7 funds) | S&P 500 in pounds |
|---|---|---|---|
| 2017 | +10.8% | +11.1% | +11.5% |
| 2018 | -4.5% | -14.5% | +0.4% |
| 2019 | +35.8% | +11.9% | +25.7% |
| 2020 | +120.8% | +20.5% | +14.7% |
| 2021 | +57.2% | +16.8% | +30.1% |
| 2022 | +13.6% | -4.6% | -8.6% |
| 2023 | +25.9% | +10.1% | +19.3% |
| 2024 | +54.8% | +14.1% | +27.2% |
| 2025 | +3.1% | +37.2% | +9.4% |
| 2026 | +36.7% | +32.9% | +12.1% |

Where the recommendation made its money (share of summed trade returns, trades): LQQ3 58% (187), 3LUS 42% (181).
Where the rule fixed in advance made its money (share of summed trade returns, trades): LQQ3 39% (173), 3LUS 26% (173), 3GDX 15% (56), 3SMH 15% (44), 3UKL 7% (270), 3LDE 3% (344), 3LEU -5% (254).

Worst trades of the recommendation: 3LUS 2022-06-10 to 2022-06-22 -21.7%, LQQ3 2022-06-10 to 2022-06-22 -20.7%, LQQ3 2018-12-17 to 2018-12-27 -19.6%, 3LUS 2018-01-30 to 2018-02-13 -19.5%, LQQ3 2025-02-24 to 2025-03-06 -18.6%.

## Without the biggest winners

2020 (the crash and the rebound) was the recommendation's best year. Its daily returns taken out, the rest chained together (all lines over the same years):

| Rule | All years | Without 2020 | Without its own best year | Max drawdown | Max drawdown without 2020 |
|---|---|---|---|---|---|
| Recommended | 32.0% | 24.6% | 24.6% (no 2020) | -33% | -33% |
| S&P 500 in pounds | 13.8% | 13.7% | 12.1% (no 2021) | -25% | -22% |
| Your current rule (LQQ3 above its 200-day avg) | 28.8% | 22.3% | 21.1% (no 2023) | -56% | -55% |
| LQQ3 buy and hold | 31.3% | 23.7% | 20.0% (no 2023) | -79% | -79% |

2017-21 without 2020: 23.2% a year against 16.7% for the S&P 500 in pounds (2022-26 unchanged). Trades in 2020: 44 of 368; win rate without them 69%.

With its best trades taken out (the money stays in cash for those sessions): 5 best: 26.8% a year (+13.0% against the S&P); 10 best: 23.1% a year (+9.3% against the S&P); 20 best: 17.4% a year (+3.6% against the S&P). The ten best: 3LUS 2020-03-23 +22%, LQQ3 2022-11-10 +20%, LQQ3 2020-04-21 +17%, 3LUS 2020-04-08 +15%, 3LUS 2020-04-21 +14%, 3LUS 2022-11-10 +14%, 3LUS 2020-05-13 +13%, LQQ3 2018-02-22 +12%, LQQ3 2024-05-01 +12%, LQQ3 2020-11-10 +11%.

## What the recommendation captures

Short-term overreaction in the index: a close in the bottom 10% of the day's range (QQQ / SPY, the 9:30-16:00 New York session, Alpaca daily bars) tends to be followed by a bounce over the next few days. Since 2017:

| Index | QQQ | SPY |
|---|---|---|
| Closes in the bottom 10% of the range | 239 (10% of days) | 236 (9% of days) |
| Next day after one | +0.40% (up 63%) | +0.15% (up 58%) |
| Next day, all days | +0.08% (up 56%) | +0.06% (up 55%) |
| Next 3 days after one | +0.87% | +0.57% |
| Next 3 days, all days | +0.24% | +0.17% |

The rule holds each fund only for that bounce (about 3 sessions; invested 20% of the time) and the 3x funds turn it into +1.6% a trade on average. The bounces are bigger when the market is volatile, and dips below the 200-day average pay more per trade:

| Index at the signal | Trades | Win rate | Average trade | Share of profit |
|---|---|---|---|---|
| Index above its 200-day avg | 290 | 70% | +1.4% | 69% |
| Index below its 200-day avg | 78 | 72% | +2.4% | 31% |
| calmest third (20-day volatility 4% to 14%) | 123 | 68% | +1.1% | 23% |
| middle third (20-day volatility 14% to 21%) | 122 | 72% | +1.5% | 31% |
| most volatile third (20-day volatility 21% to 88%) | 123 | 71% | +2.2% | 46% |

## Combined with your 200-day rule

The averages are simple moving averages (the plain mean of the last 200, or 5, daily closes; the live paper account uses the same). An exponential 200-day average would have given your rule 30.8% a year against 28.8%, with a max drawdown of -57% against -56%.

| Rule | CAGR | Without 2020 | 2017-21 | 2022-26 | Max drawdown | Worst year | Time invested |
|---|---|---|---|---|---|---|---|
| Recommended dip rule | 32.0% | 24.6% | 38.7% | 25.7% | -33% (Feb 2025 to Apr 2025) | -5% (2018) | 20% |
| Dip rule, buying only above the 200-day avg | 21.8% | 17.8% | 29.3% | 14.8% | -23% (Jan 2020 to Feb 2020) | -10% (2022) | 15% |
| Your current rule: LQQ3 above the 200-day avg | 28.8% | 22.3% | 45.2% | 14.4% | -56% (Feb 2020 to Apr 2020) | -44% (2022) | 83% |
| Your rule, plus dip trades in LQQ3 below the 200-day avg | 36.4% | 30.1% | 47.7% | 26.1% | -67% (Feb 2020 to Mar 2020) | -38% (2022) | 88% |
| Both funds: hold above the 200-day avg, dip trades below it | 35.5% | 28.4% | 50.2% | 22.4% | -53% (Feb 2020 to Mar 2020) | -29% (2022) | 88% |
| Half the ISA in your rule, half in the dip rule (reset each January) | 32.4% | 25.5% | 42.3% | 23.3% | -41% (Feb 2020 to Mar 2020) | -15% (2022) | 51% |
| S&P 500 in pounds | 13.8% | 13.7% | 16.3% | 11.3% | -25% (Feb 2020 to Mar 2020) | -9% (2022) | 100% |

Buying dips only above the 200-day average skips the 78 trades taken below it (21% of trades, 31% of the profit): a smaller drawdown for a lower return. Holding LQQ3 whenever the index is above its average and adding dip trades below it gives the highest return but the deepest fall, because the trend rule is still fully invested when a crash starts and the dip trades then buy into it. Splitting the ISA between the two rules sits in between.


## Two funds only: LQQ3 and 3LUS (the earlier test)

Generated by `python -m backtest.isa` on 2026-12-18. See the module docstring for the rules. Real London prices of LQQ3 (3x Nasdaq-100) and 3LUS (3x S&P 500) in pence; signals at the US close, trades at the next London open, 10 bps a side, sterling interest on idle cash. Benchmark: the S&P 500 in pounds, 13.8% a year (16.3% in 2017-21, 11.3% in 2022-26). Targets: at least 60% winning trades and 15% a year above the S&P 500.

208 settings tested; 16 reached both targets over the whole period and 3 in both 2017-21 and 2022-26.

By portfolio:

| Portfolio | Settings | Median CAGR | Median vs S&P | Median 2022-26 vs S&P | Median win rate | Median max drawdown | Beat S&P by 15%+ in both halves |
|---|---|---|---|---|---|---|---|
| LQQ3 alone | 52 | 19.8% | +6.1% | +2.8% | 69.0% | -42.2% | 1 |
| 3LUS alone | 52 | 8.5% | -5.3% | +1.5% | 69.6% | -48.1% | 0 |
| both funds, half each | 52 | 14.8% | +1.0% | +3.1% | 69.5% | -41.4% | 1 |
| one at a time, all in, more oversold first | 52 | 12.7% | -1.1% | -0.7% | 69.5% | -46.2% | 1 |

The pick chosen on 2017-21 only (best return among settings that won at least 60% of their 2017-21 trades) first, then the settings that beat the S&P by 15% or more in both halves:

| Setting | CAGR | vs S&P 500 | 2017-21 vs S&P | 2022-26 vs S&P | Win rate | Trades per year | Avg hold (sessions) | Max drawdown | Worst year |
|---|---|---|---|---|---|---|---|---|---|
| LQQ3 alone: IBS < 0.2, above 200-day; sell RSI(2) > 70 | 33.1% | +19.3% | +56.4% | -8.5% | 68.1% | 21 | 4 | -34.4% | -14.8% |
| LQQ3 alone: IBS < 0.1; sell RSI(2) > 70 | 43.7% | +29.9% | +42.5% | +18.9% | 68.4% | 17 | 4 | -45.2% | -10.8% |
| both funds, half each: IBS < 0.1; sell RSI(2) > 70 | 36.1% | +22.3% | +26.4% | +18.6% | 70.0% | 34 | 4 | -42.6% | -17.9% |
| one at a time, all in, more oversold first: IBS < 0.1; sell RSI(2) > 70 | 31.5% | +17.7% | +20.0% | +15.5% | 70.1% | 21 | 4 | -45.6% | -32.0% |

For comparison:

| Rule | CAGR | vs S&P 500 | 2017-21 vs S&P | 2022-26 vs S&P | Win rate | Trades per year | Avg hold (sessions) | Max drawdown | Worst year |
|---|---|---|---|---|---|---|---|---|---|
| Your current ISA rule: LQQ3 while QQQ is above its 200-day avg | 28.8% | +15.0% | +28.9% | +3.1% | 27.3% | 2 | 94 | -56.2% | -43.5% |
| Both funds, half each, while their index is above its 200-day avg | 23.1% | +9.3% | +21.4% | -1.2% | 32.7% | 5 | 84 | -50.2% | -42.0% |

## The steadiest family: buy when the index closes in the bottom 10% of its day's range (IBS < 0.1)

Every IBS < 0.1 setting, best first. Picked out after seeing the results, so treat the 2022-26 column as the realistic expectation rather than the whole-period one:

| Setting | CAGR | vs S&P 500 | 2017-21 vs S&P | 2022-26 vs S&P | Win rate | Trades per year | Avg hold (sessions) | Max drawdown | Worst year |
|---|---|---|---|---|---|---|---|---|---|
| LQQ3 alone: IBS < 0.1; sell RSI(2) > 70 | 43.7% | +29.9% | +42.5% | +18.9% | 68.4% | 17 | 4 | -45.2% | -10.8% |
| LQQ3 alone: IBS < 0.1; sell close > prior high | 37.4% | +23.6% | +33.7% | +14.6% | 71.1% | 18 | 4 | -41.4% | -13.1% |
| LQQ3 alone: IBS < 0.1; sell close > 5-day avg | 37.2% | +23.5% | +34.9% | +13.4% | 69.5% | 19 | 3 | -38.6% | -5.3% |
| LQQ3 alone: IBS < 0.1, above 200-day; sell RSI(2) > 70 | 36.1% | +22.4% | +46.4% | +2.8% | 69.6% | 14 | 4 | -37.8% | -16.6% |
| both funds, half each: IBS < 0.1; sell RSI(2) > 70 | 36.1% | +22.3% | +26.4% | +18.6% | 70.0% | 34 | 4 | -42.6% | -17.9% |
| both funds, half each: IBS < 0.1; sell close > 5-day avg | 32.0% | +18.3% | +22.4% | +14.4% | 70.4% | 37 | 3 | -33.0% | -4.5% |
| one at a time, all in, more oversold first: IBS < 0.1; sell RSI(2) > 70 | 31.5% | +17.7% | +20.0% | +15.5% | 70.1% | 21 | 4 | -45.6% | -32.0% |
| LQQ3 alone: IBS < 0.1, above 200-day; sell close > 5-day avg | 31.5% | +17.7% | +34.6% | +3.4% | 70.0% | 15 | 3 | -30.3% | -16.6% |
| both funds, half each: IBS < 0.1; sell close > prior high | 31.0% | +17.3% | +23.9% | +11.2% | 70.5% | 35 | 4 | -38.4% | -26.3% |
| LQQ3 alone: IBS < 0.1, above 200-day; sell close > prior high | 30.4% | +16.6% | +33.9% | +2.0% | 71.7% | 14 | 4 | -36.9% | -16.6% |
| 3LUS alone: IBS < 0.1; sell RSI(2) > 70 | 27.5% | +13.8% | +10.5% | +17.0% | 71.6% | 17 | 4 | -48.6% | -39.2% |
| one at a time, all in, more oversold first: IBS < 0.1; sell close > prior high | 27.4% | +13.6% | +23.0% | +5.2% | 70.2% | 22 | 3 | -43.6% | -35.4% |
| one at a time, all in, more oversold first: IBS < 0.1; sell close > 5-day avg | 26.8% | +13.0% | +17.8% | +8.7% | 70.2% | 24 | 3 | -43.3% | -27.4% |
| both funds, half each: IBS < 0.1, above 200-day; sell RSI(2) > 70 | 26.8% | +13.0% | +23.3% | +3.9% | 70.7% | 27 | 4 | -29.4% | -9.8% |
| 3LUS alone: IBS < 0.1; sell close > 5-day avg | 25.7% | +11.9% | +9.4% | +14.4% | 71.3% | 18 | 3 | -38.8% | -21.0% |
| one at a time, all in, more oversold first: IBS < 0.1, above 200-day; sell RSI(2) > 70 | 25.5% | +11.7% | +23.0% | +1.8% | 70.9% | 17 | 4 | -37.5% | -13.8% |
| 3LUS alone: IBS < 0.1; sell close > prior high | 23.9% | +10.2% | +13.6% | +7.0% | 69.9% | 18 | 3 | -44.5% | -38.6% |
| one at a time, all in, more oversold first: IBS < 0.1, above 200-day; sell close > prior high | 22.0% | +8.2% | +22.4% | -3.9% | 71.2% | 18 | 4 | -34.4% | -13.8% |
| both funds, half each: IBS < 0.1, above 200-day; sell close > 5-day avg | 21.8% | +8.0% | +12.9% | +3.5% | 70.0% | 29 | 3 | -23.2% | -9.8% |
| both funds, half each: IBS < 0.1, above 200-day; sell close > prior high | 21.5% | +7.7% | +18.0% | -1.3% | 70.5% | 27 | 4 | -29.5% | -9.8% |
| one at a time, all in, more oversold first: IBS < 0.1, above 200-day; sell close > 5-day avg | 20.7% | +6.9% | +16.5% | -1.6% | 70.7% | 19 | 3 | -32.7% | -13.8% |
| 3LUS alone: IBS < 0.1, above 200-day; sell RSI(2) > 70 | 17.0% | +3.2% | +2.1% | +4.3% | 72.0% | 13 | 4 | -36.4% | -18.4% |
| 3LUS alone: IBS < 0.1, above 200-day; sell close > prior high | 12.3% | -1.5% | +2.5% | -5.1% | 69.2% | 13 | 4 | -33.9% | -21.8% |
| 3LUS alone: IBS < 0.1, above 200-day; sell close > 5-day avg | 11.9% | -1.9% | -6.8% | +3.0% | 70.0% | 14 | 3 | -39.2% | -24.6% |

## Calendar years

| Year | LQQ3 alone: IBS < 0.2, above 200-day; sell RSI(2) > 70 | LQQ3 alone: IBS < 0.1; sell RSI(2) > 70 | both funds, half each: IBS < 0.1; sell RSI(2) > 70 | S&P 500 in pounds |
|---|---|---|---|---|
| 2017 | +44.2% | +39.5% | +15.1% | +11.5% |
| 2018 | +32.1% | +7.3% | -17.9% | +0.4% |
| 2019 | +36.1% | +54.5% | +46.1% | +25.7% |
| 2020 | +278.7% | +177.4% | +151.5% | +14.7% |
| 2021 | +49.3% | +51.1% | +65.3% | +30.1% |
| 2022 | -14.8% | +3.5% | +18.3% | -8.6% |
| 2023 | +25.1% | +61.6% | +36.9% | +19.3% |
| 2024 | +27.9% | +67.7% | +68.9% | +27.2% |
| 2025 | -9.1% | -10.8% | -5.4% | +9.4% |
| 2026 | -7.4% | +47.9% | +41.3% | +12.1% |

Worst trades of the 2017-21 pick: LQQ3 2025-02-24 to 2025-03-18 -28.4%, LQQ3 2018-03-14 to 2018-04-05 -20.9%, LQQ3 2026-10-07 to 2026-10-22 -18.9%, LQQ3 2022-01-14 to 2022-01-31 -18.0%, LQQ3 2023-10-16 to 2023-11-01 -13.6%.

## Would 3x short funds help? (tested on the US funds)

London prices of the short funds (e.g. 3ULS, the S&P 500 3x short) are not approved for this repository yet, so the question is answered on the US 3x funds, in dollars at the next US open: long TQQQ / UPRO after dips while the index is above its 200-day average, and short via SQQQ / SPXU after short rises (the mirror rules) while it is below. Two places, half the account each.

Across the 26 rule pairs, adding the short side changed the yearly return by -2.2% (median; 31% of pairs improved), the 2022-26 return by -2.9%, and the max drawdown by -10.8%. The short side alone: median 0.4% a year with 53% winning trades.

| Rule | Sides | CAGR | 2017-21 | 2022-26 | Win rate | Max drawdown |
|---|---|---|---|---|---|---|
| 3 lower closes, sell RSI(2) > 70 | long dips + short rips | 7.9% | 13.3% | 2.8% | 68.6% | -50.7% |
| 3 lower closes, sell RSI(2) > 70 | long dips only | 11.5% | 11.2% | 11.7% | 70.8% | -30.7% |
| 3 lower closes, sell close > 5-day avg | long dips + short rips | 9.1% | 12.2% | 6.1% | 66.2% | -32.3% |
| 3 lower closes, sell close > 5-day avg | long dips only | 10.3% | 8.7% | 11.9% | 69.5% | -32.4% |
| 3 lower closes, sell close > prior high | long dips + short rips | 8.4% | 10.4% | 6.4% | 66.2% | -41.8% |
| 3 lower closes, sell close > prior high | long dips only | 8.1% | 7.0% | 9.2% | 68.8% | -34.5% |
| 5-day low close, sell 5-day high close | long dips + short rips | 10.0% | 13.7% | 6.5% | 69.3% | -56.6% |
| 5-day low close, sell 5-day high close | long dips only | 17.3% | 20.1% | 14.7% | 72.0% | -34.1% |
| 5-day low close, sell RSI(2) > 70 | long dips + short rips | 11.0% | 19.3% | 3.3% | 69.1% | -56.6% |
| 5-day low close, sell RSI(2) > 70 | long dips only | 21.5% | 24.8% | 18.3% | 74.5% | -34.0% |
| 5-day low close, sell close > 5-day avg | long dips + short rips | 13.5% | 17.0% | 10.2% | 65.9% | -39.1% |
| 5-day low close, sell close > 5-day avg | long dips only | 18.8% | 21.0% | 16.7% | 70.1% | -35.1% |
| 5-day low close, sell close > prior high | long dips + short rips | 17.5% | 26.4% | 9.3% | 67.8% | -41.0% |
| 5-day low close, sell close > prior high | long dips only | 21.7% | 30.0% | 14.1% | 72.3% | -28.5% |
| 7-day low close, sell 7-day high close | long dips + short rips | 5.6% | 2.9% | 8.3% | 70.0% | -68.0% |
| 7-day low close, sell 7-day high close | long dips only | 15.8% | 23.0% | 9.1% | 71.9% | -35.8% |
| 7-day low close, sell RSI(2) > 70 | long dips + short rips | 14.9% | 20.4% | 9.6% | 68.8% | -50.3% |
| 7-day low close, sell RSI(2) > 70 | long dips only | 20.5% | 24.0% | 17.1% | 72.6% | -27.9% |
| 7-day low close, sell close > 5-day avg | long dips + short rips | 15.7% | 18.9% | 12.7% | 65.6% | -33.4% |
| 7-day low close, sell close > 5-day avg | long dips only | 16.9% | 20.9% | 13.1% | 69.2% | -26.5% |
| 7-day low close, sell close > prior high | long dips + short rips | 17.9% | 22.2% | 13.9% | 67.5% | -36.6% |
| 7-day low close, sell close > prior high | long dips only | 17.6% | 23.4% | 12.1% | 71.8% | -28.0% |
| IBS < 0.1, sell RSI(2) > 70 | long dips + short rips | 26.1% | 38.8% | 14.6% | 69.1% | -50.5% |
| IBS < 0.1, sell RSI(2) > 70 | long dips only | 28.4% | 45.3% | 13.5% | 74.1% | -29.7% |
| IBS < 0.1, sell close > 5-day avg | long dips + short rips | 29.5% | 43.1% | 17.2% | 66.8% | -33.2% |
| IBS < 0.1, sell close > 5-day avg | long dips only | 26.5% | 40.9% | 13.6% | 72.0% | -27.6% |
| IBS < 0.1, sell close > prior high | long dips + short rips | 28.9% | 35.7% | 22.4% | 69.9% | -38.5% |
| IBS < 0.1, sell close > prior high | long dips only | 25.5% | 42.7% | 10.5% | 74.9% | -27.9% |
| IBS < 0.2, sell RSI(2) > 70 | long dips + short rips | 22.5% | 40.7% | 6.7% | 68.0% | -49.2% |
| IBS < 0.2, sell RSI(2) > 70 | long dips only | 28.5% | 50.7% | 9.7% | 71.6% | -31.9% |
| IBS < 0.2, sell close > 5-day avg | long dips + short rips | 29.6% | 46.7% | 14.6% | 65.2% | -36.4% |
| IBS < 0.2, sell close > 5-day avg | long dips only | 30.9% | 52.0% | 13.0% | 68.9% | -29.8% |
| IBS < 0.2, sell close > prior high | long dips + short rips | 20.7% | 31.7% | 10.7% | 67.5% | -41.0% |
| IBS < 0.2, sell close > prior high | long dips only | 22.9% | 43.1% | 5.7% | 71.4% | -30.0% |
| RSI(2) < 10, sell RSI(2) > 70 | long dips + short rips | 6.8% | 10.1% | 3.6% | 70.5% | -50.4% |
| RSI(2) < 10, sell RSI(2) > 70 | long dips only | 9.3% | 8.6% | 10.0% | 71.0% | -32.7% |
| RSI(2) < 10, sell close > 5-day avg | long dips + short rips | 8.5% | 8.7% | 8.4% | 66.4% | -36.8% |
| RSI(2) < 10, sell close > 5-day avg | long dips only | 8.7% | 5.7% | 11.7% | 67.8% | -35.3% |
| RSI(2) < 10, sell close > prior high | long dips + short rips | 7.2% | 9.2% | 5.3% | 68.3% | -42.3% |
| RSI(2) < 10, sell close > prior high | long dips only | 5.8% | 5.1% | 6.4% | 69.2% | -35.2% |
| RSI(2) < 20, sell RSI(2) > 70 | long dips + short rips | 17.3% | 25.4% | 9.9% | 71.4% | -53.6% |
| RSI(2) < 20, sell RSI(2) > 70 | long dips only | 24.2% | 27.7% | 20.9% | 75.7% | -30.5% |
| RSI(2) < 20, sell close > 5-day avg | long dips + short rips | 17.5% | 21.2% | 14.0% | 67.7% | -41.5% |
| RSI(2) < 20, sell close > 5-day avg | long dips only | 20.6% | 22.0% | 19.3% | 71.7% | -33.7% |
| RSI(2) < 20, sell close > prior high | long dips + short rips | 20.0% | 25.8% | 14.6% | 69.9% | -44.8% |
| RSI(2) < 20, sell close > prior high | long dips only | 22.1% | 26.4% | 18.0% | 74.1% | -28.5% |
| RSI(2) < 5, sell RSI(2) > 70 | long dips + short rips | 9.6% | 7.8% | 11.4% | 72.5% | -41.3% |
| RSI(2) < 5, sell RSI(2) > 70 | long dips only | 9.3% | 7.5% | 11.0% | 73.3% | -26.7% |
| RSI(2) < 5, sell close > 5-day avg | long dips + short rips | 10.3% | 8.0% | 12.7% | 70.0% | -23.2% |
| RSI(2) < 5, sell close > 5-day avg | long dips only | 8.8% | 7.3% | 10.3% | 71.4% | -23.2% |
| RSI(2) < 5, sell close > prior high | long dips + short rips | 6.9% | 5.4% | 8.3% | 71.3% | -30.4% |
| RSI(2) < 5, sell close > prior high | long dips only | 5.4% | 4.3% | 6.4% | 71.9% | -26.7% |

Trend rules (hold the 3x fund above the 200-day average; below it hold cash, or the 3x short fund):

| Rule | CAGR | 2017-21 | 2022-26 | Win rate | Max drawdown |
|---|---|---|---|---|---|
| trend: TQQQ above 200-day, else cash | 32.0% | 50.7% | 15.7% | 27.3% | -57.8% |
| trend: TQQQ above 200-day, else SQQQ | 3.6% | 14.1% | -5.9% | 20.9% | -89.1% |
| trend: UPRO above 200-day, else cash | 18.3% | 30.5% | 7.4% | 40.7% | -51.2% |
| trend: UPRO above 200-day, else SPXU | -5.7% | -0.4% | -10.7% | 24.5% | -87.1% |

## Caveats

- 208 settings were tried; whole-period winners are flattered by selection. The pick was chosen on 2017-21 only, so its 2022-26 column is the honest test.
- 3x funds can lose most of their value in a crash, and nothing can be sold before the next London open after a US-close signal; the London open of a 3x fund can also have a wide spread.
- The short-side test uses US funds at the US open; London short funds trade at the London open, which the long-side results show can cost several points a year.
- Prices on days nothing traded: Yahoo often repeats the last price (about a third of 2018 for LQQ3 and 3LUS) and sometimes shows a false one (3LUS, 3LDE and 3LEU +15-27% on 26-27 June 2017, back the next day). Those days are valued at the price implied by the index since the last real price (fill_stale_prints; within about 2% a day of real prices where both exist), so trades happen on schedule as with a market maker's quote. Trading at the stale or false prices instead would move single years by more than ten points, so 2017-18 are the least certain years.

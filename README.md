# The JOSH crash test: 422 free MetaTrader 5 robots, six years of gold

We take free trading robots (Expert Advisors) whose makers share the source code, and run every one of them through the same six years in MetaTrader 5's own Strategy Tester. This is the table, one line per robot.

![A robot after the wall](img/hall.jpg)

**422 robots so far, and the table grows while the test machine works through its pile. 179 of the 348 that traded crashed. 169 were still running at the end, and 89 of those had more than they started with. 74 never made a trade.**

The interactive version, where every face goes dark on the day its account died: [joshautomated.com/crash-test](https://joshautomated.com/crash-test). You can send your own robot there, free.

## What ended them

| Cause | Robots | Of all crashes |
|---|---|---|
| bled out | 73 | 41 % |
| piled trades | 58 | 32 % |
| no stop loss | 35 | 20 % |
| too big | 7 | 4 % |
| more after a loss | 6 | 3 % |

## The days that took the most

| Day | Robots lost |
|---|---|
| 4 January 2021 | 12 |
| 5 January 2021 | 8 |
| 6 January 2021 | 7 |
| 26 February 2021 | 6 |
| 8 January 2021 | 6 |
| 7 January 2021 | 4 |
| 2 February 2026 | 3 |
| 11 January 2021 | 3 |

## The exam

| | |
|---|---|
| Market | XAUUSD, H1 |
| Period | 1 January 2021 to 19 December 2026 |
| Modelling | 1 minute OHLC |
| Account | $10,000, leverage 1:500, one broker's prices and spreads |
| Settings | the ones each robot comes with |
| Crashed | half of the account gone, or closed out by the broker's rule |

Many of these robots were made for another market or timeframe, or as examples to learn from. The table says what each did here, with its own settings, and nothing about the person who wrote it. That is why they have numbers and no names.

## Columns of `robots.csv`

`robot` our number, `end` how it ended, `crash_day`, `cause` the first thing that explains it (a rule, the same for all), `dollars_left_of_10000` (the balance on the last day; for a crashed robot its lowest point, because some climb back later), `trades`.

How the cause is found, in this order: the trades grew after losses; five or more trades were open the same way; no order ever carried a stop loss; a handful of losses was enough; everything else bled out, loss by loss. Two robots that end on the same day with the same money after the same number of trades are taken for two versions of one robot and counted once.

## Use it

CC BY 4.0. Name JOSH AUTOMATED and link to [joshautomated.com/crash-test](https://joshautomated.com/crash-test).

Simulated results. The past does not show what comes next, and nothing here is advice. MetaTrader is a trademark of MetaQuotes Ltd. We are not connected to them.

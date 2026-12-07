# EA Robustness Test and Overfitting Check

**Before you trust an EA's backtest, test it on price histories it has never seen and at higher spreads.** Attach this
MetaTrader 5 tool to the chart of the symbol your EA trades and it builds 50 new histories from real weeks of that
symbol, plus copies at higher spread. One Strategy Tester run tests your EA on all of them, and the panel reads the
results into one verdict in plain words, with the numbers behind it.

A backtest is one price path that happened once. This shows how much of your EA's result depended on that one path and
on the spread it was tested with. It never places an order, on any account, and holds no strategy or signals of its
own. It cannot tell you an EA will make money; it can show you when a backtest was luck.

## What you get

- **New price histories from real weeks.** 10 to 100 price worlds, 50 by default: the test period rebuilt from real
  weeks of your symbol, drawn at random, each turned upside down on a coin toss, every minute keeping its own spread.
- **A spread stress test in the same run.** The real period again at 1.5 and 2 times every minute's recorded spread,
  with your broker's commission charged to every world.
- **One Strategy Tester run.** The tester's "All symbols selected in Market Watch" mode runs your EA on every world,
  the copies and the real symbol.
- **An overfitting check in plain words.** Holds up, The backtest looks lucky, Fails on new histories, Higher spread
  breaks it, or Cannot judge, with every count drawn against its line and the band chance alone can move it.
- **Your Market Watch put back.** Delete the worlds and the test symbols are deleted and every symbol your Market Watch
  held is shown again.

## How it judges

- A good world is one where the EA made a profit and its equity drawdown stayed under 30%.
- **The backtest looks lucky** when it beat at least 90% of the worlds and the typical world made 25% of its profit or
  less; **Fails on new histories** when fewer than half the worlds were good; **Higher spread breaks it** when at 1.5
  or 2 times the spread it made nothing or lost. Every limit is a setting.
- **Cannot judge**, with the reason, when the results cannot support a verdict: a missing world or copy, a failed pass,
  under 10 worlds or 30 trades, no profit to test, every world the same (an EA that trades a fixed symbol), or a
  different number of trades on the exact copy (the EA needed more history first).
- The test symbols carry no commission, so the panel takes the commission a trade from the gap between the exact copy
  and the real symbol and charges every world by its own number of trades.

## What it is not

- Not a trading tool: it is an indicator, and it never places, changes or closes an order.
- Not a promise about the future: it shows when a backtest was luck, never what an EA will make.
- Not for the Strategy Tester itself, where a program cannot create symbols; it runs on a chart of your live or demo
  account and prepares the test the tester then runs.

![Test your EA on prices it never saw.](../../screenshots/RobustnessTest/banners/01-test-on-new-prices.png)

---

Current version: **1.00**, on MetaTrader 5, free

On the MQL5 Market: [EA Robustness Test and Overfitting Check](https://www.mql5.com/en/market/product/214922)

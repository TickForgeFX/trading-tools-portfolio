# Bar Replay and Manual Backtest Simulator

**Replay any date in your chart's history, bar by bar, and practise trading it without seeing what comes next.** Pick
a start on any chart and this MetaTrader 5 indicator rewinds it there, on every timeframe at once, while every
indicator on it sees only the bars replayed so far. Play, pause or step, place practice trades with an entry, a stop,
a target and a lot sized from your risk, and keep every result.

Hindsight makes every chart look easy. A replay takes it away: the bars arrive one at a time, you decide before the
next one appears, and you find out whether you would really have taken the trade. It never places a real order, on
any account, and there are no signals or strategy in it.

## What you get

- **Bar replay from any date.** Type a start or click a bar with Pick on Chart, and nothing after it exists until you
  play or step.
- **Every timeframe in step.** Also On opens the replay on more charts, M15, H4 and D1 by default. They move together,
  and you can put any indicator or drawing on them.
- **Play, Step and Jump To.** Seven speeds up to 120 one-minute bars a second, one bar at a time, or straight to a
  later time with every practice trade checked on the way.
- **Practice trades sized from your risk.** Long or Short draws the entry, stop and target, and the lot comes from your
  risk. Drag the entry away and the order waits as a limit or stop order.
- **Results you keep.** Balance, net change, total R, win rate and drawdown, a list of closed trades, and a CSV of
  every trade.

## How the replay and the fills work

- It makes a copy of the symbol, named like XAUUSD.replay, fed from your broker's own one-minute bars from the open of
  the first day of the history, so the candles on every timeframe up to D1 match the real chart up to the replay point.
  Your template and your indicators stay on the chart and calculate on the replay.
- Buys fill at the ask and sells at the bid, the ask being the bid plus that minute's own recorded spread. Inside each
  minute the price takes the path its open, high, low and close allow, and that path decides whether a stop or a
  target inside one minute came first. A gap past a stop fills where the price gapped to, and the slippage is in the
  export.
- Results are in your account's currency at today's tick value; on a symbol whose profit currency is not your
  account's, results on old dates are an approximation.
- **End Replay** puts the chart back on the real symbol, closes the extra charts, deletes the replay symbol and saves
  your trades to a CSV file in **File, Open Data Folder, MQL5, Files, TickForgeFX, Replay**.

## What it is not

- Not a trading tool: it is an indicator, and MetaTrader lets no indicator trade. The practice trades exist only
  inside it.
- Not for the Strategy Tester, which refuses a replay symbol. It runs on a chart of your live or demo account.
- Not unlimited history: how far back you can go depends on the one-minute history MetaTrader holds and on its Max
  bars in chart setting (at 100000 bars, about three months of gold or a currency pair).

![Replay any date. Trade what comes next.](../../screenshots/BarReplay/banners/01-replay-any-date.png)

---

Current version: **1.00**, on MetaTrader 5, free

On the MQL5 Market: [Bar Replay and Manual Backtest Simulator](https://www.mql5.com/en/market/product/213774)

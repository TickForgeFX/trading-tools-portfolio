# Automated Trading Journal

![Every EA on its own row: each EA's trades, net and curve on one card, manual trades as a row, and the room left before each prop firm limit](../../screenshots/AutomatedTradingJournal/banners/atjpro-hero-dark.png)

**See which of your EAs is earning its place, and why.** An automated trading journal that reads your account's
history, with nothing to type in, and gives every EA a row, manual trades too: its trades, its net after costs and a
curve. Nine tabs break each one down by symbol, costs, hour, session and its own backtest, beside the account's fills,
how your EAs move together and your prop firm limits. It never trades.

It is an indicator, so it goes on any chart, even beside the EA running there, and it never opens, changes or closes a
trade: MetaTrader lets no indicator do that. There are no notes, tags or screenshots to add, and no list of single
trades on the chart, because MetaTrader's History tab is that list. What it adds is the split MetaTrader does not
make: every result by EA, and what lies behind it.

## What you get

- **Results by EA.** Every magic number with a closed trade on its own row and manual trades as Manual, each trade
  kept with the EA that opened it, even when something else closed it.
- **Nine tabs of analysis.** Results, Symbols, Costs, Time, Fills, Prop firm, Together, Curves and Backtest, most of
  them for one EA or all of them, over the period you pick.
- **Prop firm tracker.** Daily and overall loss, profit target, trading days and a best-day consistency cap, each with
  the room left. It watches; it never acts.
- **Backtest against live.** Pair a Strategy Tester report with its EA and see how the EA has traded beside the
  report, rate for rate.
- **Fixed-lot what-if and CSV export.** Every trade at one lot size with one click, and the period written to files a
  spreadsheet opens.
- **Support from the developer.** Questions in the comments or by MQL5 message get a reply from me, not a support
  desk.

## Results by EA and magic number

- Each magic number is one strategy. Trades placed by hand, on the desktop or the phone app, carry magic number 0 and
  show as **Manual**.
- **A trade belongs to the EA that opened it.** MetaTrader stamps a closing deal with the magic number of whatever
  closed the position, so a journal that sorts deals by their own magic number hands a trade closed by a trade
  manager, a close-all script or your hand to someone else. This one keeps it with its EA.
- One trade is one position, from open to flat: partial closes and a netting add belong to it, and a netting reversal
  starts a new one.
- Name a strategy in **Strategy names**, such as 12345=Breakout, or join several magic numbers into one row:
  777+778=Grid. Unnamed, a strategy takes the comment at least half of its trades opened with, or Magic 12345.
- **Strategies to leave out**, such as 555; 666, takes them off the card and every tab but Fills and Prop firm, which
  always read the whole account, and the card says how many you left out.
- Net is profit plus swap, commission and fees on the trade's own deals.

## The card

- Pick the period: Today, Week, 2 weeks, Month or All, plus a custom range from the inputs. A trade belongs to the
  period its last exit falls in, and days start at the hour you set, in server time.
- The period's net profit leads, with a curve of the account's closed results and the trades, win rate and profit
  factor in three tiles, which make room first on a short chart. Then your strategies, best first, each with its
  trades, its net and a small curve, paged with **Next** when there are more than fit.
- With prop firm rules set, up to three sit at the foot of the card, the two loss limits as bars. **Details** opens a
  second card with the nine tabs. Drag the card anywhere, or from the inputs lock it in place or pin it to a corner.

## Nine tabs: equity curves, slippage, correlation and more

Click a strategy on the card and Results, Symbols, Costs, Time and Backtest show it alone; click it again for all of
them, or on Backtest for the list of your reports. Together and Curves stay on all the strategies shown, and Fills and
Prop firm on the whole account. The **?** on the detail card puts a line on what each figure means in place of the
figures, on any tab.

- **Results**: open positions and their floating result, kept apart from everything closed; win rate, net and profit
  factor; average win and loss; best and worst trade; the average per trade; the largest fall of the closed-trade
  curve; what costs took; the average time a trade was held.
- **Symbols**: each symbol's trades, win rate, net, profit factor and largest fall, the most traded first.
- **Costs**: commission (fees included), swap, their total, the cost per lot and, when the gross result is a profit,
  the share of it they took. It reports costs; it does not judge your broker.
- **Time**: net by the hour a trade opened, as 24 bars in server time, and four sessions: Asian, London, London and
  New York, New York. The defaults suit a server clock of GMT+2 in winter and GMT+3 in summer; three inputs move them.
- **Fills**: slippage in points, by symbol: how many fills landed worse than the price asked, the average and the
  worst. It measures fills that kept that price: an exit at a stop loss or take profit, and the entry of a limit or
  stop order. A market order is not measured: in our tests MetaTrader kept no asked price for one, so no slippage is
  ever claimed for it.
- **Together**: how your five most active strategies move together, as the correlation of their daily closed results,
  pair by pair. A pair needs at least 10 days on which either closed a trade before a number is shown.
- **Curves**: the five most active strategies' closed results through the period, on one time axis.
- **Prop firm** and **Backtest**: below.

## Backtest vs live

Save a Strategy Tester report as HTML, copy it into MQL5\Files and pair it with your EA's magic number in **Backtest
reports**, such as Breakout.htm=12345; Grid.htm=777, up to six. Click that EA and the Backtest tab sets its trades in
the period beside the whole report, rate for rate: trades a week, win rate, profit factor, average win and loss, the
average per trade, costs per lot and the time a trade was held. A trade is one position here, where the report's Total
Trades counts every exit, so the count can be lower than the report's. A report is used only when it is read whole: a
row in words it does not know, as a terminal set to another language may write, leaves it out, and the tab says so. A
report never enters the account's figures, the prop firm section or the export.

## Fixed-lot what-if and CSV export

- An EA that grows its lot with the account makes its early months look small. **At 0.10 lot** at the default, beside
  Details, puts every trade at the lot size you set in **What-if: every trade at this lot size**, its profit, swap and
  commission scaled to it, and the card says so. Fills, which counts points, and the prop firm figures stay as the
  account traded. Click it again for the account as it traded.
- **Export** writes the period to three CSV files: one row per strategy, one per symbol and one per closed trade, in
  MQL5\Files\TickForgeFX. Nothing leaves your computer.

## Prop firm limits: it watches, it never acts

- **Account size**: type it, or leave it at 0 and it is read from the history as the balance the challenge started
  with. If the history does not reach the first deposit, the panel asks you to type it rather than guess.
- **Daily loss**, as a percent of the account size, from the day's starting balance, its starting equity, the higher
  of the two, or the day's highest equity. The day is measured from your hour even if MetaTrader was closed then.
- **Overall loss**, from the account size or trailing the highest equity. A deposit under 5% of the balance buys no
  extra room; a larger one starts a new challenge, below.
- **Profit target** from closed trades, **trading days** counted by trades opened, or by trades opened or closed, as
  your firm uses, and the **best day** as a share of the total profit against your firm's consistency cap.
- The challenge starts at the latest deposit, withdrawal, bonus or correction of 5% or more of the balance after it
  (with none, at the first trade), unless you type a start date. A new start begins the target, the trading days, the
  best day and the trailing high again, and reads a size left at 0 again, so on a funded account that takes payouts,
  type the size and the start date.
- The highest equity is the highest it has read while running with its panel shown, plus, when the history reaches the
  account's first deposit, what the history shows for the moments the account held no open trade. A high reached while
  a trade was open and the journal was off is not seen, so keep it running if your firm measures from a high.
- Credit your broker adds is left out of every figure. It never closes a trade at a limit; our Daily Loss and Drawdown
  Risk Manager does that.

## Good to know

- It reads the account's whole history, so every trade shows up whichever chart, terminal or phone placed it, and one
  copy covers the account. A second copy on the same chart waits, and says so, until you remove one.
- It reads the history when attached, when your balance or open positions change, and once a minute. Every figure is
  in server time, the clock MetaTrader stamps every deal with.
- Hedging and netting accounts, both.
- Commission a broker bills as a separate account entry, rather than on the trade's own deals, is in the prop firm
  figures but in no strategy's net.
- If your broker has trimmed old history, a trade whose opening deal is gone goes to whatever closed it, and the
  detail card's footer says so.
- It measures what has happened and what is open now, and predicts nothing. The what-if rescales what happened; it
  does not say what will.

## About the demo

On this market a paid product's demo runs only in the Strategy Tester, where an account starts with no trades, so
there is nothing of yours to read. So in a **visual** test it shows a **sample month**: three made-up strategies and a
few manual trades beside a sample prop firm challenge, moved to end within the seven days up to the day your test
starts. Every period, row and tab works on it as it would on your account, the what-if included; the strategies, their
names, the challenge and the backtest report are the sample's own, so **Strategy names** and **Strategies to leave
out** change nothing there. The detail card's footer reads "A sample month, not an account". For your own EAs, attach
it to your account.

## Support

Ask in the comments or by MQL5 message and you get a reply from me, not a support desk. A bug report gets a fix rather
than a workaround.

Built by TickForgeFX.

---

Current version: **1.0**, on MetaTrader 5

On the MQL5 Market:

- MetaTrader 5: [Automated Trading Journal](https://www.mql5.com/en/market/product/206115)

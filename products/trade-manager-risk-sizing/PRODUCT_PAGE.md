# Trade Manager with Risk Sizing and Trailing Stops

![Move your stop and the lot size follows: real screens on gold, the stop dragged from 9.97 to 19.94 under the entry and the lot going from 0.10 to 0.05, the risk at the stop 99.70 (1.00%) in every frame](../../screenshots/TradeManagerRS/banners/01-move-the-stop.gif)

![The money at every line before you click: -95.00 (0.95%) at the stop, half off at 1R +47.50 then breakeven, the rest at 2R +95.00, from a lot of 0.10 sized for 1% risk](../../screenshots/TradeManagerRS/banners/02-money-at-every-line.png)

![Exits just before your levels: three lines drawn as a trader draws them; At Levels puts the target and both partial targets just under them](../../screenshots/TradeManagerRS/banners/06-at-your-levels.png)

**Size every trade to your risk, then let your rules manage it.** Drag your stop loss on the chart and the lot size is
calculated from the risk you choose, with the risk and the reward drawn on the chart and the money written on each
line. One button sends the order, or one click on the chart where the stop goes, with Click Entry armed. From then on break-even, partial closes and a trailing stop run on every tick, it
can close your trades, or move their stops to break-even once price allows, before the weekend and before high-impact
news, and a daily loss limit closes the trades it opened and refuses new entries from its panel once it is reached.

It never decides to trade on your account: there are no signals and no strategy in it. You choose the direction and
the levels; it does the arithmetic and runs your rules.

## What you get

- **Position size calculator.** The lot size for your risk, recomputed as you drag: a fixed amount of money, a percent
  of balance or equity, or a percent of an account size you type.
- **Risk and reward on the chart.** The loss at your stop, the profit at each partial target and at the take profit,
  drawn as zones with the money on each line, for the trade you plan and for an open trade.
- **Order panel in tabs.** Type your risk, how the stop is set and your partial targets right on the panel. The button
  names the order before it goes, for example "Buy 0.06". A second click confirms, on by default, and one press is one
  order, so a double click cannot open a second trade.
- **Trade manager.** Break-even, up to three partial targets you can drag on the chart, and eight trailing stop modes,
  with Close All, Close 50%, Set BE, Close Winners and Close Losers on the panel.
- **Daily loss limit and drawdown limit.** When either is reached, it cancels its waiting orders, refuses new entries
  from its panel and, by default, closes the trades it opened.
- **Open risk across the account.** What every open trade and pending order on the account would lose if each stop were
  hit, shown on the panel, with an optional cap and an optional check against your loss limits before each new trade
  from its panel.
- **Time exits and news protection.** Each off until you switch it on: close the trades it manages, or move their stops
  to break-even once price allows, before the weekend, when your trading hours end, or before a news release on
  MetaTrader's own economic calendar. Cancel this tool's pending orders left unfilled, and close a trade after a number
  of candles.
- **Support from the developer.** A user guide, 15 ready-made presets, and answers from me, not a support desk.

## Position sizing

- Drag the stop anywhere and the lot size recomputes, so one percent is one percent whether the stop is ten points
  away or two hundred.
- **Click Entry**: press Arm on the Plan tab (or Shift and C, with keyboard shortcuts on), then click the chart where
  your stop goes, under your entry for a buy or over it for a sell. The trade goes as the order button would send it,
  sized for your risk and through the same checks; arming counts as the first press, so the click needs no second one.
  One arm is one click; Escape or 30 seconds without a click disarms it. On a live chart only.
- Prefer a rule to a drag? Set the stop a fixed number of points or an ATR multiple behind price, and lock the take
  profit to a reward-to-risk multiple.
- It sizes with the loss value your broker uses, which on many CFDs and crosses differs from the profit value. A stop
  too tight to size gets two dashes and a reason, not an oversized lot.

## Risk and reward zones with the money on each line

- A zone from the entry to the stop with the loss and its share of your account, a zone from the entry to the take
  profit with the profit and its R, and a line at each partial target with its percent and the money that close takes.
- The numbers come from the same lot size the panel shows. With the Open tab picked, the zones are the open trade's:
  its own entry, stop, the partial targets it has not reached yet and its take profit, and a stop moved past the entry
  says what it keeps.
- One switch turns them off, and the partial target lines you drag with them: "Show the risk and reward zones, with
  the money on each line".

## The panel

- Tabs, one height in every state: Plan, Targets, Manage, Today and Open, and History when it is switched on. When a
  trade opens with none open, the card switches to the Open tab, and with several trades open, arrows step through
  them.
- Typed on the panel and kept for the symbol: the risk per trade in percent or money, how the stop is set, market or
  pending, each partial target's percent and R, the take profit's R, break-even after the first partial, the trigger
  unit (while no trade is managed), break-even and the trail. A setting changed later in the settings window replaces
  the one typed.
- Today's limits are shown, not edited on the panel. With the day's rules locked, a smaller typed risk applies at once
  and a larger one at the next reset.

## Break-even, partial closes and trailing stop

- **Break-even** at your trigger, locking a buffer beyond entry, then up to two further steps that lock more as the
  trade runs. Switch on "Also cover the trade's commission and swap" and each lock also pays the trade's commission and
  the swap charged so far; where price does not leave room for that yet, the plain lock goes in and the stop moves on
  once price allows.
- **Up to three partial closes**, each taken from what is left of the position. Drag a partial target on the chart and
  it stays at that price, or type its R on the panel. A trade placed with partial targets set on the panel keeps them,
  even if the settings change later.
- **Eight trailing modes**: a fixed distance, an ATR multiple, Chandelier, the last N candles, a moving average, the
  Parabolic SAR, a share of the trade's best profit, or level to level, beyond each level price clears once the trail
  has started.
- **Exit Style**: Quick, Balanced or Runner sets break-even, the partial closes, the trailing stop and the target in one
  press, all in R. A style changes how a trade ends; it is not an edge.
- **At Levels** on the Targets tab puts the take profit just before the first level 1R or more beyond the entry (with
  Keep the target at that R switched off; it is on by default), and the partial targets before the levels in between.
- **On Close** holds the entry until a candle closes beyond your entry line, then sends it at market, sized for your
  risk at that price.
- **The panel in eleven languages**, your terminal's own by default. The inputs, alerts and the Experts log are in
  English.
- **Triggers** in points, ATR multiples, R multiples or your account currency, R by default. R is the trade's own risk,
  from its entry to its first stop; a trade with no stop counts 1R as 1.5 times the ATR, by default. On a trade it did
  not open, R is taken from the stop it finds on that trade and then kept, but not while that trade is already further
  in profit than the stop's distance. It never widens a stop.
- **Every trade on the symbol**, from the panel, by hand, from the phone app or by another EA, or only the trades it
  opened.

## Daily loss limit and drawdown protection

Decide the most you are willing to lose in a day and in total, on your own account or on a prop firm challenge, and it
acts when a limit is reached.

- A daily loss limit and an overall drawdown limit as a percent of your account, with the room left shown on the
  panel. With the daily limit on, the panel also shows how many full stops at your risk still fit once every open
  trade's stop is counted.
- When a limit is reached it cancels its waiting orders and refuses new entries from its panel, and by default it
  closes the trades it opened. Closing trades it did not open is a separate switch, off until you turn it on, and it
  needs Manage set to every trade on the symbol.
- The day resets at the hour you choose, in server time, UTC, or Prague or New York time with their summer time
  changes.
- The overall limit measures from the highest equity it has recorded, by default. A withdrawal is not counted as a
  trading loss, and a deposit does not widen your limits.
- Optional rules for the day: a maximum number of trades, a pause after a loss, a stop after losses in a row, trading
  hours, and a lock that lets a setting be tightened at once but loosened only at the next reset. The lock slows you
  down; it cannot stop you.

## Open risk across the account

Before you place another trade, see what you already have on the line. The Today tab adds up what every open trade and
pending order on the account would lose from here if each stop were hit at its price, before commission and slippage:
on every symbol, whether it was opened by this tool, by hand or by another EA.

- Hover the Open Risk figure for the amount per symbol, largest first. A trade or order with no stop cannot be counted:
  the tile adds a "+", turns amber and names it.
- Stops Left counts the room your loss limits leave once every open stop is hit, so a trade already open counts against
  what you can still risk.
- Two checks before an order from the panel, both off by default: a cap on the total, as a percent of the account size
  your risk uses, with the new trade counted; and a refusal of any trade that, with every open stop hit at its price,
  before commission and slippage, could take you past your daily or overall limit. With either on, the panel also
  refuses an order while a trade or order on the account has no stop.
- A trade whose stop this tool holds on the chart's own symbol is counted at your stop, not at the wider safety stop at
  your broker. One held from another chart is counted at its safety stop, the larger figure.

## Time exits

Each is off until you switch it on, and each acts on the trades it manages on the chart's symbol: with Manage on its
default, every trade on that symbol, including trades opened by hand or by another EA. A trade already past its time
when you switch one on is acted on at once.

- Before the weekend, a number of minutes before the market shuts (30 by default): close the trades and this tool's
  pending orders, or move each stop to break-even as soon as price allows. The shut is read from the symbol's own
  trading sessions, so a symbol that trades every day has no weekend and nothing fires. New entries from the panel are
  refused in those last minutes.
- When your trading hours end, the hours set under the rules for the day: the same choice, for the trades opened before
  the hours ended.
- Pending orders this tool placed, cancelled when they are still unfilled after the minutes you set.
- A time stop that closes a trade after a number of candles of the timeframe you choose, H1 by default. The candle it
  opened in counts as one, so a trade opened late in a candle closes a little before that many full candles.
- The Today tab shows the next weekend exit, end of your hours or news window, whichever comes first, or the time stop's
  or the pending expiry's setting when none is coming, and an alert says what was done and why.

## News protection

Built on MetaTrader's own economic calendar, inside your terminal: no web request and no outside service.

- Before a high-impact release, or medium and high, in the currencies you list, or this symbol's own currencies when
  you list none: only refuse new entries, close the trades and this tool's pending orders, or move each stop to
  break-even when price allows. Off by default.
- The window opens the minutes you set before the release, 15 by default, and new entries from the panel stay refused
  until the minutes you set after it. Nothing is closed after the release: the point is to be out before the spike.
- Only releases with an exact time are watched. The Today tab shows the next one, with its currency and time today or
  its day and time later in the week, and "News Now" inside the window, unless a time exit comes sooner.
- If the calendar has not answered since the tool started, nothing is done: the tile says "No data" in amber, ahead of
  anything else, and an alert says so once. Once it has answered, a read that fails keeps the releases already read.

## Stops and targets placed by your levels

Drag your stop near a level and let go, and it lands a measured distance beyond the level instead of on it, where a
touch would take it out: 0.3 times the ATR by default, plus the spread on a sell. On an order block or a fair value
gap it goes beyond the far edge. A partial target, or the take profit when it is not locked to an R, lands just before
a level instead. Drag it again and it stays exactly where you put it.

It reads the horizontal lines and rectangles you draw with MetaTrader's own tools, with no indicator needed, and the
levels of any of our seven free indicators on the same chart: [SMC and ICT
structure](https://www.mql5.com/en/market/product/182687), [daily, weekly and monthly key
levels](https://www.mql5.com/en/market/product/183203), [pivot points](https://www.mql5.com/en/market/product/186251),
[volume profile](https://www.mql5.com/en/market/product/199693), [ICT
killzones](https://www.mql5.com/en/market/product/183024), [round
numbers](https://www.mql5.com/en/market/product/184780) and [ADR](https://www.mql5.com/en/market/product/183839).
With version 1.90 or later of the SMC and ICT one, the higher timeframe order blocks and fair value gaps it draws are
read as levels too, each named with its timeframe, like "H4 bullish OB".

## A hidden stop, with a real stop at your broker

Optionally, on the trades it opens, the tool holds your stop and sends a wider safety stop to your broker, so a closed
terminal or a lost connection never leaves the trade without a stop at your broker. Your stop closes the trade on a
touch, on a candle close beyond it, or after price stays beyond it for a number of seconds, and it waits out a spread
spike. The honest limit: your stop needs MetaTrader running, and while it is closed or your stop is waiting, price can
run on to the safety stop, so a trade can lose more than your stop allowed.

## Good to know

- Works on netting and hedging accounts, on any symbol your broker offers. It manages the symbol of the chart it is
  on: put it on each chart you trade. Beside another EA on the same symbol, use a second chart of that symbol and set
  Manage to "Only trades this tool opened".
- A partial needs a position big enough to split: where the smallest size is 0.01, Partial 1 needs 0.02 or more.
- Alerts by popup, sound, push to the MetaTrader mobile app or email. Optional: hotkeys (Shift and a letter), a
  history tab with win rate, profit factor and your best and worst day, and a CSV record of every order it sends.

## About the demo

On this market a paid product's demo runs only in the Strategy Tester. Place a trade from the panel there and watch
break-even, the partial closes and the trailing stop run as the test advances. The tester sends an Expert Advisor no
mouse or keyboard events, so the lines cannot be dragged, the stop cannot be placed by a level or by Click Entry, and hotkeys and the
panel's number fields do nothing there: move the stop with the Tighter and Wider buttons, shown only there, or set it in
Points or ATR mode, and set those values in the inputs. Alerts are not delivered in the tester, and the economic calendar does not exist there, so news protection
does nothing in a test and its tile says "No data". In a non-visual run on a netting account funded under 2000, which is
how this market's automated check runs it, it opens minimum-lot sample trades by itself and says so in the journal; in
a visual run it never trades unless you press a button.

## Support

After you buy, send me an MQL5 message for the user guide, a PDF that explains every input, and the 15 presets.
Questions in the comments or by MQL5 message get a reply from me, and a bug report gets a fix rather than a
workaround.

Built by TickForgeFX.

---

Current version: **2.70**, on MetaTrader 5

On the MQL5 Market: [Trade Manager with Risk Sizing and Trailing Stops](https://www.mql5.com/en/market/product/189281)

# Auto Breakeven Trailing Stop and Partial Close

![Manage every trade automatically: break-even, trailing stop and a partial close on the trades you already have open](../../screenshots/AutoTradeManager/banners/atm-hero-dark.png)

![Three tools, one attach: auto break-even, trailing stop and partial close](../../screenshots/AutoTradeManager/banners/atm-mechanics-dark.png)

A free position manager for MetaTrader 5. Attach it to a chart and it looks after the trades you already have open: it moves them to **break-even**, **trails the stop** as they run, and takes a **partial close** at your target. It never opens trades and never fires a signal. It only manages what is already there.

## What it does

- **Auto break-even.** Once a trade is a set number of points in profit, the stop jumps to entry, with an optional buffer so it locks a few points rather than exactly flat. Switch on "Also cover the trade's commission and swap" and the stop also goes far enough past entry to pay the trade's commission and swap.
- **Trailing stop, two ways.** Once the trade reaches a profit you set, the stop starts to follow price. Keep it a **fixed distance** behind, or place it just beyond the **extreme of the last few closed candles** so it tracks structure instead of a set gap. Either way it tightens only when it improves by at least your step, so it never spams tiny changes.
- **Partial take-profit.** At your target it closes part of the position, any percent you set, once per position, and can move the rest to break-even straight after.

Each rule is toggled on or off independently. Run just one, or all three together.

This one manages a trade you already opened. [Trade Manager with Risk Sizing and Trailing Stops](https://www.mql5.com/en/market/product/189281) manages it too, with three partial closes and seven trailing modes, and adds the two things this one cannot do: it sizes and sends the trade from a stop you drag on the chart, and a daily and overall loss limit closes the trades it opened and refuses new entries when it is reached, with the daily reset at the hour your prop firm uses.

## Trailing behind structure

Traders who trail by hand rarely use a fixed gap. They move the stop under the last swing. This does the same thing automatically:

- **Behind the last closed candles.** Pick how many candles to look back, and the stop sits just beyond the lowest low of that window on a buy, or the highest high on a sell.
- **Closed candles only.** The level comes from finished bars, never the one still forming, so it cannot shift under you mid-bar.
- **Its own timeframe.** Trail off H1 structure while you watch an M5 chart, or leave it on the chart timeframe.
- **A clearance you set.** Place the stop a little beyond the extreme rather than exactly on it, read in the same unit as everything else.
- **The same protections.** It still waits for your profit trigger, still only ever tightens, and still respects your minimum step.

## Trailing from the start, if you want it

Out of the box the trail moves a stop only once its level is past your entry. Switch on "Let the trail move the stop before break-even" and it also moves a stop that is still on the losing side, always tighter, never back. With a fixed distance, also set "Start trailing after this much profit" below that distance, or the trail starts with its stop already past your entry.

- **An example, in Money.** With "Start trailing after this much profit" at 0, a distance of 5 and a step of 0.1, a trade that reaches 0.50 up has its stop moved to where it would lose about 4.50, before commission and swap, unless its own stop is already closer. As the profit grows, the stop follows.
- **For one smooth trail, turn "Move the stop to break-even" off.** Left on, the stop still jumps to break-even at its own trigger. If you use the partial, turn "After the partial, move the rest to break-even" off too.
- **A trade with no stop gets its first one when the trail starts,** and it can sit on the losing side. A trade that goes straight into a loss gets none from it. In R the trade needs a stop of its own first.
- **Set the distance and the step in your unit.** The defaults are sized for points, so lower them when you switch to Money, ATR or R.

## Trigger units, your choice

Read every threshold above in whichever unit fits how you trade:

- **Points** (default), the classic fixed-distance behaviour.
- **ATR multiples**, so the same setup adapts to each symbol's volatility.
- **R multiples**, where 1R is the trade's initial stop distance, so break-even and targets are expressed in risk. For the truest R, attach the manager when the trade opens; it reads 1R from the stop present when it first sees the position.
- **Money**, in your account currency, so a trade moves to break-even after a set profit and trails a set amount behind.

One setting switches the unit for break-even, trailing and the partial together. Points is the default, so existing setups are unchanged.

## Alerts when it acts

The manager works silently, so this tells you the moment it does something. Get an alert the instant a trade moves to **break-even**, the **trailing stop** starts, or a **partial** closes:

- **Your channels.** Popup, sound, push notification to the MetaTrader mobile app, or email. Turn each one on or off.
- **One alert per event, per trade.** Each event is announced once and never repeats, even after a terminal restart, so you are not pinged on every tick.
- **Per-event switches.** Get only the partial alert, or only break-even, if that is all you want to hear about.

## Who and what it manages

- **This chart's symbol, or every symbol.** One toggle.
- **By magic number, or everything.** Manage one EA's trades by its magic number, or leave it at 0 to manage every trade, the ones you placed by hand included: on this chart's symbol, or on the whole account with "Manage only this chart's symbol" off.
- **Or only your manual trades.** Switch on "Only manage manual trades" and it manages only trades with magic number 0, the number MetaTrader gives a trade you place by hand, so an EA trading under its own number is left alone. Trades from the MetaTrader phone app and the web terminal also carry 0 and are managed too. A trade sent through a trade panel carries that panel's magic number, so it is managed only if the panel uses 0, and this option cannot tell an EA that trades with 0 apart from your own trades.
- **Works the moment you attach it** to any symbol and any timeframe.

## Built to be safe

- **No signals, no entries.** It manages risk on open trades. It cannot open a position.
- **Stops only ever move to protect.** A stop is never loosened, only tightened toward profit.
- **One partial per position, and it remembers.** The partial-taken state is stored durably, so a reload, recompile or restart can never take a second partial off the same trade.
- **Respects the broker.** It normalizes volume to the lot step and never sends a stop inside your broker's minimum distance from price.
- **It tells you when it cannot act, and why.** With algo trading switched off the manager cannot touch a single trade, so the panel says so in red rather than looking like it is working. Break-even and the partial do the same: when break-even's lock sits past its trigger on every trade it manages, or the broker refuses the partial, or every trade still waiting for its partial is too small to split, that row reads **Unavailable** instead of passing over it in silence. The card has one note, at its foot, and it shows one reason at a time.

## The panel tells you what it has done

The card on your chart is not a list of switches. Each of the three rules shows its trigger and its live state, so you can see at a glance what has already happened to the trades you have open:

- **Break-even, trailing and the partial, each with its own state.** **Waiting**, **Done**, or **Done 1/2** when you are managing several trades at once.
- **Unavailable, with the reason.** When the break-even or partial row reads Unavailable, the note at the foot of the card gives the reason, unless another note is showing there, rather than the rule looking switched on while nothing happens.
- **A Next line.** It names which rule fires next and how far price has to travel to get there, in whatever trigger unit you chose.
- **Readable at any display scaling** from 100 to 200 percent, and draggable to wherever you want it.

## What it does not do

It does not open trades, predict direction, or fire buy and sell signals. You (or another EA) open the trade, this looks after it.

**In the Strategy Tester** it opens small sample trades, which close at their own target or stop, so the test has activity, and it manages nothing there: a backtest shows no break-even, trailing or partial. On a live or demo account it never opens a trade, it only manages what is already there.

**Note on account type.** On a hedging account each position is managed on its own. On a netting account there is one position per symbol, so adding to it will not trigger a second partial.

**Note on the partial and lot size.** Both sides of a partial have to be a tradable size: the part it closes and the part it leaves open must each be at least your broker's minimum lot. On a symbol with a 0.01 minimum, a 50 percent partial therefore needs a position of 0.02 or more. Below that the partial is skipped rather than sent and rejected, and break-even and the trailing stop carry on as normal. When every trade still waiting for its partial is too small, the panel marks the partial rule Unavailable, and its note says why when no other note is showing.

**Note on commission and swap.** "Also cover the trade's commission and swap" is off by default, so existing setups are unchanged. Switched on, it adds to the lock the commission the trade paid to open, the same again for closing it, and the swap charged so far. A swap credit counts too, though the stop never ends up closer to entry than your plain buffer. If your broker charges the whole commission when the trade opens, the stop covers a little more than it needs to. Swap charged after the stop has moved is added only with "Move the stop to break-even" on, while the trade is past its trigger, and slippage when the stop is hit is not included. If your broker charges no commission when the trade opens, and books it all on the close or at the end of the day or month, only the swap is covered.

Free. Works on any symbol and any timeframe.

Built by TickForgeFX.

---

Current version: **1.90**, on MetaTrader 5 and MetaTrader 4

On the MQL5 Market:

- MetaTrader 5: [Auto Breakeven Trailing Stop and Partial Close](https://www.mql5.com/en/market/product/184556)
- MetaTrader 4: [Auto Breakeven Trailing Stop and Partial Close MT4](https://www.mql5.com/en/market/product/214296)

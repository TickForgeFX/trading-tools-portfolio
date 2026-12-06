# Daily Loss and Drawdown Risk Manager

![Your loss limits, enforced: the daily loss and overall drawdown card, acting across the whole account at a line you set short of the limit](../../screenshots/DailyLossDrawdownRiskManager/banners/rm-hero-dark.png)

![Every limit, one card: the card unedited on a live gold chart, on a demo account](../../screenshots/DailyLossDrawdownRiskManager/banners/rm-chart-dark.png)

**Enforce your daily loss limit and max drawdown on the whole account, from one chart.** Whoever opened the trade, you
by hand, the phone app, another EA or a copied signal, it acts at a line you set short of the limit: it closes every
position, deletes every pending order and closes anything opened until the lock ends. Optional rules cap the risk on
one trade, open positions, lots and trades a day.

It never opens a trade on your account, and the only things it ever does to a trade are close it or give it a stop: no
entries, no signals, no trade management. What goes wrong with a risk manager is rarely a missing feature. It is a
limit that fires late, a setting that means something other than its name, a lock that editing the inputs quietly
undoes, or trades closed that nobody expected it to touch. Each has a plain answer below.

## What you get

- **Daily loss limit and max drawdown.** In money or a percent, the overall limit fixed from your account size or
  trailing the highest equity, measured on equity as most prop firms count it.
- **It acts before the limit, not after.** At 90 percent of a limit by default, with a warning at 80, both yours to
  set, so a gap or a slow fill has room before your firm's line.
- **A lock that holds.** Restarting MetaTrader or attaching the tool again does not lift it, no edit to the inputs
  loosens it before the next daily reset, and anything opened under the lock is closed as soon as it appears.
- **Rules for every trade.** A cap on what one trade may risk by its stop, a stop added to a trade without one,
  allowed symbols, most open positions and lots, most trades a day, and a stop after losses in a row.
- **A record of everything it did.** A CSV row for every action with the broker's reply, and alerts by popup, push to
  your phone and email.
- **Support from the developer.** Questions in the comments or by MQL5 message get a reply from me, not a support
  desk.

## Prop firm challenge setup

- **Account size**: the challenge size, for example 100000, or the size your own limits are measured from. Left at 0,
  it takes your balance on the first run.
- **Daily loss limit** and **Overall loss limit**, 5 and 10 percent out of the box, in money or as a percent of the
  account size.
- **Daily baseline**: the balance or the equity at the start of the day, the higher of the two, or the day's highest
  equity. **Daily reset hour**: when your firm's day rolls, in server time.
- The overall limit is a fixed floor from the account size by default, as most challenges use. One dropdown makes it a
  trailing drawdown from the highest equity, and then a percent is of that high point. If your firm trails a fixed
  amount, set that limit in money.
- Every other rule is off until you set it.

## Daily loss limit and max drawdown, enforced

- At the line it closes all positions on every symbol, the biggest exposure first, and deletes every pending order. A
  close the broker refuses is sent again at the next price: at once after a price refusal, after a wait of at most 30
  seconds after any other. Every attempt goes in the log with the broker's reply.
- Anything opened while the lock stands is closed as soon as it appears, checked on every tick and every second while
  MetaTrader runs with the tool attached.
- Losses are measured on equity, so a floating loss counts. Credit your broker adds is left out, so it can never hide
  a loss.
- A daily lock ends at the daily reset. An overall lock stands until you ask to clear it, until your equity is back
  where it was measured from, or until switching that limit off takes effect.
- The day is measured from its reset even if MetaTrader was closed then: a stop that filled overnight counts toward
  today. With an equity baseline, trades open at the reset are valued at that moment's prices from the chart history;
  if those cannot be read within a minute, the Experts log says so and the day is measured from the trades as they
  stand.
- **The honest limit:** the margin before your firm's line absorbs a gap or a slow fill, but a move bigger than the
  margin can still pass it, and it acts only while MetaTrader is running with it attached.

## A lock that holds

- With the overall limit on, as it is by default, restarting MetaTrader does not lift it, and neither does removing
  the tool and attaching it again. It is kept under the account's login number, so a lock on one account does not
  follow you onto another.
- **Editing the inputs does not undo it.** A stricter loss limit applies at once; a looser one, switching a limit off
  included, waits for the next daily reset or a clear you ask for, and the Experts log says so. The two daily counts,
  Watch only and the account size follow the same rule. A new account size normally reaches the daily limit only at
  the next reset or a clear, and, while a loss limit is on, a larger one reaches the risk per trade only then too. The
  rules for each trade take a new value at once.
- **Clearing is a request, not a switch.** Set **Ask to clear a tripped lock** to true and it takes effect 30 minutes
  later if it is still true; set it back before that to cancel. When the clear lands, the inputs apply as typed,
  except **Daily reset hour** and a start-of-day **Daily baseline**, which wait for the next reset. What already
  happened keeps counting, so a lock that real losses tripped trips again at once, and one that a wrong setting
  tripped stays clear once the setting is corrected. Then set it back to false, or it cannot ask again.
- A setting it cannot accept, such as a warning at or above the act line, takes it off the chart with the reason in a
  popup by default and always in the Experts log. Nothing is enforced until you attach it again with settings it
  accepts, and a lock already standing is kept.

## Risk per trade and overtrading rules

Each is off until you set it, and each group has its own action: close the trade or only warn.

- **Most one trade may risk**, by its stop: the money lost if the stop fills, as a percent of the account size, or of
  the balance if both loss limits are off and no size is typed. Judged when the trade appears and again whenever its
  stop or size changes, not once the loss has happened.
- **A trade without a stop loss**: after the seconds you allow, it adds a stop at the risk limit (which needs the risk
  per trade set), closes the trade or warns. If price is already past where that stop would go, it closes the trade.
- **Symbols allowed**: a trade on any other symbol is acted on. A listed symbol your broker does not have stops the
  tool from starting, naming it in a popup by default.
- **Most open positions and most lots open in total**: the newest is acted on.
- **Most trades opened per day**, and **a stop for the day after losses in a row**, counted with swap, commission and
  fees. Only trades opened after a limit is reached are acted on.
- Trades already open when you first attach it, or attach it again on a later day, are warned about under these rules,
  never closed by them. The loss limits cover every trade from the moment they arm, because a limit that ignored some
  trades would not be a limit.

## Beside your other EAs and copied signals

- MetaTrader runs one Expert Advisor per chart, so this goes on a chart of its own and governs your other EAs' trades
  like any other. Nothing can be exempted: an EA that trades without a stop on purpose gets one added if that rule is
  set to add one, so set it to warn.
- When a program reopens a trade the lock has closed, on the same symbol within 15 minutes, the popup names it by
  magic number and comment and lists the Expert Advisors on that symbol's charts, the first time and every fifth time
  after.
- Optionally, once a lock has made the account flat, it closes MetaTrader, so the programs in it stop. It cannot stop
  trades from your phone or another terminal, and nothing closes those while MetaTrader is closed. Off by default, and
  never on an MQL5 VPS, where nothing would open it again.
- It cannot be backtested together with another EA, because the Strategy Tester runs one program at a time.

## Deposits, withdrawals and mistakes

- A deposit is not a gain and buys no extra room. A withdrawal is not a loss: it comes out of the profit above your
  deposits first, and the account size moves down only by the part that takes the balance below it.
- If the balance moves and the deal history cannot be read, the limits stand down rather than guess and the card says
  **Paused**. A lock already standing keeps closing what is opened.
- The first time it runs on an account, a loss limit already past its line does not arm: nothing is closed, the card
  says **Not armed**, and until that loss is back under the line it does not protect the account. On an account it has
  run on before, a loss taken while it was off still counts.
- With the overall limit measured from the account size, the default, a size typed with an extra zero is refused: the
  card says **Check the account size** and neither loss limit arms until it is corrected, unless a lock is standing.
  Under a trailing limit, or with it off, an extra zero is not caught and makes every percent limit ten times wider,
  so check the size the card shows.

## The card, the log and alerts

- **Room before it acts**, in your account currency, to whichever limit is nearer, then the daily and overall loss as
  bars with their state: Clear, Near the limit, Reached, Locked or Not armed. Then the account size and where it came
  from, the counts for the rules you switched on, and the last thing it did and why.
- One CSV file per account login in MQL5\Files: the time, the rule, the ticket, symbol, side, volume, magic number,
  price and the broker's reply. It records what the tool did; warnings stay in the Experts log. Each row is written on
  its own, so a crash loses nothing already written.
- Alerts by popup with a sound, push to the MetaTrader app and email, each switchable; push and email need setting up
  in MetaTrader's options first.
- Drag the card anywhere, lock it in place, or pin it to a corner.

## Good to know

- Put it on one chart: one copy governs the whole account, and a second would act on the same trades.
- Netting and hedging accounts, both. On netting, each add to a position is judged as its own trade, and a rule closes
  only the volume that broke it.
- **Watch only** turns every rule into a warning. Switched on a running tool it counts as loosening, so the loss
  limits and the daily counts keep closing until the next daily reset, including a limit first reached after you
  switch.
- It is not a trade manager: no break-even, trailing stop or partial profit-taking; our Trade Manager does those for
  the trades on its chart's symbol. Our Automated Trading Journal shows the room left before your two limits and never
  touches a trade; this one acts on them.
- On MetaTrader 5 and MetaTrader 4, with the same settings, defaults and card. This listing is the MetaTrader 5 build.

## About the demo

On this market a paid product's demo runs only in the Strategy Tester, where a tool that places no trades would have
nothing to show. So in a **visual** test it opens trades of its own, with a comment starting "TFX demo", each built to
break a rule you have switched on, and the card shows that rule acting. Out of the box only the two loss limits are
on, so switch on the rules you want to watch first. Alerts are not delivered in the tester; the card and the log show
every event. One thing to know: in a non-visual run on a netting account funded under 2000, the setup this market's
automated check uses, it places minimum-lot sample trades and enforces nothing, and says so in the journal. Outside
the Strategy Tester it never opens a trade.

## Support

Ask in the comments or by MQL5 message and you get a reply from me, not a support desk. A bug report gets a fix rather
than a workaround.

Built by TickForgeFX.

---

Current version: **1.0**, on MetaTrader 5 and MetaTrader 4

On the MQL5 Market:

- MetaTrader 5: [Daily Loss and Drawdown Risk Manager](https://www.mql5.com/en/market/product/197828)
- MetaTrader 4: [Daily Loss and Drawdown Risk Manager MT4](https://www.mql5.com/en/market/product/197830)

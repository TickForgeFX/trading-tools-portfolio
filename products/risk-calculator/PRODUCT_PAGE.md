# Visual Risk and Position Size Calculator

![Drag your stop, the lot size follows: a live chart with the card, the loss and the profit zones](../../screenshots/RiskCalculator/banners/01-drag-your-stop.gif)

![The loss and the profit shaded on a EURUSD chart, with the money on each line](../../screenshots/RiskCalculator/banners/03-loss-and-profit.png)

Drag three lines onto your chart, your entry, your stop loss and your target, and read the exact **lot size** for the risk you set on the card, in percent or in money. It is a visual **position size and risk calculator**: the panel shows the money at risk in your account currency, the stop distance in points, and the reward-to-risk, all updated the moment you drop a line. **Your levels are remembered between sessions**, so the plan you set up is still there after a timeframe switch or a restart. No signals, no repaint.

## What it shows

- **Lot size** for the risk you set, a percent of your account or a fixed amount of money, respecting your broker's minimum, maximum and step.
- **Money at risk** in your account currency, commission included, and the percent of your account it comes to.
- **Stop distance** in points, from your entry to your stop loss.
- **Risk reward ratio** and the potential return at your take profit, both after commission.
- **Direction**, long or short, read from where your lines sit.
- **Margin needed** to open the trade at that size, in amber when it is more than your free margin. On futures, exchange stocks and some CFDs it cannot be worked out, and the card shows "--".

This one sizes the trade and stops there. [Trade Manager with Risk Sizing and Trailing Stops](https://www.mql5.com/en/market/product/189281) sizes it the same way and then does the rest: its button sends the order at that size, break-even, three partial closes and a trailing stop manage it, and a daily loss limit you set closes the trades it opened and refuses new entries when it is reached. A calculator, an order panel, a trade manager and a loss limit, in one.

## Set your risk on the card

The risk sits at the top of the card. Press minus or plus, or type the number you want, and switch between a percent of your account and a fixed amount of money with one click. The lot size follows at once, with no settings window to open. Your choice is remembered for each symbol and each account for 30 days after you last used it there, or until you change the risk in the settings.

## Commission is part of the risk

If your account pays commission, a losing trade costs you the stop and the commission, so both go into the lot size. The card reads what you pay from your own trades on that symbol in the last 90 days, or you type the amount per lot in the settings. If it finds no closed trade there, the card says so and counts none.

## See the loss and the profit on the chart

The space from your entry to your stop loss is shaded red and the space to your target teal, on the right side of the chart, with the money for each written on its line. Switch it off if you prefer a bare chart.

## Your plan stays where you put it

Entry, stop loss and target are saved per symbol and per account. Change timeframe, restart the terminal, come back tomorrow, and your three lines are where you left them. A plan you have not opened for 30 days is treated as stale and replaced with fresh defaults, so you do not come back to very old levels. Switch it off if you would rather start clean every time. When you do want a fresh plan, the panel has a **Reset plan to current price** button: one click to arm it, a second to confirm, so it never happens by accident.

## Nothing disappears when you zoom in

Zoom in tight and a level often sits outside the visible price range. Instead of the line simply vanishing, a small chip pins to the chart edge carrying the level's name, its price, and an arrow showing which way it lies. You always know where your stop loss is, even when you cannot see it.

## Let the target follow your risk

Set the reward-to-risk you want, and your target, the take profit you are planning for, follows entry and stop loss whenever you move them, so a target at twice your stop distance stays at twice your stop distance instead of being repositioned by hand every time. The R on the card is after commission, so it reads a little lower if you pay any. Switch it off to place the target freely.

## Optional entry alert

Set your levels, walk away, and get a popup, a sound, a push notification to the MetaTrader mobile app, or an email the moment price reaches your entry line. Off by default, and it announces once rather than on every tick.

## Why it helps

Position sizing is the part of risk management that is easiest to rush, and getting it wrong is how an ordinary losing streak turns into a blown account. Set your **risk per trade** (1% of balance by default), size off balance or equity, or type a fixed account size to plan a different number. If the account is too small for your chosen risk at a given stop loss, it falls back to the minimum lot and shows the real risk in amber, so you see it before you trade.

## What it does not do

It does not place trades, move your stop loss for you, fire signals, or predict direction. It is a lot size calculator, and it does the arithmetic correctly so you do not have to do it by hand. The decisions stay yours.

This lot calculator works on forex, metals, indices and crypto, on any timeframe. Free to use.

Built by TickForgeFX.

---

Current version: **1.60**, on MetaTrader 5 and MetaTrader 4

On the MQL5 Market:

- MetaTrader 5: [Visual Risk and Position Size Calculator](https://www.mql5.com/en/market/product/183000)
- MetaTrader 4: [Visual Risk and Position Size Calculator MT4](https://www.mql5.com/en/market/product/189789)

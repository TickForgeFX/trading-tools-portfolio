# Round Number Levels

![The levels price remembers: the majors solid and the half levels dotted, drawn automatically](../../screenshots/RoundNumberLevels/banners/rnl-hero-dark.png)

A free round-number indicator for MetaTrader 5. Attach it to any chart and it draws the psychological round-number price levels that traders watch: the major figures as solid lines, each labelled with its price, and the half levels between them as dotted lines. It follows price automatically as the market moves.

## What it does

- **Draws the round numbers for you.** The major figures and the half levels around current price, so you never mark them by hand.
- **Auto-scales to the instrument.** It reads the price and picks a round step near 1% of it: at today's prices, 100 pips on EURUSD, 50 dollars on gold and 500 points on US30. You can also set the spacing yourself.
- **Labelled and readable.** Every major level shows its price, and the labels are placed to read on both light and dark charts.
- **Follows price.** As the market moves into new territory, the levels re-centre automatically.

## How it is different from Daily Weekly Monthly Key Levels

That tool draws session highs and lows (previous day, week and month). This one draws round-number magnets. They answer different questions and work well side by side.

## Works with our trade manager

Put our [Trade Manager with Risk Sizing and Trailing Stops](https://www.mql5.com/en/market/product/189281) on the same
chart and its stop snaps to these levels, whichever of them you have switched on here: the round and half levels. Drag
the stop near one and let go, and it lands a small ATR buffer beyond the level. There is nothing to set up here: it
reads the lines this indicator draws. Both panels start in the top left corner, so drag one aside or set this one's
"Panel corner".

## What it does not do

It fires no signals, makes no predictions, and never trades. It draws levels, nothing more. No repaint.

The panel is draggable, lockable, and always stays fully on-screen. Works on any symbol and any timeframe. Free to use.

---

Current version: **1.20**

On the MQL5 Market: [Round Number Levels](https://www.mql5.com/en/market/product/184780)

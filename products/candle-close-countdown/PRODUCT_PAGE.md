# Candle Close Countdown Timer

![See the close on the price: the time left on the candle, on a tag at the current price](../../screenshots/CandleCloseCountdown/banners/01-close-on-the-price.png)

The time left on the candle, **on the price line itself**. A small tag at the current price counts down to the close, filled with the forming candle's colour. A panel in the corner adds a **progress bar** and a live countdown for the other timeframes, M5 to D1, at the same time, and an optional **alert** tells you a set number of seconds before a close. Counted on your broker's server time, to the second, and out of your way.

## What it shows

- **The countdown on the price.** A tag on the price line, at the price scale or just right of the forming candle (to its left when chart shift is off), ticking every second. It turns amber for the last ten seconds.
- **A progress bar.** How much of the current candle has already formed, at a glance.
- **M5 to D1 at once.** The next close of M5, M15, M30, H1, H4 and D1, a row each, with your chart's own timeframe as the big countdown above them, so you see a higher-timeframe close coming without switching charts. Turn on List M1 to add it, turn off any you do not need.

## Put it where you look

One setting, **Countdown tag on the chart**, places it: on the price line at the price scale (the default), on the price line beside the candle, or no tag, the panel alone. The tag follows the price as it moves. It never covers the candle that is forming: with chart shift off, where that candle sits at the right edge, the tag moves to its left on the same price line.

## Your colours

The tag takes the forming candle's colour from your own chart, up or down (on a line chart, the line's colour), with black or white text, whichever reads better on it. Choose TickForgeFX charcoal and ember instead, or a colour of your own.

## An alert before the close

Off by default. Set **Alert before a candle closes** to this chart's timeframe, the timeframes ticked for the list, or both, choose how many seconds before the close (10 by default, up to an hour), and get a popup, a sound, or a push notification to the MetaTrader app on your phone (with your MetaQuotes ID set in the terminal). Timeframes that close in the same second come in one alert. It alerts once per close per timeframe while the symbol trades: a candle that closes after the session has ended, such as the daily candle on a symbol that stops trading before midnight, gets no alert.

## Honest when the market is closed

When the symbol's trading session is closed, the tag and the list say **Closed** instead of counting down to a close that is not coming, and the panel counts down to the next open when your broker's session table gives it. Until the terminal has connected to your broker, it shows --:-- rather than a countdown taken from your computer's clock.

## Light on your chart

It redraws once a second, and only what changed. A new price moves the tag and nothing else.

## What it does not do

It fires no signals, makes no predictions and never trades. It is a clock, nothing more.

The panel is draggable, lockable, and cannot be dragged off the chart; choose its corner and offsets in the inputs, or hide it and keep the tag. Works on any symbol and any timeframe. Free to use.

---

Current version: **1.30**

On the MQL5 Market: [Candle Close Countdown Timer](https://www.mql5.com/en/market/product/184779)

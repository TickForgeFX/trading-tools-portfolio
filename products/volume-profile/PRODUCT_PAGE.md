# Volume Profile with Value Area and Naked POC

![See where the volume traded: the levels around price in one card, each joined to its line on the chart, with the day's profile, its POC and its value area](../../screenshots/VolumeProfile/banners/01-where-volume-traded.png)

![A profile for each week or month: one week of EURUSD on H4 and one month of gold on D1](../../screenshots/VolumeProfile/banners/05-weeks-and-months.png)

![Up and down volume: each row split into the minutes that closed up and the minutes that closed down](../../screenshots/VolumeProfile/banners/06-up-and-down-volume.png)

Where the volume traded: a volume profile for each day, session, week or month with its **POC, value area high and value area low**, and the **naked POCs** the market has not been back to, drawn to the right edge with their dates and prices. Built from one-minute bars on every timeframe, so the levels are the same on M5 and on H4, and a finished period's levels stay put once the history behind them is loaded.

## What it draws

- **A profile for each day**, or for each trading session, week or month ("Profile period"), drawn for the last 10 by default ("Profiles drawn on the chart"): the volume at each price as a histogram behind the candles, the value area in ember and the rest in a quiet grey.
- **The POC** (point of control, the price where the most volume traded) as a solid line, and the **value area high and low** as dotted lines.
- **Naked POCs**: a finished period's POC that no later bar has touched stays drawn to the right edge with its date and price, looked for over the last 20 profiles by default ("Look for naked POCs in the last N profiles"). Once price touches it, the line ends there and turns grey.
- **The developing POC** of the period still open, as a thin step line showing where it stood as the period built.
- **Up and down volume, optional:** each row in two strengths, the minutes that closed up strong and the minutes that closed down faint.
- **Optional, off by default:** a visible-range profile at the right edge of the chart, and a fixed-range profile between two dates, up to 120 days back where your one-minute history reaches that far, whose lines you can drag. Where either is drawn, the histograms under it step aside.

## The levels around price, in one card

A card lists the levels around price, up to four above and four below in price order, each with its price and its distance in points: always the prior period's POC, VAH and VAL and the POC of the one still open, then the nearest naked POCs in the room left, with a line counting any more. It also reads where price sits against the prior period's value area: Inside value, Above value or Below value. Four switches on the card turn the histograms, the up and down split, the value area and the naked POCs on and off on the chart; the card lists the levels whatever the switches show.

## Weeks and months

Set "Profile period" to Week or Month and everything works the same way: the prior week's or month's POC, VAH and VAL, the naked POCs of older ones, the card and the alerts. A week is the week of MetaTrader's own weekly candle and a month is the calendar month; if you move the start of the day, they move with it. Long profiles need a long one-minute history. With MetaTrader's default "Max bars in chart" of 100000, a forex symbol or gold holds about three months of it, and a market that trades every day, such as Bitcoin, about ten weeks, so expect two to four month profiles rather than ten. On charts above M1 the card's bottom line names the first week or month it could build in full. To go further back, raise that setting in Tools, Options, Charts and restart the terminal; it reaches as far as your broker keeps the data.

## Up and down volume

With "Split rows into up and down minutes" on, or the switch on the card, every row is drawn in two parts: the volume of the minutes that closed up, strong, and of the minutes that closed down, faint. A minute that closed where it opened counts half to each. It shows which way the minutes went while that volume traded. It is not buying and selling volume: forex and CFD symbols do not record who bought and who sold.

## Levels that do not move

Rows are sized from the average range of the 20 days before the period, divided into the number of rows you choose (30 by default) and rounded to a tidy step; a week's rows are about twice as tall and a month's about four times, because their ranges are wider. The size comes from each symbol's own range, so gold, an index and a forex pair each get rows that fit them without a setting to look up. Because only the past sets them, once the history behind them has loaded, a finished period's POC, VAH and VAL come out the same after a reload, on every timeframe, and on every day after. That needs the 20 days before the period: the oldest weeks and months your history reaches have fewer behind them, so their levels can shift a little as that history moves on.

## How the volume is counted

From one-minute bars, whatever the chart's timeframe: each minute's volume is spread evenly over the prices it traded, from its low to its high. It uses tick volume, or real volume where the symbol's bars are built from trades and carry it. The POC is the fullest row. The value area grows from the POC one row at a time, adding the fuller neighbour (the higher one on a tie), until it holds at least 70% of the period's volume (the share is a setting). Platforms stop this growth at slightly different points, so a VAH or VAL can sit a row away from another tool's. A naked POC counts as touched when a later bar's range reaches it, compared in whole ticks.

## Days, sessions, or a custom day start

By default a profile is your broker's day, the same days as its daily candles. You can move the start of the day to any server hour, for example to match a gold or index open, or switch to sessions: up to three windows a day, set in server time, by default Asia 01:00 to 09:00, London 09:00 to 15:00 and NY 15:00 to 23:00, each with its own profile and each one editable or off. In day profiles a short Sunday session is folded into Monday (a setting), while a market that trades a full Sunday, such as crypto, keeps it as a day of its own.

## It says what data it has

The card's bottom line names the data behind the profiles: "M1 tick volume", "M1 real volume", "Loading M1" with a percentage while history arrives, or, on charts above M1, "M1 only since" a date when the terminal holds less one-minute history than the lookback needs, for example when "Max bars in chart" is set low. A day whose start is missing from the history is left out rather than drawn wrong.

## Alerts, off by default

A popup, a sound, a push notification to the MetaTrader mobile app, or an email when price touches a naked POC, or when price reaches the prior period's POC, VAH or VAL. A naked POC announces itself once, when it is touched; the prior period's levels each announce once per period: per day, session, week or month. A prior POC that is still naked can announce under both alerts. A price gap across one of the prior levels counts as reaching it; a naked POC needs a bar that trades at its price. A prior level that price had already passed when the indicator started is announced at its next revisit, not the moment you attach it, and a naked POC touched before then is not announced.

## For your own EA

Six values in the Data Window, readable with iCustom: the prior period's POC, VAH and VAL, and the developing POC, VAH and VAL of each bar's own period as they stood at that bar's close. Values cover the profiled periods, about the last 22 by default or as many as your one-minute history holds, so earlier bars read empty, and the developing values are kept on D1 and lower.

## On MetaTrader 4

The MetaTrader 4 version is at 1.0. It draws the day and session profiles by the same rules, without the week and month profiles and the up and down split above. MetaTrader 4 has tick volume only. And a fresh MetaTrader 4 terminal holds about a day and a half of one-minute bars, so on charts above M1 the card first says "M1 only since" a recent date; scrolling a one-minute chart back, or the History Center, gives it more, and the indicator picks that up by itself.

## Works with our trade manager

On MetaTrader 5, put our [Trade Manager with Risk Sizing and Trailing Stops](https://www.mql5.com/en/market/product/189281) on the same chart and its stop snaps to these levels, whichever of them you have switched on here: the POC, VAH and VAL of the current and the previous period, and the naked POCs. Drag the stop near one and let go, and it lands a small ATR buffer beyond the level. There is nothing to set up here: it reads the lines this indicator draws. Both panels start in the top left corner, so drag one aside or set this one's "Panel corner".

## What it does not do

It does not place trades, give signals, or predict where price goes. It does not split volume into buying and selling, because tick volume has no side: the up and down split goes by how each minute closed. It does not draw TPO letters. On most forex symbols the volume MetaTrader shows is tick volume, the number of price changes, not traded contracts. It measures where activity sat; the decisions stay yours.

Day and session histograms draw on M1 to H4; above H4 a day holds too few bars for one, so higher timeframes draw the lines only. Week and month histograms draw up to D1. Where a whole period fits inside one candle, such as a day on W1, its lines have no room either: the card and the naked POCs still show. It works on any symbol and any account type. The histogram's colours are mixed from your chart's own background and text colours, so it suits a dark or a light chart; the card keeps its own dark style. The card can be dragged anywhere on the chart or locked in place. A timeframe change keeps its switches and puts a dragged card back in its corner.

## If you need me, I answer

Ask in the comments or by MQL5 message and you get an answer from me directly. If something is broken I want to know, and a bug report gets a fix rather than a workaround.

---

Current version: **1.10** on MetaTrader 5, **1.0** on MetaTrader 4

On the MQL5 Market:

- MetaTrader 5: [Volume Profile with Value Area and Naked POC](https://www.mql5.com/en/market/product/199693)
- MetaTrader 4: [Volume Profile with Value Area and Naked POC MT4](https://www.mql5.com/en/market/product/199703)

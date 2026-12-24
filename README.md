# TickForgeFX: Trading Tools for MetaTrader 5 and MetaTrader 4

TickForgeFX makes tools for MetaTrader 5, several with a MetaTrader 4 twin: indicators that read the chart, panels that read the account, and managers that size, protect and close trades. They are published on the MQL5 Market, a few paid and most free, and every free tool is a complete tool, not a demo of a paid one. There are no entry arrows, no strategies and no profit claims here: each tool measures, sizes, manages or closes on the rules you set, and the decisions stay yours.

## Paid tools

### Trade Manager with Risk Sizing and Trailing Stops

Size every trade to your risk, then let your rules manage it. Drag your stop loss on the chart and the lot size is calculated from the risk you choose, with the risk and the reward drawn on the chart and the money written on each line. One button sends the order, or one click on the chart where the stop goes, with Click Entry armed. From then on break-even, partial closes and a trailing stop run on every tick, it can close your trades, or move their stops to break-even once price allows, before the weekend and before high-impact news, and a daily loss limit closes the trades it opened and refuses new entries from its panel once it is reached.

![Move your stop and the lot size follows: real screens on gold, the stop dragged from 9.97 to 19.94 under the entry and the lot going from 0.10 to 0.05, the risk at the stop 99.70 (1.00%) in every frame](screenshots/TradeManagerRS/banners/01-move-the-stop.gif)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/189281). [Full description](products/trade-manager-risk-sizing/PRODUCT_PAGE.md).

### Daily Loss and Drawdown Risk Manager

Enforce your daily loss limit and max drawdown on the whole account, from one chart. Whoever opened the trade, you by hand, the phone app, another EA or a copied signal, it acts at a line you set short of the limit: it closes every position, deletes every pending order and closes anything opened until the lock ends. Optional rules cap the risk on one trade, open positions, lots and trades a day.

![Your loss limits, enforced: the daily loss and overall drawdown card, acting across the whole account at a line you set short of the limit](screenshots/DailyLossDrawdownRiskManager/banners/rm-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/197828) and [MetaTrader 4](https://www.mql5.com/en/market/product/197830). [Full description](products/daily-loss-drawdown-risk-manager/PRODUCT_PAGE.md).

### Automated Trading Journal

See which of your EAs is earning its place, and why. An automated trading journal that reads your account's history, with nothing to type in, and gives every EA a row, manual trades too: its trades, its net after costs and a curve. Nine tabs break each one down by symbol, costs, hour, session and its own backtest, beside the account's fills, how your EAs move together and your prop firm limits. It never trades.

![Every EA on its own row: each EA's trades, net and curve on one card, manual trades as a row, and the room left before each prop firm limit](screenshots/AutomatedTradingJournal/banners/atjpro-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/206115). [Full description](products/automated-trading-journal/PRODUCT_PAGE.md).

### Spread Swap and Broker Conditions Panel

Know your trading costs before you place a trade: the spread and your commission in your account currency at the lot size you trade, the swap per night, the margin, and the stop level and lot step that make a broker reject an order, on one card on your chart.

![What will this trade cost: spread and commission converted into your account currency at your lot size, on the chart](screenshots/BrokerConditionsPanel/banners/bcp-cost-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/194871) and [MetaTrader 4](https://www.mql5.com/en/market/product/195090). [Full description](products/broker-conditions-panel/PRODUCT_PAGE.md).

## Free tools

### Visual Risk and Position Size Calculator

Drag three lines onto your chart, your entry, your stop loss and your target, and read the exact lot size for the risk you set on the card, in percent or in money. The card shows the money at risk with your commission counted, the margin the trade needs and the reward-to-risk, and the loss and the profit are shaded on the chart.

![Drag your stop, the lot size follows: a live chart with the card, the loss and the profit zones](screenshots/RiskCalculator/banners/01-drag-your-stop.gif)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/183000) and [MetaTrader 4](https://www.mql5.com/en/market/product/189789). [Full description](products/risk-calculator/PRODUCT_PAGE.md).

### Auto Breakeven Trailing Stop and Partial Close

A free position manager for MetaTrader 5 and MetaTrader 4. Attach it to a chart and it looks after the trades you already have open: it moves them to break-even, trails the stop as they run, and takes a partial close at your target.

![Manage every trade automatically: break-even, trailing stop and a partial close on the trades you already have open](screenshots/AutoTradeManager/banners/atm-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/184556) and [MetaTrader 4](https://www.mql5.com/en/market/product/214296). [Full description](products/auto-trade-manager/PRODUCT_PAGE.md).

### SMC and ICT Structure Liquidity Dashboard

This Smart Money Concepts (SMC) and ICT indicator marks market structure with BOS and CHoCH, order blocks, fair value gaps, liquidity, premium and discount, and the trading sessions on your chart, then sums up the picture in one dashboard: your chart's own structure first, then M15, H1, H4 and D1. It also draws the order blocks and fair value gaps of a higher timeframe on the same chart, each tagged with its timeframe. Detection runs on closed bars, so nothing repaints.

![Structure marked as each bar closes: a break of structure and an H1 order block on a gold M15 chart](screenshots/SMC/banners/01-structure-as-bars-close.gif)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/182687). [Full description](products/smart-money-concepts/PRODUCT_PAGE.md).

### Candle Close Countdown Timer

The time left on the candle, **on the price line itself**. A small tag at the current price counts down to the close, filled with the forming candle's colour. A panel in the corner adds a **progress bar** and a live countdown for the other timeframes, M5 to D1, at the same time, and an optional **alert** tells you a set number of seconds before a close.

![See the close on the price: the time left on the candle, on a tag at the current price](screenshots/CandleCloseCountdown/banners/01-close-on-the-price.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/184779). [Full description](products/candle-close-countdown/PRODUCT_PAGE.md).

### Round Number Levels

A free round-number indicator for MetaTrader 5. Attach it to any chart and it draws the psychological round-number price levels that traders watch: the major figures as solid lines, each labelled with its price, and the half levels between them as dotted lines.

![The levels price remembers: the majors solid and the half levels dotted, drawn automatically](screenshots/RoundNumberLevels/banners/rnl-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/184780). [Full description](products/round-number-levels/PRODUCT_PAGE.md).

### ICT Killzone and Session Tracker

See the four ICT killzones and the four main trading sessions on your chart, each session's range measured, and a card that shows what is live now. The killzones are shaded behind the candles on New York time, each session gets a box from its high to its low with its size in points where it fits, and the card lists everything open now with its time left, then what opens next. Daylight saving is handled for every city, so nothing needs re-timing twice a year.

![Know which killzone you are in: the card shows the London Close killzone live with its time left, New York's session beside it, then what opens next, over the killzone columns and the session boxes on the chart](screenshots/SessionKillzoneTracker/banners/01-killzones-live.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/183024). [Full description](products/session-killzone-tracker/PRODUCT_PAGE.md).

### ADR Average Daily Range Meter

See how far this market usually moves in a day, how much of that range it has already used, and where the day runs out of room. The Average Daily Range (ADR) Meter draws the projected day high and low on your chart and can alert you when price reaches one, or when the day has spent a share of its average range that you choose.

![Has this market already done its day: the average daily range, how much of it is used, and the room left](screenshots/ADRMeter/banners/adr-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/183839). [Full description](products/adr-range-meter/PRODUCT_PAGE.md).

### Currency Strength Meter Multi Timeframe

A free currency strength meter for MetaTrader 5. It ranks the eight major currencies (EUR, GBP, AUD, NZD, USD, CAD, CHF, JPY) by how they are actually moving across the 28 major pairs, and shows which are strong, which are weak, and which way each one is turning.

![Which currency is winning, on every timeframe: the eight majors ranked, with timeframe alignment and momentum](screenshots/CurrencyStrength/banners/csm-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/184632). [Full description](products/currency-strength-meter/PRODUCT_PAGE.md).

### Daily Weekly Monthly Key Levels

The previous day's high and low, the weekly open, last week's range: the lines most traders redraw by hand every morning. Daily Weekly Monthly Key Levels draws them automatically from your broker's own candles and tells you how far price sits from each.

![The lines you redraw every morning: previous day, previous week and the opens, with the distance to each](screenshots/KeyLevels/banners/kl-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/183203). [Full description](products/key-levels/PRODUCT_PAGE.md).

### Pivot Points Classic Fibonacci Camarilla

Pivot points are support and resistance levels a large part of the market watches every session, and they are the same calculation on every chart. This Pivot Points tool builds them for you from the previous closed candle and draws them for you, with the central pivot, resistance and support each labelled and measured against current price.

![Every pivot, every session: Classic, Fibonacci and Camarilla pivots, grouped and measured against price](screenshots/PivotPoints/banners/pp-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/186251). [Full description](products/pivot-points/PRODUCT_PAGE.md).

### Basket Close Manager

If you run a grid, a hedge, or several trades toward one idea, you care about the whole basket, not each ticket. Attach this to a chart, set a total profit target, and it closes all your open trades at once the moment they add up to it.

![Your whole basket, one target: it closes your open trades together when their combined result reaches your number](screenshots/BasketCloseManager/banners/bcm-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/185323). [Full description](products/basket-close-manager/PRODUCT_PAGE.md).

### Trade Screenshots at Entry and Exit

Every trade's chart, saved by itself. Each time a trade opens or closes on your account, from an EA, the phone or your own hand, this MetaTrader 5 indicator saves a picture of that symbol's chart with the trade drawn on it and its details written in the corner, filed by day, with a page for each day you open in your browser. It never places, changes or closes a trade, and the pictures stay on your PC.

![Every trade's chart, saved by itself: at the open and at the close, with the trade drawn on it and its details in the corner](screenshots/TradeScreenshots/banners/ts-hero-dark.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/204774). [Full description](products/trade-screenshots/PRODUCT_PAGE.md).

### Volume Profile with Value Area and Naked POC

Where the volume traded: a volume profile for each day, session, week or month with its POC, value area high and value area low, and the naked POCs the market has not been back to, drawn to the right edge with their dates and prices. Built from one-minute bars on every timeframe, so the levels are the same on M5 and on H4, and a finished period's levels stay put once the history behind them is loaded.

![See where the volume traded: the levels around price in one card, each joined to its line on the chart, with the day's profile, its POC and its value area](screenshots/VolumeProfile/banners/01-where-volume-traded.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/199693) and [MetaTrader 4](https://www.mql5.com/en/market/product/199703). [Full description](products/volume-profile/PRODUCT_PAGE.md).

### Bar Replay and Manual Backtest Simulator

Replay any date in your chart's history, bar by bar, and practise trading it without seeing what comes next. Pick a start on any chart and this MetaTrader 5 indicator rewinds it there, on every timeframe at once, while every indicator on it sees only the bars replayed so far. Play, pause or step, place practice trades with an entry, a stop, a target and a lot sized from your risk, and keep every result.

![Replay any date. Trade what comes next.](screenshots/BarReplay/banners/01-replay-any-date.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/213774). [Full description](products/bar-replay-simulator/PRODUCT_PAGE.md).

### EA Robustness Test and Overfitting Check

Before you trust an EA's backtest, test it on price histories it has never seen and at higher spreads. Attach this MetaTrader 5 tool to the chart of the symbol your EA trades and it builds 50 new histories from real weeks of that symbol, plus copies at higher spread. One Strategy Tester run tests your EA on all of them, and the panel reads the results into one verdict in plain words, with the numbers behind it.

![Test your EA on prices it never saw.](screenshots/RobustnessTest/banners/01-test-on-new-prices.png)

On the MQL5 Market for [MetaTrader 5](https://www.mql5.com/en/market/product/214922). [Full description](products/ea-robustness-test/PRODUCT_PAGE.md).

## Custom work

Custom work is taken through [MQL5 Freelance](https://www.mql5.com/en/job).

## Contact

- MQL5: https://www.mql5.com/en/users/tickforgefx
- Email: TickForgeFX@protonmail.com

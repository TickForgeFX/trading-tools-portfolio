# Spread Swap and Broker Conditions Panel

![What will this trade cost: spread and commission converted into your account currency at your lot size, on the chart](../../screenshots/BrokerConditionsPanel/banners/bcp-cost-dark.png)

![The same spread at two sizes: ten points costs 10.00 at 1 lot and 20.00 at 2 lots](../../screenshots/BrokerConditionsPanel/banners/bcp-sizes-dark.png)

**Know your trading costs before you place a trade.** The spread and your commission in your account currency at the lot size you trade, the swap per night, the margin, and the stop level and lot step that make a broker reject an order, on one card on your chart. The spread is live, with a bar that shows where it sits between the lowest and highest it has seen today.

It never trades: it is an indicator that reads the symbol and does the arithmetic, and nothing on it can move your account. MetaTrader's Specification window lists the raw numbers for free. What it does not do is turn them into money at your size, or keep the spread in view while you wait for an entry. That is what this is for.

## What you get

- **Trading cost calculator.** The cost to open, in your account currency: the spread cost plus your commission at the lot size you set, with the spread shown on the row under it in points and in money.
- **Live spread monitor.** A bar between the lowest and highest spread seen today, a mark at the average, and one word for where it sits now: Tight, Normal or Wide, or Steady until it first moves.
- **Swap calculator.** What one night costs or pays, long and short, in your account currency at your lot size, also where your broker quotes the swap in another currency or as a yearly percentage.
- **Margin calculator.** What your lot size ties up, for currency pairs, metals, indices, oil and gas, crypto, stocks and futures, from the symbol's own contract terms, and your account leverage where MetaTrader uses it.
- **Stop level and lot step.** The distance inside which your broker rejects a stop, and the step your size has to fit.
- **Support from the developer.** Questions in the comments or by MQL5 message get a reply from me.

## Spread and commission in money

- The figure at the top is the cost to open: the spread cost plus your commission, for the lot size you set. Set it to the size you really trade and the figure is yours, not an example. Twelve points means nothing until you know what it is in money: twelve dollars on one lot of EURUSD.
- Commission is a field you fill in once, because MetaTrader gives a program no way to read it before you trade. Leave it at zero and the card says **Not set**, rather than a zero that would read as "this broker is free".
- Five-digit and three-digit quotes, indices, metals, crypto and cross pairs, not only the majors: the money comes from the symbol's own tick value and tick size, never from a dollar a point.

## Live spread monitor

- The spread is the figure on the card that moves most, so it gets a spread indicator of its own, the bar: where the live spread sits between the lowest and highest the card has seen, with a mark at the average.
- Under it, one word: **Steady** before the spread has moved at all, then **Tight**, **Normal** or **Wide**, so the state reads without relying on the colour.
- The range starts when you attach the card or change the timeframe, and resets at your broker's midnight, and the caption says which, **Since attach** or **Since 00:00**, so the range is never older than it claims. The card measures the range itself from the moment it starts, so it never shows one it did not see.
- This is the part that matters around a news release or a session open, when the Specification window cannot tell you what the spread is doing right now.

## Swap, margin, stop level and lot step

- **Swap long and short**, in money, for one ordinary night at your lot size. Brokers quote it in points, as an amount in some currency, or as a percentage a year, and the card turns each of them into your account currency where there is a rate for it. A yearly percentage is divided over 360 days, the way MetaTrader's own Strategy Tester charges it.
- **Margin** for your lot size, worked the way MetaTrader works it for almost every kind of symbol, with the fixed margin where your broker sets one. Checked against MetaTrader's own answer on more than 500 symbols of one broker, and the kinds that broker does not have on test symbols.
- **Stop level**: the distance inside which the broker will reject your stop. It is the one that catches people out on gold and indices.
- **Lot step**: the step your size has to fit, because the broker only takes sizes that are a multiple of it.

## It never guesses

Every figure on the card comes from the terminal or from a number you typed. Where a value cannot be converted, it prints the figure the broker gave and names the unit, and where there is nothing to work a cost or a margin from it says **Unavailable**, instead of quietly showing a wrong one. It is not a position size calculator either: for the lot size that risks a percent of your account at a given stop, we publish [one free](https://www.mql5.com/en/market/product/183000). That one sizes the position. This one prices it.

## Good to know

- Two inputs that matter: **Lot size to price**, the size every money figure is computed for, and **Commission per lot, round turn (0 = not set)**. The rest show and place the card.
- Open the card in any corner of the chart with **Panel corner**, or drag it anywhere. It stops at every edge with all of itself on screen, and it does not pan the chart while you move it. **Lock the panel in place (disable drag)** keeps it where it is.
- Readable at every Windows display scaling from 100 to 200 percent, on a light chart or a dark one.
- Two sizes at once: attach it twice with different lot sizes and give the second another **Panel corner**, so the two cards do not open on top of each other on a chart wide enough for both.
- Lot sizes below 0.01, which some brokers offer on crypto and stocks, are shown in full.
- No login and no server: nothing leaves your terminal.
- On MetaTrader 5 and MetaTrader 4, the same card; on MetaTrader 4 the margin is the platform's own figure and a yearly swap stays a rate.

## About the demo

On the MQL5 Market a paid product's demo runs only in the Strategy Tester. Run it in a visual test on any symbol: the swap, the stop level and the lot step there are your broker's own, and the margin is your broker's at the leverage and in the currency you set in the tester, so the figures are yours rather than a sample, and the spread moves with the tester's prices.

## Support

Ask in the product's comments on MQL5 or by MQL5 message and you get a reply from me, not a support desk. A bug report gets a fix rather than a workaround.

---

Current version: **1.10**, on MetaTrader 5 and MetaTrader 4

On the MQL5 Market:

- MetaTrader 5: [Spread Swap and Broker Conditions Panel](https://www.mql5.com/en/market/product/194871)
- MetaTrader 4: [Spread Swap and Broker Conditions Panel MT4](https://www.mql5.com/en/market/product/195090)

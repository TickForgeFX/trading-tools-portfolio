# ICT Killzone and Session Tracker

![Know which killzone you are in: the card shows the London Close killzone live with its time left, New York's session beside it, then what opens next, over the killzone columns and the session boxes on the chart](../../screenshots/SessionKillzoneTracker/banners/01-killzones-live.png)

See the four ICT killzones and the four main trading sessions on your chart, each session's range measured, and a card
that shows what is live now. The killzones are shaded behind the candles on New York time, each session gets a box from
its high to its low with its size in points where it fits, and the card lists everything open now with its time left,
then what opens next. Daylight saving is handled for every city, so nothing needs re-timing twice a year.

## The four ICT killzones

Asian 20:00 to 00:00, London Open 02:00 to 05:00, New York Open 07:00 to 10:00 and London Close 10:00 to 12:00, New York
time, the times most often given for them. They follow US daylight saving on their own. Drawn as soft columns the full
height of the chart, behind the candles, so they mark time without covering price, each named at the top where its
column has room. Each has its own switch, name, times and colour, and one setting sets how strong the shade is.

## Session boxes, measured

Sydney, Tokyo, London and New York, each boxed from its high to its low across its hours, for the last 1 to 14 days.
Only bars that open inside the session count, so a box never takes in the bar after its close, or Friday's last bar
into a weekend. Each box says how big the session was, such as "London 472 pts", where the box has room for it, and the
live session's box grows as it trades. Outlined or filled, in four outline styles.

## The card: what is live, and what is next

Under Live, every session and killzone open now with its time left, so the London and New York overlap shows both.
Under Opens next, the rest, soonest first. Its clock reads GMT, New York time, your broker's server time or your
computer's time. Outside your broker's weekly hours for the symbol it says Market closed and counts down to each session
and killzone. Draggable and lockable, kept on the chart, in the corner you choose, or hidden.

## On the clocks they belong to

The killzones stay on New York's clock all year; each session follows its own city's daylight-saving rule (Europe, US,
Australia, or none for Tokyo). Everything is drawn at your broker's chart time: on a GMT+2 broker in winter the London
box starts at 10:00 on the chart, which is 08:00 GMT. In the Strategy Tester, where MetaTrader gives every clock the
server's time, it takes your broker's clock as GMT+2, GMT+3 in US summer, and two tester-only inputs set any other fixed
offset.

## Alerts, quiet when the market is

A popup, a sound, a push notification or an email when a session or killzone opens or closes, with the killzones in or
out. Off by default. It asks your broker which hours it quotes your symbol each week and stays silent outside them (a
holiday is not in that weekly table), and several charts give one alert, not one per chart.

## Works with our trade manager

Put our [Trade Manager with Risk Sizing and Trailing Stops](https://www.mql5.com/en/market/product/189281) on the same
chart and its stop snaps to each session's high and low drawn here: drag the stop near one and let go, and it lands a
small ATR buffer beyond the level.

## Good to know

The boxes and columns are drawn up to H4 and are best from M1 to H1; on H4 each box is measured from the hourly bars. On
D1 and above only the card is shown. A finished session's box is measured once and left alone. It never trades and gives
no signals: it tells the time of the trading day and measures each session's range. Free to use.

---

Current version: **1.30**

On the MQL5 Market: [ICT Killzone and Session Tracker](https://www.mql5.com/en/market/product/183024)

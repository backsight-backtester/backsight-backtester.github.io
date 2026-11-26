# Backsight – Support

<p><a href="https://apps.microsoft.com/detail/9P6P7J256RCB?cid=support-site" style="display:inline-block;padding:0.7em 1.4em;background:#0067b8;color:#ffffff;font-weight:600;border-radius:6px;text-decoration:none;">Get it from the Microsoft Store</a></p>

![Backsight - Strategy Backtester](assets/backsight-hero.png)

Windows 10/11 · free 7-day trial · one-time purchase · no account needed

Backsight Strategy Backtester is a Windows app for backtesting chart setups: you draw Entry, Stop Loss and Take Profit on the chart,
and Backsight looks for similar situations in the market's past and shows how the trade would have played out there.

## How it works

**1. Draw your setup.** Draw a trade setup on the chart with a Position, horizontal lines, Fibonacci, a trendline, an EMA or an anchored
VWAP, and give each drawing its role: Entry, Stop Loss or Take Profit.

**2. Similar past situations.** Backsight looks for past moments where the chart structure around the price looked like it does now,
and places your setup there in the same way, relative to that structure.

**3. Each situation as a trade.** Every situation found is simulated as a trade: whether the order is filled, and whether the stop or
the target is reached first. Where the candles cannot show which came first, 1-minute data settles it.

**4. The result.** The result card shows the win rate with a confidence range, the expected result per trade in R, and how many orders
were never filled. Details explains every number.

Results exclude fees, slippage and funding, and they are not financial advice.

More: [Reading the result](results) · [Replay](replay)

**Contact:** cuestadev@proton.me – we usually answer within a few days.

## Report a problem

In the app: **Settings → Report a bug** (or the **?** button at the top). Describe what happened; technical information is shown
before sending and can be left out. You can also send the report by email instead.

## Requirements

- Windows 10 (version 1809 or newer) or Windows 11, 64-bit
- Microsoft Edge WebView2 Runtime (included in Windows 11 and current Windows 10; Backsight tells you if it is missing)
- An internet connection to Binance's public market data. Binance is not available in every country (for example the United States);
  where it is blocked, Backsight cannot load charts or market data and says so.

## Frequently asked

**Where does the market data come from?** From Binance's public market data (Spot, USDⓈ-M Futures and stock perpetuals).
No Binance account or API key is needed.

**Why does the first backtest of a market ask to download data?** Backtesting needs the market's full price history on your PC
(about 100 MB for BTCUSDT). Viewing the chart does not.

**How much disk space and memory does it use?** You decide in Settings: *Storage limit* (the oldest cached market data is removed
first; your strategies and results are never deleted) and *Memory limit for analyses*.

**How do I remove all data?** Settings → Clear Storage removes the downloaded market data; uninstalling Backsight removes everything.

**Purchases and refunds?** Backsight is sold through the Microsoft Store. Refunds and payment questions are handled by Microsoft under its Store policies.

**Is this investment advice?** No. Backsight shows what happened in similar situations in the past; that does not guarantee future
results, and results exclude fees, slippage and funding.

## Privacy

See the [privacy policy](privacy).

Backsight is not affiliated with Binance or TradingView. Charts by TradingView Lightweight Charts™.

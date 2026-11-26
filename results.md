---
title: Reading the result
description: What the Backsight result card shows - win rate with confidence range, break-even, expected result in R, outcome of all attempts and the details behind every number.
permalink: /results
---

# Reading the result

<p><a href="https://apps.microsoft.com/detail/9P6P7J256RCB?cid=support-site" style="display:inline-block;padding:0.7em 1.4em;background:#0067b8;color:#ffffff;font-weight:600;border-radius:6px;text-decoration:none;">Get it from the Microsoft Store</a></p>

After a search, Backsight shows a result card. The example below is a long setup on BTC/USDT, 15-minute chart.

[![Backsight result card](assets/backsight-result-card-top.png)](assets/backsight-result-card-top.png)

## Win rate

In the example the win rate is **27.0%**. That sounds low, but on its own it says little. What matters is the bar below it: the small mark at **18.6%** is the break-even win rate, the rate this setup needs to come out at zero, given how far Take Profit and Stop Loss are from the Entry. With a target much further away than the stop, a setup can win less than one trade in three and still make money.

The green part of the bar is the 95% confidence range: where the true win rate most likely lies. Because the whole range sits above the break-even mark, the card shows **Above break-even**. If the range crossed the mark, the result would be marked as unclear.

## Expected per trade

**+0.33 R** is the average result per trade. 1 R is the amount you risk between Entry and Stop Loss. So on average, each trade gained a third of the risk. The line below shows the range, from +0.14 to +0.51 R, based on 499 trades.

## Outcome of all attempts

The line under the two boxes shows how every attempt ended: won, lost, breakeven (here the stop was moved to the Entry and then hit), not filled (the Entry was never reached) and ambiguous (Entry and exit in the same 1-minute candle, so the order cannot be known). Not filled orders are not counted as losses.

## The details

Click **Show details** to see what the result is based on.

[![Backsight result details](assets/backsight-result-details.png)](assets/backsight-result-details.png)

- **Search:** how the past situations were found. Here 559 of 797 candidates matched, and after removing overlapping trades 500 were counted.
- **Direction, Entry, Exits:** the setup exactly as you drew it.
- **Management rules:** for example "Move SL to Entry when profit reaches 0.5%".
- **Order handling:** the exact rule for when an order is filled and when a stop or target is hit.
- **Market, Timeframe, Period:** which data was searched, here BTC/USDT from September 2019 to November 2026, in 4.1 seconds.

Below that, every count is listed: how many trades were set aside, how many could not be tested and why. Nothing is hidden.

Few trades mean a wide range. Results exclude fees, slippage and funding. Past results do not predict the future. Not financial advice.

[Home](./) · [Replay](replay)

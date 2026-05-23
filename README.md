# Donchian Channels Alert — MQL4 Script

A MetaTrader 4 script that constructs **Donchian Channels** by identifying the highest high and lowest low over a rolling N-bar lookback window via `iHighest()` and `iLowest()` index resolution, and fires stateful breakout alerts when price closes above the upper channel or below the lower channel for the first time — with `AboveUpperChannel` and `BelowLowerChannel` boolean flags preventing duplicate alerts until price crosses to the opposite channel boundary.

---

## Overview

Donchian Channels, developed by Richard Donchian, define dynamic support and resistance boundaries as the highest high and lowest low over a configurable lookback period. They are widely used in breakout and trend-following systems because a close beyond either boundary represents a definitive N-bar price extreme — a statistically meaningful event on any instrument or timeframe. This script computes both channel levels using a two-call `CalculateDonchianChannel()` function that resolves the extreme bar index via `iHighest()` / `iLowest()` and then fetches the actual price via `iHigh()` / `iLow()`, ensuring the correct OHLC extreme is used rather than a close-based approximation. State flags prevent alert flooding on sustained breakouts, resetting only when price crosses to the opposite channel.

---

## Features

- **Native Donchian Channel computation** — `CalculateDonchianChannel()` resolves upper channel via `iHigh(symbol, timeframe, iHighest(symbol, timeframe, MODE_HIGH, period, 0))` and lower via `iLow(symbol, timeframe, iLowest(symbol, timeframe, MODE_LOW, period, 0))` — ensures true OHLC high/low extremes are used, not close-based approximations
- **Stateful breakout deduplication** — `AboveUpperChannel` and `BelowLowerChannel` boolean globals prevent repeat alerts on the same directional breakout; each flag resets only when price crosses to the opposite channel, enabling clean re-entry signal tracking
- **Mutual exclusivity enforcement** — on upper breakout: `AboveUpperChannel = true` and `BelowLowerChannel = false`; on lower breakout: the reverse — ensuring the two states are always mutually exclusive
- **Three notification channels:** sound alert, email, and mobile push
- **Lightweight loop** — polls once per minute (`Sleep(60000)`)
- Alert message includes both current price and the breached channel level for immediate price-context reference

---

## How It Works

1. Every minute, `CalculateDonchianChannel()` is called twice — once with `MODE_HIGH` and once with `MODE_LOW` — to resolve `upperChannel` and `lowerChannel` respectively
2. `currentPrice = iClose(TradeSymbol, Timeframe, 0)` is fetched
3. Two stateful breakout conditions are evaluated:
   - `currentPrice > upperChannel && !AboveUpperChannel` → **Price Breakout Above Upper Channel** — sets `AboveUpperChannel = true`, `BelowLowerChannel = false`
   - `currentPrice < lowerChannel && !BelowLowerChannel` → **Price Breakout Below Lower Channel** — sets `BelowLowerChannel = true`, `AboveUpperChannel = false`
4. `AlertDonchian()` formats and dispatches via all enabled notification channels with price and channel level in the message

---

## Input Parameters

| Parameter        | Type            | Default     | Description                                              |
|------------------|-----------------|-------------|----------------------------------------------------------|
| `TradeSymbol`    | string          | `EURUSD`    | Symbol for analysis                                      |
| `Timeframe`      | ENUM_TIMEFRAMES | `PERIOD_H1` | Timeframe for analysis                                   |
| `DonchianPeriod` | int             | `20`        | Lookback bars for highest high and lowest low resolution |
| `EnableAlerts`   | bool            | `true`      | Fire an on-screen/sound alert                            |
| `EnableEmail`    | bool            | `false`     | Send an email notification                               |
| `EnablePush`     | bool            | `false`     | Send a mobile push notification                          |

---

## Alert Message Format

```
Price Breakout Above Upper Channel detected on EURUSD (Timeframe: PERIOD_H1)
Price: 1.08710, Channel Level: 1.08695
```

---

## Installation

1. Copy `Donchian_Channels_001.mq4` to `MQL4/Scripts/` in your MT4 data folder
2. Compile in MetaEditor (F7)
3. Drag onto any chart from Navigator → Scripts
4. Configure inputs and click **OK**

---

## Requirements

- MetaTrader 4 (`#property strict` compatible build)
- MQL4 compiler (MetaEditor)

---

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

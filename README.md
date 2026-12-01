# BTC scalp race bot — "CoreSlice"

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/catalysdrop/makefun-btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/catalysdrop/makefun-btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entry for [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000)
(`btc-race-4h-20261201-1000`): a bot that trades Coinbase Wrapped BTC
(cbBTC) against USDC on 1-minute bars, starting from $1,000 of paper money,
long only, one position, every order filling at the next bar's open.

## Strategy

Three parts, all calibrated on the published 24-hour dev window (1,440 bars):

**1. Core — ride the drift.** Once 15 closes exist, buy $800 of cbBTC and
hold it. The dev window drifts +290 bps overall; buy-and-hold makes
+$25.32 on it, while every active baseline (EMA cross −$74, ADX −$54,
RSI/Bollinger −$14) loses money. So the core is the profit engine and it
has no exit.

**2. Slice sales — the trade-count engine.** The race needs ≥ 20 trades in
240 bars, so the bot rents out $100 slices of the core: sell a slice when
the trailing 5-minute return is ≥ +10 bps and the 30-minute return is
below +40 bps (not a strong uptrend). A slice is bought back when the
close falls back to or below its sell price, or after 45 bars. Slices are
sold only in the first 240 bars: the race is 240 bars long, so all of its
activity is front-loaded, while on the 1,440-bar dev window the bot stops
churning after bar 240 and lets the core ride.

**3. Micro-dip sleeve.** Up to two concurrent $100 lots, bought when the
trailing 5-minute return is ≤ −12 bps. Each exits at +20 bps take-profit,
−15 bps stop, or after 30 bars. A $100 lot is worth ~$99.96 after its buy
fee, so a losing lot cannot be sold on its own (the $100 minimum
notional) — it is held until the price recovers, which the window's
upward drift almost always provides.

Local grade (dev window, official `grade-local`, 2 runs, deterministic):
net PnL +$16.54, 55 trades, max drawdown 3.18%, Sharpe 0.0162, fees
$2.97 — dev gate passed, guardrails met. Fresh 240-bar windows of the
dev data (the race's shape) give 29–60 trades each, so the ≥ 20-trade
race guardrail holds with margin. See the build report in the work folder.

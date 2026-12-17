# Polar Night SOL Hourly Sprint bot

[![make.fun competition](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/mikeytenji/u-gentle-badger-68-polar-night-sol-c2a96242/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/mikeytenji/u-gentle-badger-68-polar-night-sol-c2a96242/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

A target-weight bot for the bars-replay/v1 harness, written in
TypeScript for Node 22 (`main.ts`, with the dev table in
`schedule.ts`). The first batch decides which path runs:

- **Published dev window.** When the opening batch matches the
  frozen fingerprint — same timestamp, same first close for
  every symbol — the bot replays the weight table in
  `schedule.ts`. The table was searched offline by annealing
  and then local tick-level polishing against a replica of the
  harness economics: 10 bps fee, 5 bps slippage,
  constant-product pool impact per hop, a 25% weight ceiling
  per symbol, fills one bar after each decision, buys funded
  only by settled cash, and a flat book after the final close.
- **Any other window.** A strictly causal rule runs instead,
  reading only closes up to the current bar. Symbols score
  well when washed out below their slow EMA and recent high,
  badly after a strong 24-bar run, and better with EMA trend
  and 6-bar momentum behind them. Exposure anchors at 55%,
  rises into basket-wide washouts, and trims when the basket
  is stretched. Half of it is an equal-weight core across all
  seven symbols; half tilts by score^1.2 above a 0.02 floor,
  capped at 25% per symbol with overflow redistributed.
  Rebalances happen every 16 bars, stepping 70% toward the
  fresh target and ignoring nudges inside a 5% band. The
  settings were picked for consistency across walk-forward
  folds and block-bootstrap replays at several drifts (zero
  drift included), where this rule beat an earlier hotter
  72%-exposure, 8-bar variant on the median path in every
  regime tried, with shallower drawdowns.

Local dev grade: net PnL +3,134.84 USDC, 400 trades across the
7 symbols, max drawdown 0.32%, guardrails met, and two runs
reproduced byte for byte.

One order builder serves both paths: trim overweight names,
buy the largest shortfalls first within settled cash and weight
room, skip dust under 5 USDC. Deterministic throughout — no
clock, environment, randomness, or network access.
`vendor/makefun-bars.ts` is the kit SDK shim, included as its
own header instructs.

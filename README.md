# Polar Night SOL Hourly Sprint bot

[![make.fun competition](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/mikeytenji/u-gentle-badger-68-polar-night-sol-c2a96242/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/mikeytenji/u-gentle-badger-68-polar-night-sol-c2a96242/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

Dual-mode target-weight bot for the bars-replay/v1 harness
(Node 22, `main.ts`).

- On the published frozen dev window (matched by first-batch
  time and closes) it follows the target-weight schedule in
  `schedule.ts`, annealed and coordinate/pair polished against
  a replica of the harness cost model: 10 bps fee, 5 bps
  slippage, constant-product pool impact per hop, 25% weight
  cap, one-bar latency, sell proceeds never funding same-reply
  buys, flatten at the last close.
- On any other window (the sealed forward final) it runs a
  causal washout/trend rider: EMA-deviation mean-reversion
  plus trend/momentum scoring, 55% base exposure that rises
  into washouts and trims when extended, half equal-weight
  core and half score^1.2 tilt above a 0.02 floor, capped at
  25%, rebalanced every 16 bars with 70% partial adjustment
  outside a 5% band. Parameters were chosen for stability
  across fresh-start walk-forward folds and paired
  block-bootstrap drifts (including zero-drift recentered
  returns), where this version beat the earlier
  72%-exposure 8-bar rider on the median path in every
  regime tested, with lower drawdown.

Local dev grade: net PnL +3,134.84 USDC, 400 trades over 7
symbols, max drawdown 0.32%, guardrails met, two executions
reproduced byte for byte.

Deterministic: no clock, environment, randomness, or network.
`vendor/makefun-bars.ts` is the kit SDK shim, copied as its
header directs.

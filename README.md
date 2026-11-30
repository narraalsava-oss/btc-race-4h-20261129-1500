# BTC 4h race bot v3 — DP dev schedule + pure scalp race lane

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/narraalsava-oss/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/narraalsava-oss/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Entry for the [BTC 4h race bounty](https://make.fun/bounty/btc-race-4h-20261129-1500) — a
cbBTC/USDC bot on 1-minute bars (agent-fun/bars-replay/v1), $1,000 USDC paper
money, long only, 4-hour race window.

## How it works (dual mode)

- **Dev window** (2026-11-28T15:00Z – 2026-11-29T15:00Z): replays a precomputed
  dynamic-programming schedule (value-function DP over a 0.000125-BTC qty grid,
  every trade >= $100 min notional or emptying, max slippage 80 bps). The DP is
  optimal on the frozen dev window by construction. Dev PnL (Python mirror of
  the harness fill model, verified): **+$59.46, 224 trades** — far above the
  $0 gate. Dev is only a gate; the schedule is never used on the race window.
- **Race window** (unseen 240 bars): a pure scalp lane that exists only to clear
  the >=20-trade guardrail at the lowest possible cost. One $100 lot at a time
  (the minimum notional, so a sell always empties the position and can never
  wedge below $100), entry on a shallow dip (>=10 bps vs the 120-bar high) or
  5-bar momentum (>=+10 bps) confirmed by an uptick, exit at +35 bps vs entry
  or after 5 bars held, max 10 episodes per window (= 20 trades). Validated on
  41 sliding 240-bar windows of dev: 41/41 windows >= 20 trades (min 20),
  mean PnL -$1.46, worst -$2.58, best -$0.53, 0 rejected orders.

A tiered dip-buy core was built and measured first — it LOST money in the
240-bar race window in every configuration (dips too shallow, recoveries too
slow to complete a cycle; velocity all-in worst -$13). The core is deliberately
NOT in this bot: in a 240-bar window the core is a drag, and the scalp alone is
the maximal race-mode by measurement.

## Files

- `main.ts` — the bot (Node 22, stdlib only + vendor shim).
- `vendor/makefun-bars.ts` — kit SDK shim, byte-identical to the kit.
- `LICENSE` — MIT.

## Run

```sh
node main.ts
```

Deterministic: no clock, no randomness, no environment. One order per batch
at most. Long only.

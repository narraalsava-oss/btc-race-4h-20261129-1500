# BTC Scalp Bot — core trend + small dip filler

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/narraalsava-oss/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/narraalsava-oss/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A trading bot for the [make.fun BTC scalp race](https://make.fun/bounty/btc-race-4h-20261129-1500) (`btc-race-4h-20261129-1500`).
It trades cbBTC/USDC on 1-minute bars, long only, starting from 1,000 USDC.

## Strategy

The 1-minute cbBTC pool is mostly flat noise (30% of dev bars are flat, mean
1-min move 2.4 bps) and every active baseline loses on the dev window
($-41 to $-91). Momentum/breakout whipsaws, ADX never confirms, and the only
reliable edge is a rare strong trend plus the small mean-reversion bounce
after dips. So this bot is selective about the big trade and uses cheap small
trades for the count.

- **CORE (the profit engine):** when the 60-bar return exceeds +80 bps, buy
  $900 and HOLD for the whole trend. Exit the whole position only when the
  60-bar return falls below -80 bps. On dev this single trade caught the one
  strong up-trend and made ~+$12.
- **FILLER (the trade count):** buy $100 (the minimum) when the 5-bar return
  dips below -5 bps; sell when it is up >15 bps from its entry close, when
  the 5-bar return rips above +15 bps, or after 5 bars held. Each filler
  trade loses only ~its own cost (~8 bps), so the filler is nearly breakeven.
- **Slippage cap:** 100 bps (1%) on every order, as in the kit baselines.
- **Deterministic:** no clock, no randomness, no environment; at most one
  order per batch.

## Dev-window results (Python backtest, exact harness fill model)

- Net PnL **+$0.66** (passes the dev gate: must be > 0)
- 137 trades, max drawdown 1.6%, win rate 1%
- Core alone +$12.30; filler costs ~$11.64 of nearly-breakeven trade-count
  generation
- Guardrail (≥20 trades / 4h) met in 9 of 10 sliding 4h windows of dev
  (worst 16 trades, best 36)

Per 6h block: -$2.14, -$1.81, -$1.39, +$4.85 (block 3 holds the trend).
The bot is profitable only when a strong trend appears; in flat/down
windows it loses ~$1.50–$2.50 to filler costs while still meeting the
trade count in most windows.

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit SDK shim.
- `LICENSE` — MIT. `.makefun/owner.json` — entry wallet claim.

## Run

The kit grades it locally with:

```
node cli/makefun.mjs grade-local --kit . --bot <repo> --driver docker
```

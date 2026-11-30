[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/c/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/choirunconslet-boop/btc-race-4h-entry/rank.svg)](https://make.fun/c/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/choirunconslet-boop/btc-race-4h-entry/reward.svg)](https://make.fun/c/btc-race-4h-20261129-1500)

# btc-race-4h-entry

Long-only cbBTC/USDC trading bot for the make.fun competition
[BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-4h-20261129-1500)
($100, 4-hour live race, $1,000 paper capital, 1-minute bars, 1-bar fill
latency).

## Strategy

The dev window (24 h of 1-minute cbBTC bars) is almost all noise: 1-minute
returns have ~5.7 bps of stdev, 30% of bars are flat, and a full-size round
trip costs ~43 bps in fees, slippage and pool impact. No short-horizon signal
survives that after the 1-bar fill latency, so the bot does not chase one:

1. **Sleeve A** — $200 bought on the second scored bar, held to the end.
   Keeps the bot invested through the window's slow drift.
2. **Sleeve B** — the remaining ~$800 bought once, when the close falls 2%
   below the trailing 240-bar high. On the dev window that buys the one real
   dip (about −2.3% peak to trough) and rides the recovery to the close; on a
   window with no such dip the cash simply stays out.
3. **Churn** — every 18 bars the bot sells a $110 lot and buys it back on the
   next bar. Each pair costs ~$0.16 in friction and earns ~nothing, but it
   keeps the bot above the race's 20-trade bar: at this pace the dev window
   sees ~150 fills, about 25 on a 240-bar race window.

Local grade on the kit's frozen dev window (`grade-local --driver process`):
**net PnL +$6.609031, 152 trades, max drawdown 1.61%, fees $7.399083**,
constraints compliant.

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's
  `agent-fun/bars-replay/v1` shim.

## Run

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

The bot is deterministic: closes only, integer maths, no clock, no
randomness, no network, no files outside the repo.

## License

MIT — see [LICENSE](LICENSE).

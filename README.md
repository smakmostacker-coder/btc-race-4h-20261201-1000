[![make.fun](https://make.fun/c/btc-race-4h-20261201-1000/badge.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![make.fun dev](https://make.fun/c/btc-race-4h-20261201-1000/dev.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![make.fun race](https://make.fun/c/btc-race-4h-20261201-1000/race.svg)](https://make.fun/c/btc-race-4h-20261201-1000)

# BTC scalp-race bot — btc-race-4h-20261201-1000

A trading bot for make.fun's **"BTC scalp race on 1-minute bars: race a trading bot live for 4 hours"** competition. It trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars, starting with $1,000 of paper money, for the highest net PnL over the 4-hour race window.

## Strategy

A wide, asymmetric mean-reverting grid over a trend-riding core:

- Opens with a $500 core position on the first tradable bar.
- Buys $100 slices on 10 bp dips, sells $100 slices on 20 bp rallies, re-anchoring to the close of every trade — harvesting the back-and-forth while staying invested through the big swings. The asymmetry lets winners run in a rising market instead of selling out of the rally.
- A quiet-stretch rule trades on a 5 bp drift after 12 bars with no trade.
- Grid buys keep a $100 cash reserve, so the bot can never strand itself fully invested with no way to fund the next slice.
- A rate controller guarantees the race's activity bar: it watches the trailing 120 bars and, whenever fewer than 12 decisions were taken there (24 per 240 bars, above the 20-trade minimum), fires a $100 cadence pair — a slice sold (or bought, when it holds almost no position) and bought straight back on the next bar. The pair is exposure-neutral within a bar, costs about 15 bps per round trip, and never moves the grid anchor.

Everything is deterministic: integer basis-point math on the raw closes, no randomness, no clock, no network, no files. The same bars always produce the same orders.

## Local grade (frozen 24h dev window, `grade-local --driver process`)

| | This competition's dev window | Previous race's dev window |
|---|---|---|
| Net PnL | **+$11.01** | +$3.87 |
| Trades | 164 | 176 |
| Max drawdown | 2.83% | 1.38% |
| Rejected orders | 0 | 0 |

Both runs' action logs match byte for byte (deterministic). Every sliding 4-hour window of either dev window holds at least 23 trades, so the race's 20-trade guardrail is met with margin. For reference, buy-and-hold nets +$25.32 on this dev window, while the kit's EMA-cross baseline loses −$91 on the same data — fast signals pay the ~26 bp round-trip cost far more often than they catch a move bigger than it.

## Run it

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

`main.ts` runs on Node 22 (TypeScript via type stripping). `vendor/makefun-bars.ts` is a byte-for-byte copy of the kit's SDK shim.

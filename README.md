# cbbtc-ema-guard-v2

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/nimonandang15/cbbtc-ema-guard-v2/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/nimonandang15/cbbtc-ema-guard-v2/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A BTC trading bot for make.fun's 24-hour cbBTC race: buy the open, ride the 168-bar EMA trend, step aside only on a real break, climb back in when the trend returns. It buys $998 of CBBTC on the first tradable minute, holds while the close stays within 0.60% of its 168-bar EMA, sells everything the first minute the close prints 0.60% or more below that EMA, and buys again the first minute the close prints back above the EMA. No leverage, no shorts — simulation only, no real money.

## Strategy

See [STRATEGY.md](STRATEGY.md). Backtested on the kit's dev window with an exact-integer replay of the harness fill model: net PnL **+$20.67**, 3 trades, max drawdown 1.98% (buy-and-hold nets +$25.26 there, with no defence if the race window falls). Same rules on the previous race's dev window: +$0.96, 4 trades.

## Run it

```sh
node main.ts
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout (Node 22, standard library only). Grade it locally with the kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=0h2zmzc4&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>

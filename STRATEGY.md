# Strategy — cbbtc-ema-guard-v2

Competition: **btc-race-24h-20261201-1800** — "Race a BTC trading bot live for 24 hours"
($100 pot, 50 paid places, $20 for 1st). Paper money only: every bot starts
with $1,000 USDC and trades cbBTC on 1-minute Orca Whirlpool bars. A round
trip costs ~26 bps (4 bps fee + 2 bps slippage + ~7 bps price impact each
way at this pool depth), so a trade must catch a move bigger than that.

## The dev window

24 hours, 1,440 bars, 2026-11-30 18:01 UTC → 2026-12-01 18:00 UTC. BTC
climbed $58,894 → $60,463 (+2.66%): buy-and-hold nets **+$25.26** after
fees. The climb is not smooth: an early dip to $57,832 (-1.9% from the
open), a mid-window pullback from $61,400 to $60,587 (-1.3%), and a late
fade from $61,001 to $60,463 (-0.9%). 145 of the bars are flat. It is a
rising window with real pullbacks inside it — a hold keeps all of the
climb, but has no defence if the race window falls instead.

## What was tested (exact-integer backtest of the harness fill model)

| Rule | Dev PnL | Trades | Max DD |
| --- | --- | --- | --- |
| Buy-and-hold | +$25.26 | 1 | 1.94% |
| EMA guard 72-bar, exit 30 bps (v1 settings) | -$8.53 | 13 | 4.40% |
| EMA guard 96-bar, exit 80 bps | +$16.07 | 3 | 2.82% |
| EMA guard 120-bar, exit 60 bps | +$19.69 | 3 | 2.07% |
| EMA guard 144-bar, exit 30 bps | +$4.82 | 10 | 2.92% |
| Trailing stop 100 bps, EMA-72 re-entry | +$12.31 | 7 | 2.39% |
| Trailing stop 60 bps, EMA-72 re-entry | -$14.79 | 19 | 3.90% |
| EMA cross 8/21 | -$107.37 | 72 | 11.43% |
| EMA cross 21/72 | -$3.56 | 16 | 3.74% |
| **EMA-168 guard, exit 0.60% below, re-enter above (this bot)** | **+$20.67** | **3** | **1.98%** |

The v1 guard's tight 30 bps exit whipsaws on this window (13 trades,
-$8.53): the pullbacks here are slow drifts, not sharp breaks, so a tight
band pays the round-trip cost over and over. Fast EMA crosses and trailing
stops bleed the same way. What survives is a *slow* guard with a *wide*
exit: it only steps aside on a real break of the 2.8-hour trend, and the
re-entry climbs back in for the next leg.

## The bot

1. First tradable batch: buy cash minus a $2 dust buffer ($998 of the
   $1,000 start). One position, long only.
2. Track the 168-bar EMA of closes in integer fixed-point (alpha 2/169,
   scale 1,000,000), seeded on the first close. The exit and re-entry
   rules only arm once 168 bars have been seen.
3. Holding: sell everything the first batch the close is 0.60% or more
   below the EMA.
4. Flat after an exit: buy again (cash minus $2) the first batch the close
   is back above the EMA.
5. Otherwise hold to the end, where the replay flattens the position.

No clock, no randomness, no network, no files outside the repo: two runs on
the same bars answer byte for byte alike. At most one order per reply.

## Robustness

- Same rules on the previous race's dev window (flat, buy-and-hold
  -$2.77): **+$0.96**, 4 trades, 2.14% max drawdown — still positive,
  where the v1 settings made +$13.58 there but lose here.
- A plateau, not a spike: spans 156–180 with exits 55–70 bps all land
  between +$19.27 and +$20.67 on this window and stay positive (+$0.96)
  on the previous one, so the result does not hang on one tuned number.
- The chosen point (168 bars, 60 bps) sits in the middle of that plateau.
- Guardrails: ≥1 trade (the opening buy), max drawdown far under 25%.

## Verification

- Backtest (exact-integer replay of the harness fill model) on this kit's
  dev window: **+$20.67, 3 trades, 1.98% max drawdown**.
- grade-local --driver process, run twice: **+$20.636615, 3 trades, 2.14%
  max drawdown, $1.629103 fees, net at 2x fees +$19.000633** — both runs
  reproduced byte for byte (action_log_sha256
  88e153273615ac2fcb06e57f6982975ae4c879e6fc977be415d18898decbeb5f).
  Guardrails met.

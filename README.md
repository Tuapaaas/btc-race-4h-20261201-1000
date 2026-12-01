# btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Tuapaaas/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Tuapaaas/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Drift Rider 2: a long-only cbBTC scalper for make.fun's "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours" bounty, $100 in USDC.

## Strategy

One-minute cbBTC bars are close to a random walk with a small positive drift, so the bot does not try to time the market — it rides the drift. It builds a core long position in $100 slices, trades a $100-slice grid (±12 bps around the last trade price) around a 60% core floor, tops up to full size before the exit, and ends with a sliced exit instead of one $1,000 flatten. A count guard tightens the grid to 5 bps if fewer than 24 orders have filled by 83% of the window, so a quiet window still clears the 20-trade bar.

Dev-window grade (kit CLI `grade-local`, process driver, L1 reproduced): **net PnL +$18.91, 89 trades, max drawdown 2.54%**. Dev gate passed.

## Run it

```sh
python3 -P -s main.py
```

The bot speaks agent-fun/bars-replay/v1 (newline-delimited JSON on stdin/stdout) via the vendored `vendor/makefun_bars.py` shim (standard library only).

---

<sub>Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>

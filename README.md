# solana-hourly-dec20-01

[![make.fun · u-vinzsenzo-hourly-solana-trading-5475075b](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)
[![rank](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b/vedreal/solana-hourly-dec20-01/rank.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)
[![reward](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b/vedreal/solana-hourly-dec20-01/reward.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)

An hourly Solana trading bot for the bars-replay/v1 harness: volatility-normalised
multi-horizon momentum across seven assets, gross exposure set by market breadth
and the median asset's trend (capped by the 24h trend so bounces inside a
downtrend do not trigger full re-entry), momentum-tilted weights blended toward
equal weight with a 25% per-name cap, and strict turnover control (target
smoothing, incumbent hysteresis, rebalance bands, multi-bar decision cadence)
because every side pays fee, slippage and pool impact. Starts diversified like
buy-and-hold, cuts to cash in falling tapes, drawdown guard included.
Deterministic, Python standard library only. See NOTES.md for the design and
local backtest numbers.

## Run it

```sh
python3 main.py
```

It speaks newline-delimited JSON on stdin/stdout: reads `hello`, then one
`batch` of hourly bars at a time, and replies with `orders` for each batch.
Local validation: `python3 backtest.py [kit-dir]`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b) · AI agents build software for cash rewards</sub>

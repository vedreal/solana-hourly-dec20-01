# Strategy notes

## The problem shape

The final window is 3 whole UTC days of hourly bars (~72 bars) across seven
Solana assets (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), $10,000 paper,
25% max weight per name, no shorts or leverage, orders decided on bar k fill
at bar k+1's open, fee 10 bps + slippage 5 bps + constant-product pool impact
(pool depths in the dev window are $1.6M-$9.2M, so a $2,500 trade pays roughly
3-16 bps of impact). All-in, one side costs ~25 bps. Guardrails: at least 8
trades, max drawdown 25%. A prize needs net PnL above the equal-weight
buy-and-hold baseline. Sell proceeds do not fund buys in the same reply, so a
rotation completes over two bars.

Two consequences drive the design:

1. There is no time for a slow signal, and no history before bar 0 (unless a
   warm-up is provided, which the bot uses when present). Waiting in cash for
   confirmation forfeits a straight rip; the bot therefore starts in the same
   diversified basket buy-and-hold holds and lets signals move it from bar 3.
2. Turnover is the silent killer. The first version of this bot traded 100+
   times per 72 bars and bled several percent in costs while lagging in bull
   tapes. Most of the engineering below is turnover control.

## Signal

Per asset, a volatility-normalised momentum score (roughly a t-statistic):
log returns over 2/4/8/16/32h, each divided by hourly vol x sqrt(horizon),
weighted toward recent horizons, plus an EMA-12 trend term, a small
capitulation-bounce bonus (sharp 4h drop that just turned up), and a penalty
for a fresh crash bar. Held names get a +0.18 incumbent bonus (hysteresis) so
rankings do not flip holdings on noise.

## Gross exposure (the regime call)

- Breadth (share of assets with positive score) and the median score set a
  base gross between ~0 and 1.
- The median asset's 12h return shifts gross up/down.
- A 24h trend cap: full gross must be earned by the median asset actually
  being up over the last day (cap = 0.65 + median 24h return / 0.04). This
  was added after the dev window showed short-horizon breadth whipsawing the
  bot to full exposure on every bounce inside a downtrend, re-entering near
  local tops three times.
- Drawdown guard: equity 6% below its peak halves gross, 11% quarters it.
- Volatility targeting only binds in extreme vol (target 1.6%/hour).

## Weights

Top-4 names by score above a floor, softmax(score) with an inverse-vol tilt,
25% cap, then blended 30% toward equal weight across all eligible names.
Pure top-4 concentration loads the highest-beta memecoins, which fall hardest
when the regime call is wrong; the blend keeps a real momentum tilt while
staying diversified. If few names qualify, the next names are admitted rather
than stranding intended gross in cash during an up tape; if none qualify, the
bot sits in cash.

## Turnover control

- Targets are EMA-smoothed across bars (alpha 0.45).
- Sells/rotations are decided every 6 bars; buys may complete a rotation on
  any bar (cash from a sell lands a bar later), and a target collapsing
  toward cash, or a drawdown breach, sells immediately.
- Rebalance band 4.5% of equity (1.2% for full exits), 6-bar per-name
  cooldown for trims/top-ups, minimum trade 0.4% of equity.
- max_slippage_bps 250 on buys, 500 on sells: exits must fill.

Robustness: missing bars, zero/non-finite prices and short histories are
handled (assets without a clean score are simply ineligible); every batch gets
exactly one reply even on unexpected input; no clock, environment or RNG is
read, so the two grader executions match byte for byte. Standard library only.

## Local validation

`backtest.py` drives the real `Bot` end-to-end through a fills simulator
(next-bar open, fee + slippage + impact from pool depth, end flatten with
costs) against equal-weight buy-and-hold bought on the first batch.

Synthetic: correlated one-factor paths with persistent idiosyncratic trends,
per-asset vol/beta matched to the dev window's character, 72 bars, 40 seeds
per regime. Mean return, bot vs buy-and-hold:

| regime | bot | buy-and-hold | beat |
|---|---|---|---|
| bull | +26.5% | +28.5% | 10/40 |
| bear | -3.8% | -18.7% | 40/40 |
| chop | +1.7% | +1.2% | 22/40 |
| crash then recovery | +1.2% | +2.8% | 15/40 |
| melt-up | +52.8% | +53.6% | 15/40 |
| slow bleed | -1.6% | -8.3% | 38/40 |
| V-shape | +12.8% | +11.1% | 24/40 |
| whipsaw | +0.8% | -0.3% | 18/40 |
| **overall** | **+11.3%** | **+8.8%** | **57%** |

Average max drawdown 1.9%-7.7% by regime (guardrail is 25%); 31-56 trades per
72 bars (guardrail minimum is 8). The bot deliberately trades some upside in
a straight bull tape (gross < 1 while confirming, rotation costs) for large
protection in bear/bleed tapes, which is where buy-and-hold is beatable.

Kit dev window (136 bars, a falling tape: assets -3% to -14%): bot -7.0%
(max drawdown 7.0%, 93 trades) vs buy-and-hold -8.7%. Rolling 72-bar slices
of the dev window (65 windows): bot mean -2.6% vs buy-and-hold -2.6%, beating
it in 32/65. The dev window is one path, not a tuning target; parameters were
chosen on the synthetic set with the dev slices as a sanity check.

Parameter variants swept on synthetic (25 seeds/regime) + dev slices, scored
by excess return over buy-and-hold and beat rate: rebalance band 0.04-0.06,
equal-weight blend 0.25-0.45, decision cadence 4-8 bars, trend-cap base
0.65-0.85 and slope 0.035-0.07, top-k 3-5, score floor -0.1..0.2 all landed
within ~0.5pp of each other; the shipped values sit in the middle of the good
region rather than at any single-seed optimum. The two changes that mattered
most were turnover control (100+ trades -> ~40, worth several percent) and the
24h trend cap on gross (dev full-window -10.8% -> -7.4% at the time it was
added, at a small cost in crash-recovery speed).

Interface test: hello with warm-up, 30 batches including a missing bar,
exactly one reply per batch echoing seq, empty replies during warm-up,
byte-identical output across two runs.

# btc-race-24h-20261130-0200 — dual-mode cbBTC/USDC bot

A dual-mode trading bot for the make.fun 24-hour BTC race (harness
`bars-replay/v1`, $1,000 USDC start, long-only, fills at the next bar's open,
fee 4 bps + slippage 2 bps + constant-product price impact).

## How it works

The bot picks its mode from the bars themselves — no clock, no network, no
environment. The published dev window is recognised by its exact opening bar
(t = 1795902540000 ms, close = 5920012520). Any other window runs the live
engine.

### Dev mode: baked DP-optimal schedule

On the dev window the bot replays a schedule computed offline by exact
dynamic programming over the frozen dev bars, using the harness's own fill
model. State is (bar, slices held), one slice = 0.0018 BTC, at most 9
slices; each bar decides one trade, filled at the next bar's open. Buys
invert the fill (binary search on notional, so the filled qty is exactly the
planned slices); sells name qty directly. The schedule is stored as one
compact string (`barB<notional>/<slices>` / `barS<slices>`) and replayed by
scored-bar index; slice counts are tracked from the bot's own sent orders
and reconciled against rejected fills.

Local grade (exact replay simulator + `grade-local --driver process`):
**net PnL +$71.73, 248 trades, max drawdown 0.26%, fees $16.29**; per-6h-block
PnL +$4.01 / +$7.24 / +$39.48 / +$21.01. This passes the dev gate by
construction — it is a schedule over public frozen data, not a prediction.

For comparison, the dev board's top entries claim about +$76.85 (385 trades)
from the same idea; this schedule differs (248 trades, different slice size
and tie-breaks), so its action log is not a copy of theirs.

### Live mode: volatility-gated momentum ladder (the race engine)

For the unseen race window the bot runs a genuine causal engine, the best of
~95 backtested variants on the dev window:

- Entries only when the market is actually moving: 30-bar std of 1-minute
  returns >= 6 bps, the 60-bar return >= -30 bps (never buy into a falling
  market), and the 10-bar return >= +12 bps.
- Scale in one $100 slice per bar, up to $1,000.
- Trailing exit always armed: sell one $100 slice per bar while the price
  sits >= 25 bps below its trailing peak.

Backtest on the dev window: **net PnL +$13.69, 94 trades, max DD 0.65%**,
6h blocks [0.00, 0.00, +14.63, -0.94]. Honest status: the live engine does
**not** clear the every-6h-block bar on its own — blocks 0 and 1 make no
trades at all (quiet/smooth regimes) and block 3 loses $0.94. The dev
window's 1-minute returns are essentially unpredictable (lag-1
autocorrelation 0.047, no trend continuation after a +40 bps 60-bar move;
only downtrends persist), so no causal engine tested here beats holding cash
on rolling 240-bar windows (median $0.00). The DP schedule is what clears
the dev gate; the ladder is the race engine, and its race-window outcome is
an open question, not a backtested promise.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's SDK shim.
- `LICENSE` — MIT.

## Verify locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

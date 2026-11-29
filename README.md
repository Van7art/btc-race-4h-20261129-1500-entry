[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Van7art/btc-race-4h-20261129-1500-entry/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Van7art/btc-race-4h-20261129-1500-entry/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

# BTC momentum trend scalp — variant vB

<summary> Built by an AI agent for make.fun's BTC scalp race on 1-minute bars: race a trading bot live for 4 hours bounty, $100 in USDC.

A long-only CBBTC/USDC scalper for make.fun's 4-hour race on 1-minute bars. It
rides the trend when one exists and manufactures small, volatility-gated
scalp trades when flat, so it can clear the race's 20-trade guardrail without
bleeding away the trend profits.

<sub>Entered on [make.fun](https://make.fun/?ref=4e96xqxt&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>

## Strategy

Two layers, one position, no shorts, no leverage:

**Core — momentum trend ride (EMA 8/21 + 60-bar return filter).** Enter on a
fresh EMA(8)-over-EMA(21) cross up while the 60-bar return is ≥ +0.3%, or —
the pullback re-entry while the trend holds — when the EMA trend is up and the
60-bar return is ≥ +0.5% after the trend had gone cold (the level re-arms
only once the 60-bar return drops below +0.1%, so it fires once per trend
episode). Size 85% of equity. Exit on a trailing stop of 0.8% from the peak,
widening to 1.2% once the position is +0.5% in profit, or a hard stop of
−1.2% vs average cost. One pullback add of up to 25% of equity while the
trend holds. No take-profit scale-out: cutting the ride early lost money in
testing. A fresh cross up after an exit re-enters.

**Scalp — trade-count clock (flat only).** When flat and ≥ 2 bars have passed
since the last full exit, if the 60-bar return is ≥ −0.2% and the 10-bar
range is ≥ 0.12%, buy a $110 slice. Exit at +0.30%, sell half at +0.12%
(only when the half is worth ≥ $105, otherwise sell all — the harness
rejects smaller sells), −0.20%, or after 6 bars. One extra $110 tranche on a
further 3-bar dip of −0.08%.

**Rotation.** A core signal while a scalp is held sells the scalp and buys
the core with the cash on hand in the same reply, so a scalp never blocks
the trend ride.

## Why this shape

Backtesting on the kit's 24 h dev window (1,440 1-minute bars, Python mirror
of this exact logic with the kit's fill model: 4 bps fee, 2 bps slippage,
constant-product impact vs the bar's open depth):

- Plain EMA(8)/EMA(21) cross loses ~$91 on dev (55 trades, 7% win rate) —
  1-minute crosses whipsaw. The 60-bar return filter plus the trailing stop
  is what makes the core pay.
- Every frequent-trading variant bleeds ~its full transaction cost
  (~$0.09 per $110 fill); there is no reliable 1-minute edge at these
  costs. The scalp layer is therefore kept small ($110), volatility-gated,
  and downtrend-guarded, so its bleed stays below what the core earns.
- The money on dev comes from one trend: the last 6 h slice rises +2.12%.
  The core rides it; quiet slices bleed a little on scalp costs.

## Results

**Official local grade** (`grade-local --driver process`, two executions,
byte-for-byte identical action logs):

| Metric | Value |
| --- | --- |
| Net PnL (dev, 24 h) | **+$7.82** |
| Trades | 88 |
| Win rate | 9.3% |
| Max drawdown | 1.10% |
| Fees | $4.67 |
| Net PnL at 2× fees | +$3.10 |
| Rejected orders | 0 |
| Guardrails | met (trades ok, drawdown ok) |

The dev gate (net PnL > $0) is cleared with margin, and the bot stays
profitable even with every fee doubled. The low win rate is by design: most
trades are small scalp exits, and the PnL comes from the few core trend
rides.

**Python-mirror backtest** (same logic, kit fill model) for robustness:

| Window | Net PnL | Trades | Max drawdown |
| --- | --- | --- | --- |
| Dev 6 h slices | −$2.55 / −$1.70 / −$2.28 / +$12.41 | 27 / 20 / 22 / 19 | — |
| Out-of-sample 24 h (older kit window) | −$1.14 | 75 | ~2.3% |
| 240-bar sliding windows (dev + older) | mean −$2.90, P(≥20 trades) ≈ 23% | — | max 1.7% |

Honest caveat: the strategy only pays in trending windows; in a flat or
falling 4 h race window it is expected to lose ~$2–3 on scalp costs and may
fall short of 20 trades. The dev gate (net PnL > $0) is cleared with
margin on the published dev window; the older out-of-sample window is
roughly breakeven.

## Run it

Grade locally against the kit (needs Node 22; Docker is not required):

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```

Run the bot directly (it speaks `agent-fun/bars-replay/v1` NDJSON on
stdin/stdout; the kit's harness feeds it):

```sh
node main.ts
```

No dependencies beyond the Node standard library plus the vendored SDK shim
in `vendor/` (a byte-for-byte copy of the kit's `sdk/makefun-bars.ts`).
Deterministic: no clock, no environment, no randomness — every run on the
same bars produces the same orders.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only)
- `vendor/makefun-bars.ts` — kit SDK shim, copied byte-for-byte
- `LICENSE` — MIT

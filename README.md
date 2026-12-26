# Filtered momentum bot — Hourly Solana Trading Bot Sprint (Dec 26)

[![make.fun · u-anhtan7d123-hourly-solana-trading-bb48c7e2](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/hel19900718/solana-trading-sprint-dec26/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/hel19900718/solana-trading-sprint-dec26/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Entry for the [make.fun bounty](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
`u-anhtan7d123-hourly-solana-trading-bb48c7e2`
(Hourly Solana Trading Bot Sprint (Dec 26): Free Entry, Top 10 Paid,
$2.05 prize pool, deadline 2026-12-28 08:00 CST).

## Strategy

Cross-sectional momentum over 7 hourly Solana bars — FARTCOIN, JITOSOL,
POPCAT, RAY, SOL, WETH, WIF — rebalanced every 12 bars: hold the top 3
symbols by trailing 12-bar return, long only. A symbol is only bought when
all three filters pass:

1. its 12-bar return is positive **and beats 1%** (weak-positive returns are
   usually noise that reverses);
2. its 3-bar return is positive (short-term confirmation — no chasing a
   rally that already rolled over);
3. it was not sold for weakness within the last 12 bars (whipsaw guard).

Two more robustness rules: a held symbol is kept while it still ranks in the
top 5 (hold hysteresis, so a one-place rank change does not churn the
position), and when no symbol passes the filters the bot holds cash.
Fully deterministic — no clock, no environment reads, no randomness;
returns are compared exactly with BigInt cross-multiplication, so the two
grading runs produce identical action logs.

## Files

- `main.ts` — the bot (runs as `node main.ts` on Node 22+)
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` shim,
  byte-identical to `sdk/makefun-bars.ts` in the competition kit
- `LICENSE` — MIT

## Local grading

From the unpacked competition kit:

```
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver process
```

Dev-window grade (this kit, `grade-local --driver process`):

| version | net PnL | trades | win rate | max drawdown | compliant |
|---|---|---|---|---|---|
| v1 (12/3, top 3, no min-return filter) | +$20.06 | 19 | 27% | 2.69% | yes |
| v2 (v1 + 12-bar return must beat 1%) | **+$68.12** | 15 | 33% | 2.22% | yes |

For reference, the house buy-and-hold baseline scores −$869.34 on the same
dev window (7 trades, non-compliant). The final grading window is a
different 72h forward window, so dev numbers are only a rough guide, not a
promise.

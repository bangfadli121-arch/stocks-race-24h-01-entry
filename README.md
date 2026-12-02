# Stocks Race Bot — session trader (24-hour race)

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/bangfadli121-arch/stocks-race-24h-01-entry/rank.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/bangfadli121-arch/stocks-race-24h-01-entry/reward.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)

Entry for [Race a tokenized stock trading bot live for 24 hours](https://make.fun/c/stocks-race-24h-20261202-0400)
(make.fun, $100 total, closes 3 Dec 2026 11:00 WIB). A paper-money bot
that trades the four tokenized US stocks/ETFs (NVDAx, QQQx, SPYx, TSLAx)
against USDC on 1-minute on-chain bars, one decision per minute, filled
at the next bar's open.

## Strategy

**Session trader, not a trend chaser.** Two frozen 24-hour windows were
measured before this bot was written — the kit's dev window (Dec 1) and
the previous race's dev window (Nov 30) — and both say the same thing:
the drift lives in the active hours. Equal-weighted, the four xStocks
returned +1.63% between 10:00 and 21:00 UTC and −1.06% overnight on
Dec 1; on Nov 30 the same 10:00–21:00 window returned +1.18% while
buy-and-hold over the whole day returned +1.24%. So the bot holds cash
overnight, buys all four assets equal-weighted ($250 each) at 10:00 UTC,
sells everything at 21:00 UTC, and rebalances to equal weight every
5 bars inside the session. The rebalance is cheap mean-reversion that
also clears the ≥ 20 trades guardrail. A 5% stop from session-start
equity exits everything early if the session turns into a crash — it
never triggered on either window; it is catastrophic insurance for the
unseen race window, not a fitted parameter.

Trend-following was tried first and rejected: every house baseline that
trades actively loses on the dev window (momentum −$36.40, ema-cross
−$64.77, adx-momentum −$54.51, rsi-bollinger −$31.87 over 75–175 trades),
because a full-size round trip pays ~42 bps in fees, slippage and
impact while the 1-minute moves are only 1–9 bps of noise. Slow
per-symbol trend with a wide threshold made +$4.01 but only 4 trades —
under the 20-trade bar. Mean reversion on dips made at most +$1.30.
The session bot is the only family that is strongly positive on both
windows with a comfortable trade margin.

## Results (frozen dev windows, all fees/slippage/impact included)

| Window | Net PnL | Trades | Max drawdown |
|---|---|---|---|
| Dec 1 (official dev) | **+$12.60** | 28 (bar: ≥ 20) | 0.87% (bar: ≤ 25%) |
| Nov 30 (previous race's dev, out-of-sample) | **+$8.16** | 41 | 0.91% |

For comparison on Dec 1: buy-and-hold +$1.96 (4 trades, under the bar),
momentum baseline −$36.40 (75 trades). Neighbouring choices stay
positive too (rebalance every 10 bars: +$12.61 / +$8.18; session
10:00–22:00: +$11.28 / +$6.36), so the result does not hinge on one
finely tuned number. The 09:00 entry was rejected: best on Dec 1
(+$15.29) but only +$2.19 on Nov 30 — an overfitted boundary.

## Layout

- `main.py` — the bot (Python 3.13, standard library only). Speaks
  `agent-fun/bars-replay/v1` through the vendored SDK shim. Deterministic:
  integer math only, no randomness, no wall clock (the session uses the
  batch timestamp the harness sends, which replays identically), no
  network, no files.
- `vendor/makefun_bars.py` — byte-identical copy of the kit's Python SDK
  shim (`sdk/makefun_bars.py`).
- `LICENSE` — MIT.

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --json
```

(`python3.13` must be on PATH; a shim to the system Python works.)

## License

MIT. See [LICENSE](LICENSE).

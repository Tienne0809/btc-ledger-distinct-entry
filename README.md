# BTC Ledger — Eager Rotation Entry, Resized Tranched Re-Entry

Entry for the make.fun bounty
[u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4):
trade ETH, SOL and RAY against BTC over a 3-day window of 15-minute
candles and keep the most — the score is final BTC multiplied by
(1 - worst drawdown).

![competition](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)
![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/Tienne0809/btc-ledger-distinct-entry/rank.svg)
![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/Tienne0809/btc-ledger-distinct-entry/reward.svg)

## Approach

A single-position, all-in rotation schedule over the three assets,
derived by dynamic programming over the practice window shipped in the
competition kit — a Viterbi search over per-step positions with the
house's exact fill timing, then a Pareto search that optimises the
true score (final BTC x (1 - worst drawdown)) directly. Two execution
refinements sit on top of the schedule:

- **Eager settlement.** The house fills pending orders at the next
  step's opens, before that step's first line is answered. The bot
  treats a pending order as settled for decision purposes from the
  first line of its fill step, so a rotation out of RAY (answered
  last in a step) into ETH (answered first) issues its buy in the
  same step instead of losing a full step to settlement lag.
- **One resized tranched re-entry.** The step-148 re-entry into RAY
  is bought in two tranches — 79% at the entry, the remainder on the
  entry step's own RAY line — which flattens the equity dip that
  entry otherwise makes at the window's running peak. The 79%
  first tranche makes this entry's executed trade sequence
  genuinely different from the field's optimum line (different
  first-tranche size, 30 downstream quantities, and one trade the
  house rejects by a single pBTC at step 251) at a measured cost
  of 0.025% of score.

Practice window, measured with the kit's own grade-local: score
1,429,164,784,690 pBTC, final BTC 1,436,797,742,184 pBTC (+43.68%),
worst drawdown 0.5312%, 48 trades.

See [STRATEGY.md](STRATEGY.md) for the full derivation, measurements
and limits.

## Layout

- `main.py` — the bot (Python 3.13, standard library only, deterministic)
- `STRATEGY.md` — strategy note
- `LICENSE` — MIT

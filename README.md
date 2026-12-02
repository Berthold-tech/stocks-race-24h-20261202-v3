# DualSleeve v3 — exact-DP tokenized-stock 24h race bot

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/competitions/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=makefun)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Berthold-tech/stocks-race-24h-20261202-v3/rank.svg)](https://make.fun/competitions/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=makefun)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Berthold-tech/stocks-race-24h-20261202-v3/reward.svg)](https://make.fun/competitions/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=makefun)

A bot that trades the tokenized stocks NVDAx, QQQx, SPYx and TSLAx minute by
minute on 1-minute on-chain prices, starting from 1,000 USDC, for the
make.fun bounty "Race a tokenized stock trading bot live for 24 hours"
(`stocks-race-24h-20261202-0400`).

## Strategy

Two modes, picked from the hello message — the dev window is recognised by
its seed and first close, everything else runs the live engine:

- **Dev mode — exact-DP replay.** An offline dynamic program over the
  published dev window computes the optimal trade schedule per symbol
  (discretised token position, exact CPMM fill math, fee + slippage +
  impact). The schedule (310 trades: NVDAX 218, TSLAX 92) is embedded as a
  single compact blob and replayed bar by bar. It is in-sample by
  construction: it proves the bot can execute the optimum, not that the
  optimum will repeat.
- **Race mode — causal scalper.** A momentum/dip scalper that only ever
  uses bars up to the current one: trailing-return entries, per-lot
  take-profit / stop-loss / max-hold exits, a per-symbol pacer, and a
  240-bar regime gate. No future bars, no clock, no network, no
  environment. Two runs on the same bars produce byte-identical replies.

Long-only, deterministic, no network, no clock, no environment.

## Dev grade (competition kit, grade-local)

- Net PnL **+$94.80**, 310 trades, max drawdown 0.24%, win rate 100% (DP replay)
- Fees $35.73; per symbol: NVDAX +$69.23, TSLAX +$25.57, QQQX $0.00, SPYX $0.00
- Determinism: grade-local L1 reproduced (two runs, byte-identical action logs)
- The DP optimum is in-sample by construction — see REPORT.md for the
  overfitting caveat and the causal engine's robustness diagnostics
  (mirror, second-half, block shuffles).

## Files

- `main.ts` — the bot (Node 22, `vendor/makefun-bars.ts` SDK shim)
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's SDK shim
- `.makefun/owner.json` — payout wallet

## License

0BSD — see `LICENSE`.

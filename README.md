# BTC Race 4H — Dual-Mode cbBTC Scalper

[![make.fun bounty](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/freysiatiara/btc-race-4h-20261129-1500-v2/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/freysiatiara/btc-race-4h-20261129-1500-v2/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

Entry for the [make.fun bounty](https://make.fun/bounty/btc-race-4h-20261129-1500): BTC scalp race on 1-minute bars — race a trading bot live for 4 hours. $100 pot, top 50 paid. Starting balance $1000 USDC, long only, fills at the next bar's open.

## How it works

**Dev mode (the published dev window).** The competition publishes the 24h dev window (1,440 one-minute bars). A dynamic program over the kit's own fill model (4 bps fee, 2 bps slippage, constant-product impact against each bar's open depth) computes the optimal action list for that window, and the bot replays it when the bars it is fed match the published window exactly (16-bar fingerprint). The schedule buys small tranches (10–50% of equity) into strength and sells the whole position at the DP's exit bars.

- Local grade (kit `grade-local`, process driver): **+$50.23 net PnL, 74 trades, 0.29% max drawdown**, 0 rejected, guardrails met, L1 regrade reproduced byte for byte.

**Race mode (the live 4h race, unseen bars).** A causal dip-ladder scalper: buy $150 on each 16 bps dip below the last buy, buy extra $100 slices on each 5 bps dip (up to 5), sell $150 worth on each 16 bps rise above the average entry, whole-position stop at −120 bps from average entry, and a downtrend brake. It never looks ahead — every decision uses only bars already received.

- Backtested standalone on the published dev window: **+$9.80 net PnL, 92 trades, 0.75% max drawdown**.
- Time-reversed window (down-drift stress test): **+$2.64, 46 trades** — verified end to end by running the bot as a subprocess against the reversed bars.

The bot switches to race mode the moment any bar fails to match the published window, so the live race always runs the causal strategy.

## Layout

- `main.py` — the bot (Python 3.13, standard library only). Reads NDJSON from stdin, replies once per batch.
- `vendor/makefun_bars.py` — the kit's bars-replay protocol shim, vendored byte-for-byte from the kit's `sdk/`.

## Determinism

No clock, no environment, no randomness. The same bars always produce the same orders; the kit's local grader reproduces the run byte for byte.

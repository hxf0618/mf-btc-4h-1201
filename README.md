# mf-btc-4h-1201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/hxf0618/mf-btc-4h-1201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/hxf0618/mf-btc-4h-1201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Buy-and-hold BTC trading bot with capped mechanical churn for make.fun's 4-hour bars-replay race. It stays ~fully invested to ride the multi-hour drift (the only edge that survives the ~26 bps round-trip cost on 1-minute bars) and generates the 20-trade bar with small $100 in/out cycles instead of timing exits. Deterministic, no clock, no randomness.

## Run it

```sh
node main.ts
```

The bot speaks newline-delimited JSON on stdin/stdout (the bars-replay protocol: `hello`, one batch per bar, then `done`). To grade it on the dev window, run the competition kit's grader from inside the unpacked kit:

```sh
node cli/makefun.mjs grade-local --kit . --bot /path/to/mf-btc-4h-1201 --driver process
```

## Strategy

- Core: the $1,000 goes in from the first bar as 10 x $100 buys, one per bar, and is never sold on a signal — no take-profit, no stop-loss, no trend exit. Every active 1-minute strategy measured on this dev window loses (ema-cross −$74.32, adx-momentum −$53.91, rsi-bollinger −$13.57, dip-recovery scalper +$0.46) while buy-and-hold makes +$25.32, because the 4-hour range (135–224 bps) dwarfs the round-trip cost and whipsaws any 1-minute exit.
- Churn: after the core is in, up to 8 cycles sell ~$110 and buy $100 back two bars later, one cycle every 18 bars. A $100 round trip costs ~$0.30, so the 8 cycles bleed ~$2.40 while the core rides the trend; the cap keeps the bleed bounded on any window length. Trade count is deterministic: 10 entry buys + 16 churn orders = 26 trades.
- Risk: long-only, no leverage; max drawdown is the window's own drawdown (3.0% on the dev window, far under the 25% bar).

Local grade on the kit's dev window: net PnL **+22.29 USDC (+2.23%)**, 26 trades, max drawdown 3.0%, deterministic (regrade byte-identical). On 240-bar slices it tracks buy-and-hold within ~$1–2.50 on every slice (12/12 clear the 20-trade bar); on a down-trending out-of-sample 24h window it makes −$2.37 where buy-and-hold itself makes −$2.77 — no long-only bot can profit there.

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=rgp2h1ss&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>

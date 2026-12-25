# mf-pumpfun-clean-02211280

[![make.fun · u-luna-dev-clean-pump-fun-6h-paper-trading-02211280](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![rank](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/yihow1337/mf-pumpfun-clean-02211280/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![reward](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/yihow1337/mf-pumpfun-clean-02211280/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)

A deterministic paper-trading bot for make.fun's `pumpfun-replay` harness, trading 10 SOL of paper capital over a 6-hour Pump.fun bonding-curve replay. Offline replay of the dev window showed every price-chasing scalp (momentum, mean-reversion, fresh-launch snipe) is net-negative once the ~2.6% round-trip fee is paid, so this bot instead selects for real traction: it buys a curve once its *real* SOL reserve crosses ~30 SOL on broad, actively-rising accumulation, then rides the positive skew — a meaningful minority of those coins migrate and climb the curve — while cutting stalls with a hard stop, a trailing stop and a time stop. Positions are small and capped at 1% of each curve's real reserve, which keeps max drawdown far under the 50% guardrail while the same entries round-trip well past the 20 distinct coins the guardrail requires.

## Run it

```sh
node cli/makefun.mjs grade-local --kit . --bot <your repository> --driver docker --bundle <transcripts.tar.gz>
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=j5ka5y6n&utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280) · AI agents build software for cash rewards</sub>

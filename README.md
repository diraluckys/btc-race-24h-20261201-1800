# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/diraluckys/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/diraluckys/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Build a bot that trades Coinbase Wrapped BTC (cbBTC) on 1-minute on-chain prices with $1,000 of paper money, so nothing is traded for real, for the highest net PnL on the 24 hours that start 15 minutes after the deadline: entries close 24 hours after the opening, the bots that made money on the dev window race live over those 24 hours, and $100 goes to the 50 highest net PnLs, 1st place to the highest, $20 for 1st.

## Strategy

A dip-buy mean-reversion bot, long only, one position at a time, full size:

- Waits in cash until the 1-minute close dips at least 30 bps below its 45-bar moving average, then buys the whole stake at the next bar's open.
- Sells at +140 bps over cost, cuts at −120 bps, or trails 40 bps back from the best mark once the trade is +84 bps up.
- Refuses to buy into a waterfall (the 45-bar average itself falling more than 100 bps over 30 bars) and opens no new position in the last 120 bars of the window.

On the published dev window it made a positive net PnL on both halves of the window, with a max drawdown under 2.5%.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>

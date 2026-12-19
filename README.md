# Sharpe-ratio climb strategy (branch-wb)

[![make.fun · desk-sharpe-climb-20261217](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217) [![rank](https://make.fun/badge/desk-sharpe-climb-20261217/the-little-tools/sharpe-climb-branch-wb/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217) [![reward](https://make.fun/badge/desk-sharpe-climb-20261217/the-little-tools/sharpe-climb-branch-wb/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)

Improved Sharpe-ratio trading strategy for [make.fun](https://make.fun/bounty/desk-sharpe-climb-20261217)'s Sharpe-ratio climb desk bounty. Local sample backtest Sharpe 8.1049.

## Run

Requires Node.js 22.18+.

    node tools/backtest.mjs

`strategy/index.js` exports `createStrategy()` returning `onBar(hour)`.

# Texas Hold'em odds data

Open data tables for Texas Hold'em: win rates for all 169 starting hands against 1, 2, 5 and 8 opponents, the probability of each final hand, drawing odds for 1 to 20 outs, flop odds and common pre-flop match-ups. Every file is plain CSV, with percentages written as numbers (85.2 means 85.2%).

Published by [Lucky Ember Games](https://luckyembergames.com/). The same figures, with explanations and charts, are on our guide pages:

- [Texas Hold'em starting hand odds: all 169 hands ranked](https://luckyembergames.com/guides/texas-holdem-starting-hand-odds/)
- [Poker odds chart: Texas Hold'em probabilities in one place](https://luckyembergames.com/guides/poker-odds-chart/)
- [Poker odds calculator](https://luckyembergames.com/tools/poker-odds-calculator/) and [pot odds calculator](https://luckyembergames.com/tools/pot-odds-calculator/)
- [Texas Hold'em hand rankings: poker hands ranked, with a printable chart](https://luckyembergames.com/guides/texas-holdem-hand-rankings/)
- 中文：[德州扑克起手牌胜率](https://luckyembergames.com/zh/starting-hand-win-rates/) · [德州扑克概率表](https://luckyembergames.com/zh/poker-probability-table/) · [德州扑克牌型大小](https://luckyembergames.com/zh/texas-holdem-hand-rankings/) · [德州扑克（德扑）入门大全](https://luckyembergames.com/zh/texas-holdem/) · [在线德州扑克：免费网页版](https://luckyembergames.com/zh/online-texas-holdem/) · [幸运德州：免费德州扑克游戏](https://luckyembergames.com/zh/lucky-poker/)（练习用，筹码没有现金价值，18 岁以上）

## Files

| File | What it holds |
|---|---|
| `data/starting-hand-win-rates.csv` | All 169 starting hands ranked by heads-up win rate: hand, type (pair / suited / offsuit), number of exact combinations, win rate against 1, 2, 5 and 8 random opponents |
| `data/final-hand-probabilities.csv` | Probability of each of the ten hands: best five of seven cards (played to the river) and five cards dealt |
| `data/drawing-odds-by-outs.csv` | Chance of hitting with 1 to 20 outs: flop to turn, turn to river, flop to river |
| `data/starting-hand-deal-odds.csv` | Odds of being dealt common starting hands, with combinations out of 1,326 |
| `data/flop-odds-by-holding.csv` | What the flop gives a pocket pair, two unpaired cards, two suited cards and connectors |
| `data/flop-texture-odds.csv` | Rainbow, two-tone and monotone flops; paired and trips flops |
| `data/by-the-river-odds.csv` | Sets, pairs and flushes made by the river |
| `data/preflop-all-in-matchups.csv` | Common all-in match-ups before the flop |
| `data/bigger-pair-odds.csv` | Chance that at least one opponent holds a bigger pocket pair |

## How the numbers were made

- **Starting hand win rates.** Each starting hand was dealt against random opponents with the hand evaluator from our odds calculator: three million deals per hand against one opponent, and 250,000 to 300,000 against two, five and eight. Win rate means your share of the pot when nobody folds and all five community cards are dealt, counting a split pot as the share you receive. Values are rounded to one decimal, so the last digit can differ by 0.1 from other sources.
- **Starting hands, flops, flop textures and outs** are direct combinatorics.
- **Connector draws and final-hand probabilities** are full counts with the same evaluator over all 133,784,560 seven-card combinations.
- **Bigger pair table.** The one-opponent column is exact; the others come from two million simulated deals each.

The 169 hands cover 1,326 exact two-card combinations: six for each pair, four for each suited hand and twelve for each offsuit hand.

## Using the data

You may copy, share and adapt these tables for any purpose, including commercial use, under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/) (see `LICENSE`). Please credit "Lucky Ember Games" and link to https://luckyembergames.com/guides/poker-odds-chart/ .

These are probabilities for learning the game. They are not betting advice.

## About us

Lucky Ember Games is an independent game studio. We make 3D games for phones and the web, including [Lucky Poker](https://luckyembergames.com/games/lucky-poker/), a free Texas Hold'em practice game with a guided lesson and live win odds. Lucky Poker is for adults 18+ and involves no real money: chips are free and have no cash value. iPhone and Android versions are in preparation.

Corrections and questions: info@luckyembergames.com

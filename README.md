# AMM DEX trading competition

Project for the Computational Methods in Physics course at the University of Milan, June 2026. Together with the other team we built a small decentralized exchange on a local Ethereum blockchain (Ganache), and then we competed against them for five days: the team with the most PayCoin at the end wins. The point of the game was finding the best strategy, and that included finding and using the weak points of the other team's contracts and bots.

Everything ran on a local test network with tokens that had no real value: no real money or real crypto-assets were involved.

Team A: Giorgio Venerucci and Alessandro Reverberi.
Team B: Tommaso Nobili, Ali Arfat Haroon and another student.

What Alessandro and I designed for our team:

- the Prizer loop, a three-step strategy that turned our free daily tokens into 622,597 PAY;
- three bots for the gas war (Skadi, Gleipnir, GranKhan), which won both direct clashes with the other team's bot;
- smart trading bots based on mean reversion, with parameters optimised by a genetic algorithm: +122.9% on average in simulation, against −33% for the random bots.

Here there is a description of the project, the charts and the full report (in Italian). The code is not included.

## How the exchange works

There are three ERC-20 tokens: PayCoin, which is the currency, TokenA and TokenB. Each token has a pool with PayCoin that works like Uniswap v2 (constant product x · y = k), with a 0.3% fee on every swap that goes to the manager of the pool. We managed the TokenA pool, Team B the TokenB pool.

The other contracts are Challenge, Prizer and a faucet for the bots. 100 bots traded at random all day to keep the market moving, and the managers used a Telegram bot for the manual operations. After the start we gave up the ownership of the contracts, so nobody could add new minters; an emergency mint needed the signature of both managers.

## Rules

- At the end only liquid PayCoin counts.
- You can't swap on your own pool.
- Challenges: whoever starts one gets 2,000 PAY, whoever redeems it first gets 50,000 PAY. Each team had to start between 4 and 10.
- Prizer: at noon of day N it mints 10·N % of the team's token to the manager. The hard part is turning these tokens into PayCoin.

## Our strategy

### Prizer loop

The pool contract let the manager call `swapTokenForOtherToken`. We used it to turn our free TokenA into PayCoin without swapping on our own pool: in a single transaction we swapped TokenA for PayCoin and then for TokenB, and after that we sold the TokenB on the other pool. In five days the loop made 622,597 PAY.

### Gas war

Team B had a bot, Eagle, that saw our mint and answered with a higher gas price. Their slippage protection (`minOut`) was the weak point: if our transaction moved the reserves before theirs was mined, theirs reverted. We developed three versions of our bot:

| Day | Our bot | What happened | Prizer loop |
|---|---|---|---|
| 2 | Skadi, 600 gwei against their 300 | our transaction went first and their loop reverted | +136,297 PAY |
| 3 | Gleipnir, replaces the transaction by itself and always closes in PayCoin | Eagle was off | +133,560 PAY |
| 4 | Gleipnir | Eagle tried a bait at 50 million gwei, our loop went through | +148,223 PAY |
| 5 | GranKhan, ignores the baits and looks at the real effect of their transaction | Eagle was off | +153,517 PAY |

The only two direct clashes were on day 2 and day 4, and we won both.

## Smart bots

Besides the random bots, we developed "smart" bots that bet on the price going back to its mean. The signal is a z-score of the price, the order size grows with the strength of the signal, and the parameters of each bot (its "genome") were chosen with a genetic algorithm. In 20 simulations of the competition they made +122.9% on average, against −33% for the random bots. We didn't use them in the competition, because there was no time to test them on the real chain and we preferred the random bots, which we already knew were stable.

## Result

Final result: 897,631 PAY for Team A, 3,122,532 for Team B.

![PAY of the two managers during the five days (labels in Italian)](figures/manager-balances.png)

Most of the gap comes from day 1. At the start our manager wallet had no ETH for gas, and our redeem script used 2 gwei and checked every 2 seconds, while Team B used 100 gwei and reacted to the events in real time. They redeemed all 20 challenges, about 1 million PAY more than us.

The rest comes from how the tokens were sold. Selling everything in a single transaction protected our loop from Eagle, but cost a lot in slippage: splitting the sales over time would have cost much less. It's a trade-off between execution cost and exposure to the other team's bot, and in hindsight we would have split the sales.

TokenA went from 1,000 PAY to a peak of 81,782 and closed at 16,507. The pool was small, so every trade moved the price a lot.

## What we learned

- Gas priority and reacting to events in real time count more than writing code fast.
- One function with too many permissions is enough to open a strategy nobody had planned.
- The other team's protection can be turned against them.
- Large orders in a small pool should be split: the right balance between slippage and exposure to other bots is part of the strategy.

## Files

- `report/report-it.pdf`: the full report (Italian, 33 pages)
- `figures/`: charts of the competition

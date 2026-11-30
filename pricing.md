# Pricing

Scanning is free every day and needs no account. Weephole Pro is a pass paid once from your wallet.

## Free

- **2 new scans a day**, counted per address and back at 00:00 UTC.
- Every public card and score, of every project. Opening a card costs nothing, and a project read in the last few
  hours answers from that read without spending a scan.
- Your owner report, once you prove a project is yours, with 1 plain explanation a day.
- 3 questions a day about a check, and 3 tokens on your watchlist.

## Pro

**$15 for 30 days**, paid in ETH on Robinhood Chain through the `WeepholePass` contract at the Chainlink ETH/USD rate of
the moment. Each pass adds 30 days to your Pro time, after any time still running. There is no subscription.

| Included | Free | Pro |
| :--- | :--- | :--- |
| New scans | 2 a day per address | More each day, counted per account |
| Read a repository again within 6 hours | | 3 a day |
| Questions about a check | 3 a day | 40 a day |
| Deeper checks of a project's site | | 3 a day |
| Tokens on your watchlist | 3 | 50 |
| A rescan when your code or site changes, with an alert | | Included |
| Plain explanations in your owner reports | 1 a day | Included |

## Paying for a pass

A pass costs `quote(1)` on the contract: the price in ETH at the feed's latest answer, rounded up to the next wei.
`buy` takes the cost, sends it straight to the treasury, and returns anything sent above it in the same transaction.
Anyone can read the price, a quote and an account's Pro time on chain (see [Contracts](contracts.md)).

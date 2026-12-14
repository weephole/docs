# Pricing

Scanning is free every day and needs no account. Weephole Pro is a pass paid once from your wallet. A Review is one
payment for a full read of a project's contracts, repository and site, priced by the size of its code.

## Free

- **2 new scans a day**, counted per address and back at 00:00 UTC.
- Every public card and score, of every project. Opening a card costs nothing, and a project read in the last few
  hours answers from that read without spending a scan.
- Your owner report, once you prove a project is yours, with 1 plain explanation a day.

## Pro

**$15 for 30 days**, paid in ETH on Robinhood Chain through the `WeepholePass` contract there, at the Chainlink ETH/USD
price at the moment you pay. The other direct way is HYPE on Elysium, through the `WeepholePass` contract there at the
HYPE/USD price of `WeepholeFeed`. Each pass adds 30 days to your Pro time, after any time still running, and a pass on
either chain counts. There is no subscription.

The same pass, and a Review, can also be paid from Base, Ethereum, Arbitrum, Optimism, BNB Chain, HyperEVM, Polygon or
Solana. Relay carries the payment to Robinhood Chain and calls the same contract there, with Relay's fee shown before
you sign. Pro goes to the wallet you sign in with on Weephole.

More ways to get Pro, on Robinhood Chain from the wallet you sign in with unless noted:

- **Burn the Weephole coin.** Send the coin (`0x4Df08Df18531F469D1fE06F83B94F3cd0b1f69fE`) to the burn address
  `0x000000000000000000000000000000000000dEaD`, then count the transaction on the pricing page. $12 of the coin, valued
  at its price in the block of the burn, adds 30 days of Pro after any time still running, and a larger burn adds more
  days in proportion. Each transaction counts once.
- **Burn the Weephole coin for scans.** The same burn, $1 of the coin, adds a stored scan to your account, used once
  the day's free scans are spent. A larger burn adds one scan for each dollar.
- **Launch offer: 3 months of Pro for $9.** Paid once in ETH, straight to the treasury
  (`0xFD55BEE222b01A1bf3De761973f730561a01730C`), valued at the Chainlink ETH/USD price in the block of the payment.
  All of it buys the Weephole coin back and burns it. One offer per wallet.
- **Launch offer on Solana: 3 months of Pro for $9.** Paid once in USDC or SOL from any Solana wallet, straight to the
  Solana treasury (`2jzqaB7f4uB8GAkYKYWxLM3sJdvWMazppowA9eMZZQsX`). 9 USDC, or SOL at the Chainlink SOL/USD price when
  the payment is counted. Pro goes to the wallet you sign in with on Weephole. All of it buys the Weephole coin back and
  burns it. One launch offer per wallet, in ETH or on Solana.

Two thirds of every Pro pass and every Review buy the Weephole coin back and send it to the burn address too. Every
buyback and every burn by holders is listed with its transaction at [weephole.run/burned](https://weephole.run/burned).

| Included | Free | Pro |
| :--- | :--- | :--- |
| New scans | 2 a day per address | More each day, counted per account |
| Scan a project again any time, with one of the day's scans | Yes | Yes |
| Questions about a check | Coming soon | Coming soon |
| Deeper checks of a project's site | | 3 a day |
| Tokens on your watchlist | Coming soon | Coming soon |
| A rescan when your code or site changes, with an alert | Coming soon | Coming soon |
| Package alarm in your owner report | Yes | Yes |
| Release lock on your site | | Included |
| Plain explanations in your owner reports | 1 a day | Included |

## Reviews

Token Review, Project Review and Protocol Review read a project's contracts, repository and site from start to finish
on their own, and hand the team a report, a page to share and an onchain record. Each is one payment in ETH on
Robinhood Chain through the `WeepholeReview` contract, or in HYPE through the one on Elysium, ordered by the project's
verified owner from its owner report.

| | Token Review | Project Review | Protocol Review |
| :--- | :--- | :--- | :--- |
| Price | **$49** | **$149** | **$399** |
| Contracts in scope | 1 | Up to 5 | Up to 20 |
| nSLOC of your own verified source | Up to 500 | Up to 2,000 | Up to 8,000 |
| What it reads | The contract | Contracts, repository and site | Contracts, repository and site |
| Reads after fixes | 1 within 14 days | 3 within 30 days | 10 within 60 days |
| Pro included | | 30 days | 60 days |

nSLOC counts the lines of your own verified source: comments, blank lines, standard libraries, tests, mocks, scripts
and generated verifiers are left out. Every package includes a report with each finding, where it sits and a plain
explanation, a review page to share with a README badge, and the result recorded onchain in `WeepholeRegistry`.
[Reviews](reviews.md) explains what a review reads and what the buyer gets.

## Paying for a pass

A pass costs `quote(1)` on the contract: the price in the chain's coin (ETH on Robinhood Chain, HYPE on Elysium) at
the feed's latest answer, rounded up to the next wei.
`buy` takes the cost, sends it straight to the treasury, and returns anything sent above it in the same transaction.
Anyone can read the price, a quote and an account's Pro time on chain (see [Contracts](contracts.md)).

## Paying for a review

A review costs `quote(packageId)` on `WeepholeReview`: the package's USD price in the chain's coin (ETH on Robinhood
Chain, HYPE on Elysium) at the feed's latest answer, rounded up to the next wei. Your wallet sends that amount plus 1% under the order's id, and the contract sends the
cost to the treasury and returns the rest in the same transaction. Each order is paid once.

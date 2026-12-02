# Contracts

Weephole runs on Elysium (chain ID 99901), which holds the registry of released scans, the Pro pass paid in HYPE, the
contract that takes Review payments, and the HYPE/USD feed both read. Robinhood Chain (chain ID 4663), where Weephole
launched, holds the first registry with its earlier records and the first Pro pass, paid in ETH. Their sources, tests and a byte-for-byte rebuild of each
deployment are in [weephole/contracts](https://github.com/weephole/contracts).

## Elysium

| Contract | Address | What it does |
| :--- | :--- | :--- |
| WeepholeRegistry | [`0x9c8c11d21C73aCB373AdbC57B7f8429b3b477f04`](https://elysium.kinetiq.xyz/address/0x9c8c11d21C73aCB373AdbC57B7f8429b3b477f04) | Records released scans of verified projects |
| WeepholePass | [`0x23076B109fB4657B2023805ac77D3c09C2936526`](https://elysium.kinetiq.xyz/address/0x23076B109fB4657B2023805ac77D3c09C2936526) | Sells Weephole Pro in 30 day passes, priced in USD and paid in HYPE at the rate of WeepholeFeed |
| WeepholeReview | [`0xb2B96dEEb0C406A9c4d2ac79841DC81FAf2914E3`](https://elysium.kinetiq.xyz/address/0xb2B96dEEb0C406A9c4d2ac79841DC81FAf2914E3) | Takes the payment of a Review order, priced in USD per package and paid in HYPE at the rate of WeepholeFeed |
| WeepholeFeed | [`0xd67857cd2f52114820B7B49966032785320134e3`](https://elysium.kinetiq.xyz/address/0xd67857cd2f52114820B7B49966032785320134e3) | The HYPE/USD price the pass and WeepholeReview read |

## Robinhood Chain

The earlier deployment. Its registry keeps the records written there before records moved to Elysium, and a pass
bought there keeps counting.

| Contract | Address | What it does |
| :--- | :--- | :--- |
| WeepholeRegistry | [`0xf316597654286C39dC880270360bBd20710c7976`](https://robinhoodchain.blockscout.com/address/0xf316597654286C39dC880270360bBd20710c7976) | Holds the records of released scans written before records moved to Elysium |
| WeepholePass | [`0xd67857cd2f52114820B7B49966032785320134e3`](https://robinhoodchain.blockscout.com/address/0xd67857cd2f52114820B7B49966032785320134e3) | Sells Weephole Pro in 30 day passes, priced in USD and paid in ETH at the Chainlink ETH/USD rate |

Payments on both chains go to the same treasury, `0xFD55BEE222b01A1bf3De761973f730561a01730C`
([Elysium](https://elysium.kinetiq.xyz/address/0xFD55BEE222b01A1bf3De761973f730561a01730C),
[Robinhood Chain](https://robinhoodchain.blockscout.com/address/0xFD55BEE222b01A1bf3De761973f730561a01730C)).

## WeepholePass

The same contract, built from the same source, on both chains.

- `priceUsd8()` is the price of one pass in USD with 8 decimals: `1500000000` is $15.
- `quote(periods)` is the cost of `periods` passes now, in wei of the chain's coin (HYPE on Elysium, ETH on Robinhood
  Chain), rounded up.
- `buy(beneficiary, periods, maxWei)` pays for `periods` passes (1 to 12) for `beneficiary`. It reverts when the cost
  passed `maxWei`, sends the cost to the treasury and returns the rest in the same call.
- `expiry(account)` and `isPro(account)` give an account's Pro time on that chain. Weephole counts the later of the
  two.

On Elysium the pass reads WeepholeFeed. On Robinhood Chain it reads Chainlink's ETH/USD feed,
[`0x78F3556b67E17Df817D51Ef5a990cDaF09E8d3A9`](https://robinhoodchain.blockscout.com/address/0x78F3556b67E17Df817D51Ef5a990cDaF09E8d3A9).

## WeepholeReview

Takes one payment per Review order. Package `1` is Token Review ($49), `2` Project Review ($149) and `3` Protocol
Review ($399).

- `priceUsd8(packageId)` is the package's price in USD with 8 decimals.
- `quote(packageId)` is its cost in HYPE now, in wei, rounded up.
- `pay(orderId, packageId, maxWei)` pays an order once. `orderId` is the id Weephole gives the order. It reverts when
  the cost passed `maxWei` or the order is already paid, sends the cost to the treasury and returns the rest in the
  same call, so the contract holds no HYPE.
- `paymentOf(orderId)` returns the payer, the package, the time, the HYPE paid and the USD price of an order's payment.
  Weephole reads it to start the review.

Every payment emits `ReviewPaid(orderId, payer, packageId, costWei, priceUsd8, usdPrice)`.

## WeepholeFeed

The HYPE/USD price on Elysium, with 8 decimals, answered by `latestRoundData()` in the shape of a Chainlink feed. Its
keeper, [`0x4E0fd8E14403b573270B36e5ab2EdfF6F683Ba21`](https://elysium.kinetiq.xyz/address/0x4E0fd8E14403b573270B36e5ab2EdfF6F683Ba21),
writes the HyperCore oracle price of HYPE into it, read on HyperEVM. Each answer carries the time it was written, and the
pass and WeepholeReview take an answer only while it is fresher than 26 hours.

## WeepholeRegistry

On Elysium, and before it on Robinhood Chain, whose records stay as written. One record per released scan of a verified project. A record holds the Security score and the Repo history score (255
when the project has no repository), the share of the project read in basis points, a hash of what was read (the commit,
the site or the contract), the sha256 of the public card's canonical JSON, the scanner version, the scan time and the
time it was written. The scores, hashes and times of a stored record are never rewritten, and each new record of a
project comes from a later scan than the one before it.

Read a record with `get(id)` or `latest(projectId)`, and the number of records with `count()`. Records are written by the
attester, `0x28b68c242f26d559893b49A9a3982cac3da19549`, the same address on both chains
([Elysium](https://elysium.kinetiq.xyz/address/0x28b68c242f26d559893b49A9a3982cac3da19549),
[Robinhood Chain](https://robinhoodchain.blockscout.com/address/0x28b68c242f26d559893b49A9a3982cac3da19549)). A card's
record link opens the explorer of the chain its record is on.

## Check them yourself

- `node script/reproduce.mjs` in [weephole/contracts](https://github.com/weephole/contracts) rebuilds every contract
  from source and compares it with the chain it is on.
- `npm run verify` in [weephole/verify](https://github.com/weephole/verify) checks their code, their roles, the pass
  and Review prices against the feeds, the freshness of the HYPE/USD feed, and the public API.
- [weephole/interfaces](https://github.com/weephole/interfaces) has the ABIs and addresses as JSON and TypeScript.

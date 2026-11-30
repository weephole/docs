# Contracts

Weephole's contracts live on Robinhood Chain (chain ID 4663). Their sources, tests and a byte-for-byte rebuild of each
deployment are in [weephole/contracts](https://github.com/weephole/contracts).

| Contract | Address | What it does |
| :--- | :--- | :--- |
| WeepholePass | [`0xd67857cd2f52114820B7B49966032785320134e3`](https://robinhoodchain.blockscout.com/address/0xd67857cd2f52114820B7B49966032785320134e3) | Sells Weephole Pro in 30 day passes, priced in USD and paid in ETH at the Chainlink ETH/USD rate |
| WeepholeRegistry | [`0xf316597654286C39dC880270360bBd20710c7976`](https://robinhoodchain.blockscout.com/address/0xf316597654286C39dC880270360bBd20710c7976) | Records released scans of verified projects |

## WeepholePass

- `priceUsd8()` is the price of one pass in USD with 8 decimals: `1500000000` is $15.
- `quote(periods)` is the ETH cost of `periods` passes now, in wei, rounded up.
- `buy(beneficiary, periods, maxWei)` pays for `periods` passes (1 to 12) for `beneficiary`. It reverts when the cost
  passed `maxWei`, sends the cost to the treasury and returns the rest in the same call.
- `expiry(account)` and `isPro(account)` give an account's Pro time.

The ETH/USD feed is Chainlink's on Robinhood Chain,
[`0x78F3556b67E17Df817D51Ef5a990cDaF09E8d3A9`](https://robinhoodchain.blockscout.com/address/0x78F3556b67E17Df817D51Ef5a990cDaF09E8d3A9).
Payments go to the treasury
[`0xFD55BEE222b01A1bf3De761973f730561a01730C`](https://robinhoodchain.blockscout.com/address/0xFD55BEE222b01A1bf3De761973f730561a01730C).

## WeepholeRegistry

One record per released scan of a verified project. A record holds the Security score and the Repo history score (255
when the project has no repository), the share of the project read in basis points, a hash of what was read (the commit,
the site or the contract), the sha256 of the public card's canonical JSON, the scanner version, the scan time and the
time it was written. The scores, hashes and times of a stored record are never rewritten, and each new record of a
project comes from a later scan than the one before it.

Read a record with `get(id)` or `latest(projectId)`, and the number of records with `count()`. Records are written by the
attester, [`0x28b68c242f26d559893b49A9a3982cac3da19549`](https://robinhoodchain.blockscout.com/address/0x28b68c242f26d559893b49A9a3982cac3da19549).

## Check them yourself

- `node script/reproduce.mjs` in [weephole/contracts](https://github.com/weephole/contracts) rebuilds both contracts
  from source and compares them with the chain.
- `npm run verify` in [weephole/verify](https://github.com/weephole/verify) checks their code, their roles, the pass
  price against the feed, and the public API.
- [weephole/interfaces](https://github.com/weephole/interfaces) has the ABIs and addresses as JSON and TypeScript.

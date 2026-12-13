# How a scan works

Paste a GitHub repository or account, a website, a contract or token address, or an X post that names one of them.
Weephole links the repository, the site and the contracts it finds into one project and reads each part in turn, in a
sealed sandbox, against files and responses only.

Contracts and tokens are read on Robinhood Chain, Elysium, Base, Ethereum, Arbitrum, BNB Chain, HyperEVM and Solana. A
contract address pasted on its own is looked for on Robinhood Chain first, then on Elysium, then on the other EVM chains.

On Solana, paste a mint or a program. A mint is read for its mint and freeze authority, whether its metadata can still
change, its holders and the top ten share, and the launch curve or pools found among its largest holders. A program is
read for its loader, whether it can still be upgraded, its last deploy and its size.

## What is read

| Part | What Weephole reads |
| :--- | :--- |
| Repository | Every file at the latest commit and the commit history: keys and secrets in code and in past commits, dependencies against known advisories, tests, CI workflows, lockfile, security policy, license, branch protection and signed commits. The history feeds Repo history and the Builder check |
| Site | Every page it can reach with its scripts: keys in the shipped bundle, wallet requests wider than the action needs, security headers, third-party scripts, source maps. Domain and DNS: renewal, certificate, SPF and DMARC, CAA and DNSSEC, subdomains open to takeover. Phishing flags: the site's address against the MetaMask and ScamSniffer wallet blocklists, and what a wallet or host review would flag. Speed on a phone, broken links and the share preview |
| Contracts | Verified source, who controls each contract (one key, a multisig, a timelock, or no one), mint, pause, upgrade, fee and blacklist powers, static analysis of the verified source, and a buy and a sell on a fork of the chain, then each owner power used on that fork to show what it does to a holder |
| Token | Holders and the top ten share (pools, burn addresses and launch curves left out), the deployer and the wallets it funded, liquidity, active trading controls, wallets funded from one source, and wallets that bought in the first blocks |
| Reality check | The project's site opened in a sandboxed browser and used like a visitor would, with a wallet that holds nothing. Its own API answers and the chain are read and compared with what the project says it does |

## How a finding is confirmed

1. **Gather.** Repository, site and contracts are linked as one project.
2. **Read.** Every commit, every page with its bundles, and every contract.
3. **Confirm.** A value shaped like a key has to pass its own check: a checksum, a matching key pair, an address
   derived from the key, or a read on chain.
4. **Filter.** Placeholder values and test keys are dropped. A finding that sits only in test, example or third-party
   files stays on the card at low severity, with the reason saying where it was found. A live key is never lowered.
5. **Grade.** Each finding gets a kind and a severity. A key that can move funds or hold a contract role is critical.
6. **Publish.** The public card is published and the verified owner opens the report.

Only confirmed findings count toward a score.

## Reads that answer from an earlier one

A repository read in the last 6 hours, or one whose latest commit has not changed, answers from that read. So does a
site read in the last 24 hours. Opening a card costs nothing.

## Private reads before a launch

A team can scan before it goes public. A private repository is read through the Weephole GitHub App, and a zip of a
build can be uploaded. Neither makes a public card: the result opens as an owner report. An uploaded build is read with
the network cut off and deleted when the read ends.

## Ownership

An owner proves a project is theirs with any one of four proofs: a TXT record on the domain, a file served from the
site, the Weephole GitHub App installed by a repository admin, or a signature from the wallet that owns the project's
contract. Weephole checks the proof again before it serves the report. The verified owner sees the owner report, can
post one public reply under the card, and can place the project's badge in its README.

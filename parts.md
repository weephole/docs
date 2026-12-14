# The other parts

Beside [Security](security.md), five parts can feed the Weephole score. Each one applies only when its read finished,
and each keeps its own number and word on the card.

## Reality

The Reality check opens the project's site in a sandboxed browser and uses it like a visitor would, with a wallet that
holds nothing. It reads the site's own API answers and the chain, and compares what it sees with what the project says.

Each finding is something seen working, something described that was not found, or something that was not shown, with
the page, API answer, explorer page or transaction behind it. The number comes from those findings alone, the same way
every time. The main action, the numbers the site shows, the contracts it names and up to three further features are
each worth:

| Seen | Worth |
| :--- | ---: |
| Working | 90 |
| Working in part | 55 |
| Not shown | 20 |
| Not found | 0 |

A contract counts as working when the site's code or its API answers use it, or when it is read through another
contract the site uses. An address the project names that turns out to be a wallet (it has sent a transaction or holds
a balance) is listed as a wallet and leaves the number alone.

The Reality score is their mean, then capped:

| When | Reality stays at |
| :--- | :--- |
| Nothing was seen working | 34 or less |
| Fewer than two things seen working, or anything not found | 74 or less |
| Two things not found, or clearly more unseen than seen | 54 or less |
| More things not found than seen working | 34 or less |

| Word | Score |
| :--- | :--- |
| SHOWN WORKING | 75 and up |
| MOSTLY SHOWN | 55 to 74 |
| PARTLY SHOWN | 35 to 54 |
| LITTLE SHOWN | 20 to 34 |
| NOT SHOWN | Under 20. The Weephole score then stays at 40 or less |

While the check is still reading, or when the site could not be opened (UNCLEAR), Reality is left out and the other
parts share its weight.

## Repo history

| Item | Points | Full at |
| :--- | ---: | :--- |
| Age | 20 | 365 days since the repository began |
| Activity | 20 | 60 active days in the last 180. A long record earns up to 14 here even when the last months were quiet, full at 36 months with commits |
| Continuity | 10 | Commits in 9 of the last 12 months |
| Contributors | 15 | 5 people with 3 or more commits each. Automation accounts never count |
| Originality | 20 | Not a fork 10, vendored files under a fifth 5, a first commit under half of the code 5 |
| Effort | 15 | Half from own lines (full at 20,000), half from commits (full at 300) |

More than half of all commits on one day takes 10 points, and commit times that look scripted or repeat to the second
take 10 more. ESTABLISHED starts at 75, GROWING at 45, and NEW sits under it. A repository less than 30 days old holds
the Weephole score at 70 or less.

## Builder check

The Builder check reads the GitHub account and the repository behind a project.

| Item | Points | What earns it |
| :--- | ---: | :--- |
| Account history | 25 | Account age (full at three years), followers, public repositories, and repositories from before this one |
| Commit authenticity | 25 | Commits spread over many days, no single bulk first commit, few whitespace-only commits, no scripted timestamps. A fork earns 0 |
| Activity | 25 | Active days in the last 180 or a long record, months with commits, and steady work around the contract's deployment |
| README claims against the code | 15 | The share of what the README claims that the code supports |
| Contract alignment | 10 | The verified contract source found in the repository, the deployer found in it, and the site linking to it |

Contract alignment applies only when a contract is linked; without one, the other four are scaled to 100. An item that
could not be read counts 0. With fewer than three of the five items read, the word is LITTLE EVIDENCE and the score
stays at 34 or less. PROVEN BUILDER starts at 85, ACTIVE BUILDER at 65, THIN HISTORY at 40, and LITTLE EVIDENCE sits
under it.

## Holders

A token starts at 100 and loses points for what its holdings show. Pools, burn addresses, launch curves and the wallets
exchanges publish for their reserves are left out of the holder shares: what an exchange wallet holds is its users' coins
in custody, not one holder's stake.

| What the read shows | Points |
| :--- | ---: |
| The ten largest holders own over 50% | 40 |
| The ten largest holders own 30% to 50% | 20 |
| The ten largest holders own 20% to 30% | 10 |
| The deployer, with the wallets it funded, holds over 5% | 20 |
| Liquidity not shown to be locked or burned | 20 |
| Each active trading control | 15, and 30 at most |
| Wallets funded from the same source hold over 10% | 15 |
| Wallets that bought in the first blocks still hold over 5% | 15 |

The last two come from the deeper holder read, and count only when it read them. A token on its launch curve counts as
locked liquidity. When the wallets of two exchanges are read sending the token out to their users, it trades on their
books and unlocked liquidity takes nothing. A wallet that only received the token proves nothing, since anyone can send a
coin to an exchange's wallet.

SPREAD starts at 70, CONCENTRATED at 35, and CONTROLLED sits under it. A token with fewer than 50 holders, or traded for
under 7 days, reads NEW and stays at 60 or less. With fewer than 100 holders, when the full count is known, the
Weephole score stays at 60 or less.

On Solana no endpoint we read lists every holder, so the count stays unknown. There a token that two exchanges are read
paying out to their users counts as widely held, and its age comes from the first transaction of its metadata account.
When that account has more transactions than one read returns, the oldest one read is the age the token has at least.

## Site health

```
Site health = 60% phone speed + 20% links + 20% share preview, less 10 for each insecure request (30 at most)
```

| Item | How it is measured |
| :--- | :--- |
| Phone speed | The Lighthouse performance score on a phone, in a sandboxed Chrome |
| Links | 100, less 20 for each of the site's own pages that answers with an error |
| Share preview | 20 each for a title, a description, a share image that loads, a favicon and a Twitter card tag |
| Insecure requests | Requests over plain HTTP from a secure page |

An item that could not be measured drops out and the others are weighed up; without a phone speed reading there is no
Site health score. GOOD starts at 90, FAIR at 50, and POOR sits under it. A measurement is kept for 24 hours.

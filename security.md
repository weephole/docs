# Security

Security is half exposure and half hygiene:

```
Security = round(0.5 × exposure + 0.5 × hygiene)
```

When no practice applies (a private upload read for keys only), Security is the exposure alone.

This number is the free check. Until a Pro account has read the project or the token, the card shows half of it and
reads FREE CHECK; once a Pro read has finished, it shows in full (see [The Pro check](score.md#the-pro-check)).

## Exposure

Exposure starts at 100. Each open confirmed finding takes points by its severity:

| Severity | Points |
| :--- | ---: |
| Critical | 45 |
| High | 20 |
| Medium | 7 |
| Low | 2, and 10 at most for all low findings together |
| Info | 0 |

A finding that sits only in test, example or third-party files counts as low. A key that can move funds or hold a
contract role is critical.

## Hygiene

Hygiene is the share of points earned over the practices that apply to what was read, from 0 to 100. A part that
applies but could not be read lists its practices unearned and says so.

### Repository

| Practice | Points |
| :--- | ---: |
| Tests in the repository | 8 |
| CI builds or tests on every change | 8 |
| Lockfile committed | 4 |
| Automated dependency updates | 4 |
| Security policy published | 4 |
| License file | 2 |
| Workflows pin actions to a commit and set their token's permissions | 6 |
| Default branch protected | 4 |
| Half or more of the last 100 commits signed | 4 |
| No dependency with a high or critical advisory | 6 |

### Website

| Practice | Points |
| :--- | ---: |
| Content-Security-Policy without inline scripts (4 with them) | 10 |
| HSTS for six months or more | 5 |
| Frame protection | 3 |
| nosniff header | 2 |
| No source maps served | 5 |
| Third-party scripts pinned with integrity or self-hosted | 5 |
| SPF and DMARC enforced | 6 |
| CAA or DNSSEC set | 3 |
| Modern TLS with a trusted certificate valid for more than 14 days | 4 |
| Domain renewal more than 60 days away | 2 |
| No subdomain takeover candidate | 5 |

### Contracts

| Practice | Points |
| :--- | ---: |
| Contract source verified | 10 |
| Owner powers renounced or held by a multisig or timelock | 12 |
| No unbounded mint, pause or blacklist power | 8 |
| Static analysis ran on the verified source | 8 |
| A sell returns 90% or more (when a sell ran on a fork) | 6 |

Contract practices apply when a contract was read as the project's own; a contract that a repository or site only
names adds none. Liquidity counts once, in the Holders part.

## Limits

While a critical finding is open, Security stays at 25 or less. While a high finding is open, it stays at 59 or less.

## Bands

| Band | When |
| :--- | :--- |
| IN REVIEW | The card is held for its owner |
| CRITICAL | At least one critical finding is open |
| PARTIAL READ | Less than half of the project was read |
| EXPOSED | A high finding is open, or exposure is 59 or less |
| CLEAN | 85 and up: nothing serious is open and most practices are verified |
| MINOR | 60 to 84: small findings or missing practices remain |
| BASIC | Under 60 with nothing serious open: few practices could be verified |
| FREE CHECK | In place of CLEAN, MINOR or BASIC until a Pro account has read the project: the free check counts at half |

The first row that matches wins.

## What a scan finds

| Kind | What it is |
| :--- | :--- |
| Exposed keys | Wallet keys, seed words and API credentials in code, in past commits or in the shipped bundle |
| Wallet requests | Site scripts that ask for approvals, permits or signatures wider than the action needs |
| Contract powers | Who can mint, upgrade, set fees, pause or blacklist, and which address holds each power |
| Vulnerable packages | Dependencies with known advisories |

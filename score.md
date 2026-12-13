# The Weephole score

Every project gets one Weephole score, from 1 to 100. It is the weighted mean of the parts that apply to the project,
then held down by a few limits. Points are earned by evidence: a practice that could not be read earns nothing. The
same facts always give the same numbers, and each part keeps its own number and word on the card.

## Parts and weights

| Part | Weight | Applies when |
| :--- | ---: | :--- |
| Security | 30 | Always |
| Reality | 25 | The Reality check of the project's site finished with a score |
| Holders | 20 | A token was read |
| Repo history | 10 | A repository was read |
| Builder check | 10 | The Builder check of a GitHub account or repository has a score |
| Site health | 5 | The site was measured |

Repo history and the Builder check together are the GitHub share, 20 in all: 10 each when both apply, 20 for the one
that does. The weights of the parts that apply are scaled to 100.

A website read without any of its code (no public repository, and no private repository or build read for it) counts
Repo history as 0 at its weight, with "No public repository" as the reason. It counts in the mean only, never as the
weakest part.

## The Pro check

Security counts two checks: the free check and a Pro check. Until a Pro account has read the project or the token,
Security shows half of the free check's number and reads FREE CHECK, so a free check of 90 shows as 45, and the
Weephole score is computed with 45. Once a read a Pro account asked for has finished, Security counts in full on every
read of that project or token after it. The card and the token page show the free check's number beside the half.

## A token and its project

A token that belongs to a project shows the project's score. On the token page, in the checks list and in the bots'
answers, the token reads the same number and word as the project's card, and follows the card each time the project is
read again. A token belongs to a project when the project's own site or code names its contract, or when the project
was read with it. A site that only the token's listing names does not count. When the token's own read found an open
critical or high finding that holds it lower, the token keeps its own number.

## Words

| Word | Score |
| :--- | :--- |
| STRONG | 85 to 100 |
| GOOD | 70 to 84 |
| FAIR | 50 to 69 |
| WEAK | 30 to 49 |
| LOW | 1 to 29 |

`PARTIAL READ` replaces the word when less than half of the project was read.

## Limits

After the weighted mean, these limits apply in order. The card names the one that set the number.

| Limit | The score stays at |
| :--- | :--- |
| Weakest part | No more than 30 points above the weakest part |
| A repository less than 30 days old | 70 or less |
| Fewer than 100 holders, when the full count is known | 60 or less |
| Reality reads NOT SHOWN: the product was not shown working | 40 or less |
| An open critical finding | 20 or less |
| An open high finding | 45 or less |
| Less than half of the project read | 60 or less, and the word is PARTIAL READ |

The lowest score, overall or on a part, is 1.

## Coverage

Coverage is the share of the project that was read, by part: the repository counts 35, the site 35 and the contracts 30,
over the parts the project has. A project with a repository and a site, of which only the site could be read, has 50%
coverage.

## What holds it back

Each part lists what it misses and how many points each item costs on that part. Weighted by the part's share of the
score, the two or three items that cost the most appear under the score as "What holds it back", and the strongest
facts on each side appear as green and red flags.

## Cards without a number

A card held for its owner shows IN REVIEW and no number, until the owner has seen the live finding first (see
[Reading a card](cards.md)). When nothing of a project could be read, its card shows no number and no word: it says why
(it did not answer in time, it turned the reader away, it could not be reached, it sent the reader elsewhere, nothing
was found, or nothing came back), and it can be read again at once.

## Each part

[Security](security.md) is half exposure and half hygiene, counted in full once a Pro account has read the project. [Reality, Repo history, the Builder check, Holders and Site
health](parts.md) each have their own scale and words.

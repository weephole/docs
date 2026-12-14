# Reading a card

Every project read on Weephole gets a public card at `https://weephole.run/card/<slug>`. A token also has a page at
`https://weephole.run/token/<chain>/<address>`.

## The public card

| On the card | What it tells you |
| :--- | :--- |
| Weephole score and word | The weighted score over every part that applies, and its word (see [The Weephole score](score.md)) |
| What holds it back | The two or three items that cost the most points |
| Parts | Security, Reality, Repo history, Builder check, Holders and Site health, each with its own number, word and weight |
| Green and red flags | The strongest facts each way: practices verified, a long record, holder concentration, a missing policy |
| Open findings | Confirmed findings by severity, and their kinds |
| Coverage | How much of the project was read, in words: files, pages and contracts |
| Contracts | How many were read, how many have verified source, who controls them, what a sell on a fork returned, and each owner power proven on that fork |
| Phishing flags | How many public wallet blocklists list the site, and how many items the verified owner has to settle before launch. The owner report names each list and the entry, with where to ask for a removal, and gives a contract registry post for the project's own verified contracts |
| How this was read | Every step of the scan, kept with the card |
| Scan date | When the read finished; the card links to its share image and, for a verified project, its badge |

File locations, masked previews and the addresses a finding controls never appear on the public card.

## The owner report

A verified owner opens the owner report: every finding at its file and line or its address, a masked preview of a key,
the address it controls and its balance, why it matters, and the steps that close it. Findings fixed since the last scan
are listed apart. From the report the owner runs another scan.

- **Package alarm.** Every read of the repository keeps the package versions its npm and Rust lockfiles pin. When a
  malicious release of one of them is published, the report shows it with the advisory and the steps to take.
- **Release lock.** With Pro, the owner registers the release the site serves. Every 5 minutes Weephole reads the start
  page again and compares the scripts it loads, the content of the site's own scripts, the hosts scripts come from and
  the domain's name servers. A change shows in the report as soon as it is seen. The public card says whether the site
  still matches the registered release, and says it no longer does once the change is seen on two checks in a row.

## Held cards

When a scan finds a live key, the card is held for its owner: for 72 hours it shows IN REVIEW and no score, while the
owner sees where the key sits and closes it. A rescan after the fix releases the card with the new read. After 72 hours
the score is shown, and the kind of that finding stays off the public card while the key is live.

## Around the card

- **Ask this check (Coming soon).** Questions about one check, answered only from what that check read, each with its source.
- **Deeper check.** A second, longer read of the product in two passes, on its own page, with Pro.
- **Votes.** Signed-in readers can agree or disagree with the latest read.
- **Team reply.** The verified owner can post one short public reply under the card.
- **Watchlist (Coming soon).** A signed-in reader can watch tokens. Each one is read again every hour and checked in full every six
  hours, and a message goes out when a fact changes: holder shares, the owner, a proxy upgrade, a tax or a trading
  control.

## Badge

A verified project can show its latest Security score, band and scan date in its README:

```md
[![Weephole score](https://weephole.run/v1/badge/<slug>.svg)](https://weephole.run/card/<slug>)
```

## Share image

`https://weephole.run/card/<slug>/share.png` is a 1600 x 900 image of the card: the Weephole score and word, the parts,
what holds it back, and the scan date.

## X

Tag the Weephole bot on X with a project link and it replies with the scores. Pasting an X post that names a repository,
a site or a contract on weephole.run reads that project.

# Break-it pass before the planned launch, and the security@ pass-through
## 2026-12-09 to 2026-12-10 · cloud builder session

Nothing went live. The live database was not touched. No DNS record, payment
or email account changed. Three production settings were added on the owner's
yes (an alert address, a hashing secret and a mail-reading key; the owner
typed the two secret values himself). No legal date moved. Every new public
sentence is a draft for the owner's on-screen read.

## Owner decisions recorded

- D-039: seven launch picks approved ("Proceed"), including the busy-site
  refusal joining the review copy and the delete-button test.
- D-040: mail to security@ reaches the owner through a small pass-through
  (the mail provider's "received" event, the message fetched again with the
  site's own key, forwarded only when addressed to security@). The owner left
  the route to the builder ("you decide").
- D-041: the owner approved all text added on December 9.
- D-042: the break-it fixes below.

## Break-it pass (D-042), branch `builder/outside-ai-dec8`, merged into the review copy

Three blind reviewers read the review copy: security and abuse, wording
against behaviour, odd files and failures.

| Kind | Count |
|---|---|
| Findings raised | 26 |
| Fixed in code, no wording change | 17 |
| Wording corrections drafted for the owner | 4 |
| New draft messages for the owner | 3 |
| Launch-day checks added | 4 |
| Left as low risk, not changed | 2 |
| Tests passing on the review copy | 1,859 |

The most serious: the site-wide daily scan cap counted upload addresses that
were never used, so a few visitors could switch off free scans for everyone
for a day. It now counts only scans that started, and one internet address
may start at most 100 scans a day (a setting).

Also fixed: a brief database outage read as "report not found"; an untagged
file showed group scores under "No score"; non-English letters were lost in
the report PDF; small unreadable files were sent to the big-document screen;
stop-email records shared a key space with request counts; email limits
treated +tags and Gmail dots as different inboxes; the mail provider's error
text could reach logs; the hourly deletion handled one batch an hour; and the
security@ pass-through gained per-caller and daily limits.

## Measurements

- Scan time, from the practice database: 34 finished scans of 1 to 25 pages,
  median 3.9 s, 90th percentile 6.2 s, slowest 32.7 s, all under 60 s.
- Delete button: tested on the practice database; the link then showed
  not-found and the row and stored file were gone.

## Next

A one-file pack for three outside AI reviewers, their findings fixed, then
the launch steps, each on the owner's yes.

# Break-it pass 11: the website's server routes (December 11, 2026)

Build 35d02d6 (decision D-051) on the review and launch-candidate branches.
Not merged, not live.

| # | Severity | Found | Fixed |
|---|---|---|---|
| 1 | Medium | One long document's link token could be replayed to the scan route about 1,440 times a day, each time downloading the whole stored file again | The first sizing is recorded on the row; a replay is answered from it with no download |
| 2 | Low | The "one updates email per address in 30 days" rule could be raced by sending several requests at once | Record first, count again, go ahead only if alone; runs only after the report email passes |
| 3 | Low | Per-address limits used the full IPv6 address, so one home or cloud block could use a new address per request | IPv6 grouped by its first 64 bits |
| 4 | Minor | Status route answered for an expired row not yet deleted; repair download read the database before checking the token shape; scheduled-job secret compared in variable time | All three fixed |

Also, a separate reviewer read the launch-day runbook against the code and
found 13 problems (7 that would have broken or misled on the day). All were
corrected in the runbook.

Tests: 2,004 passed, 24 skipped.

# Second break-it pass on the launch build (Dec 10, evening)

Four read-only reviewers attacked the launch build (uploads and limits, email,
reports, and wording against behaviour). 29 findings were reported; none was
a launch blocker. Decision record: D-044.

## Fixed in code (tests added or updated; full suite 1,893 tests, 21 skipped)

- The "delete this report" box now appears in every state of a report page,
  not only on a finished report.
- A database outage no longer titles the report tab "Page not found".
- The report PDF is served only for a finished scan; a failed "mark complete"
  update now marks the scan failed instead of leaving it half-finished.
- A review-only route answers 404 to every method on the public build.
- More invisible and direction-changing characters are removed from file
  names, and names are direction-isolated on the page.
- Site-wide refusals (daily cap, busy site) no longer use up a visitor's own
  scan allowance.
- The daily cap and the busy limit are checked again when a scan starts, so
  upload slots collected earlier cannot start past either.
- File sizes just over the limit are rounded up in the refusal message.
- The page-count step refuses to parse a crafted file made of millions of
  tiny objects (measured: about 1.7 GB of memory for one 48 MB file), and runs
  in a separate thread with a time limit.
- Email limits are counted again after each send is logged, so simultaneous
  requests can no longer exceed the per-inbox limit (measured before: 8 of 8
  sent against a limit of 3).
- Earlier emails are counted by inbox (plus-tags, dots), not by spelling, on
  the background-scan path too.

## Wording drafted for the owner's review (8 sentences)

The report link can also delete the report; delete-result headings follow
the outcome; Privacy sentences on the human test, the security mailbox
pass-through and which hosts keep visitor addresses; the Terms definition of
"Customer"; a banned word removed; one accessibility known issue added.

## Left for the owner's decision

Report-email site cap can be used up by many addresses; deleting reports
frees room under the daily scan cap; two result pages can be opened directly
with a success message; IPv6 reachability to be confirmed; one inbound-mail
case to test on launch day.

No live data was touched. The production site was not changed by this pass.

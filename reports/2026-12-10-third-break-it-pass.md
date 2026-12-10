# Third break-it pass on the launch build (Dec 10, afternoon)

Two read-only reviewers attacked the launch build: one for uploads, scans and
email, one for the report page and the public site. 16 findings were reported,
each with a test that failed before the fix. 15 were fixed; one (a heading's
wording) waits for the owner. Decision record: D-045. The automated
accessibility gates (axe-core WCAG 2.0 to 2.2 A and AA rules, reflow at 320 px,
visible focus, forced colours) passed on the same build.

## Fixed in code (full suite 1,905 tests, 21 skipped)

- The background-scan route now checks the site-wide daily scan cap after it
  claims a scan, as the ordinary route already did. An upload slot made 24 to
  72 hours earlier is no longer taken off the day's count, and a slot past its
  expiry cannot be started.
- A few kilobytes of compressed object stream could make the PDF reader build
  millions of objects (measured: about 50,000 bytes of memory per byte
  uploaded; a 20 KB file used close to 1 GB). Object streams and
  cross-reference streams are now unpacked with a size budget and counted
  before any parse, so neither the site nor the scanning service opens such a
  file. Ordinary stream bytes are no longer counted, because counting them
  made large honest PDFs look like attacks (0.06 to 0.15 per byte); real files
  measured stay far under the limit.
- Background-scan emails are counted again after each send is logged, so
  simultaneous requests cannot pass the per-inbox limit (measured before: 6 of
  6 sent against a limit of 3).
- No report email for a damaged-file decline, joining the "not a PDF" and
  "could not be opened as a PDF" declines (no report email for files that are
  not working PDFs).
- An address written with a trailing dot after the domain counts as the same
  inbox, for limits and for stop-email records.
- "The scanning service could not be reached" is shown only for a real
  connection failure, not a wait that ran out or an error of our own.
- File names: full-width characters are normalised, so a disguised web
  address is removed; more domain endings and spaced dots are caught.
- A page-count decline no longer carries the "cannot read reliably" line.
- The downloadable report names the validator profile, as the FAQ promises.
- Singular and plural agree in review counts.
- The site has its own error pages, with a language set for screen readers
  and a link home (wording waits for the owner).
- The report-PDF link of a scan still running says it is not ready yet,
  instead of "no longer available".
- Built report PDFs are kept in memory at most an hour and dropped when a
  report is deleted.
- The summary file for AI tools lists the refunds page only while paid repair
  is open.

## Left for the owner or for after launch

- The heading over the full list of checks says every check was run, while
  some items were not checked; new wording needed.
- A refusal at the 100-a-day limit still uses one of the visitor's 10-minute
  turns.

## Data note

One anonymous test upload of a one-page test PDF was made on the practice
database to retake report pictures. Nothing was created in the live database.
No document contents are in this report.

# Break-it pass 12 and package updates (December 11, 2026)

Builds f43dea3 (D-052) and 9b958f2 (D-053) on the review and
launch-candidate branches. Not merged, not live.

## Package updates (D-052)

The site's production packages had published advisories. Updated without
adding any package: Next.js 16.3.0 to 16.4.6, fast-xml-parser to 5.12.1,
sharp to 0.35.6, source-map-js to 1.3.0. Production audit: 0 advisories.
Build clean; the preview copy serves on the new version.

## Launch-day load (D-053)

Question: what happens if 50 to 200 visitors arrive in an hour. Answer: the
build handles it. Two problems fixed:

| # | Found | Fixed |
|---|---|---|
| 1 | When the scanning service's waiting line was full, the visitor was told "a problem on our side" | The existing "several documents are being scanned" sentence is shown |
| 2 | The scanning service kept working on scans whose visitor had already been told it failed | It skips a scan whose caller has gone, and its time limit counts from arrival |

Four things to watch on the first day: memory on the web host when several
large files run together, large documents refused while three scans run,
email volume against the email plan, and storage download volume.

Tests: 2,009 passed, 24 skipped.

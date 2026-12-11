# Break-it pass 13: emails and the report PDF (December 11, 2026)

Build a9cf9e2 (decision D-055). Not merged, not live.

| # | Severity | Found | Fixed |
|---|---|---|---|
| 1 | Must | The background-scan email could be sent with a development link when the site address was not configured | It is not sent in that case |
| 2 | Must | In production, report links could use the hosting platform's address if the real address setting was missing | Production never emails a platform address |
| 3 | Should | Report email HTML had no language set | Whole document with English set |
| 4 | Should | The updates sign-up call to the mailing service omitted a field the service requires | Always sent, defaulting to the home page |
| 5 | Should | The forwarded copy of security mail carried the site's reply address | No reply address on owner-only mail |
| 6 | Should | Report PDF heading became question marks for file names in non-Latin scripts | Falls back to a neutral file name |
| 7 | Should | Report email link words are the raw addresses | Proposed to the owner; not yet changed |
| 8 | Nit | Small style points in the PDF title | Left |

Checked and sound: no token or file name in subject lines, logs, owner alerts
or mailing-list attributes; plain-text part on every email; postal address,
non-affiliation line and stop link in the report email; no banned claims;
contrast; the PDF is tagged with language, title, headings, a real table and
the validator name and version, and its numbers match the web report.

Tests: 2,018 passed, 26 skipped.

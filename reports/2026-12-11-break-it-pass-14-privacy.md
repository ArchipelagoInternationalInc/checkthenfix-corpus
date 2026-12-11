# Break-it pass 14: stored data against the Privacy page (December 11, 2026)

Decision D-056. Not merged, not live.

Every store of personal or document data (database rows and their linked
records, stored files including the sample copy, the email log, request
counts, stop-email records, the report PDF cache, the mailing list, the
human check, the scanning service) was compared with Privacy, the FAQ, the
page for AI tools and the delete box. All matched except:

| # | Severity | Found | Action |
|---|---|---|---|
| 1 | Should | A report deleted while its file was still uploading could leave the file stored for up to 72 hours | Files with no record are now removed after 3 hours |
| 2 | Should | Privacy does not say how long emails people send us are kept | Sentence proposed to the owner |
| 3 | Should | The launch checklist said a hashing key was missing on the live site | Rechecked by name: it is set; checklist corrected |
| 4 | Nit | Two small points (a one-hour in-memory copy that nobody can reach; an unnamed mailbox provider) | Noted |

Tests: 2,019 passed.

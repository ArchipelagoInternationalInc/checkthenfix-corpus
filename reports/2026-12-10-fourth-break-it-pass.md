# Fourth break-it pass on the launch build (December 10, 2026)

Build read: a9bdbcf. Fixes landed in 979c8b4 (decision D-046), on the review and
launch-candidate branches. Not merged, not live.

Two reviewers: retention, deletion and stored files; security headers, request
handling, limits and email. Each finding was shown with a test that failed
before the fix and passes after it.

| # | Severity | Finding | Fixed |
|---|---|---|---|
| 1 | Medium | A visitor past the 100-a-day scan limit used a 10-minute turn on each refused try, and was then told "try again in 10 minutes" when the real wait was hours | Yes: the daily limit is read first without counting |
| 2 | Medium | An email domain in full-width letters, or with an invisible soft hyphen or zero-width space, counted as a separate inbox for the per-inbox limit and the stop list | Yes: domains are converted (IDNA) before counting |
| 3 | Low to medium | The engine wait (280 s) plus work before it could pass the route's 300 s limit, leaving a scan never marked failed and a promised email unsent | Yes: wait measured from the request start, ends 15 s early; default 255 s |
| 4 | Medium-low | The hourly purge ran three side sweeps first with no time limit; a stuck one could stop expired documents being deleted | Yes: documents first; side sweeps limited to 60 s each |
| 5 | Low | A crash on the scanning service could leave a work folder behind | Yes: removed at start-up (next engine deploy) |

Also changed: the report heading over the list of checks now says "Every check
in this report" (was "Every check we ran"), because the list includes items not
checked. Wording awaits the owner's approval.

Checked and sound: security headers on every path, visitor address not
spoofable, no error details leaked, no open redirects, no visitor text in
emails, engine address fixed by settings, row-level security on every table,
private file storage, token strength, logs hold counts only, stated keeping
times match the code.

Tests: 1,919 passed, 21 skipped. Typecheck, lint and the claims check clean.

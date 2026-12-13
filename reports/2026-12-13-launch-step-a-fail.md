# Launch day, Dec 13: step A (launch build check) FAIL

Studio Mac. Read-only checks of the launch build. Paid fixing stayed off.
Nothing was deployed, no live database was touched, no settings changed.

## What ran

| Check | Result |
|---|---|
| Launch candidate commit | 4f57b71, as expected |
| `npm ci` | PASS |
| `npm run test` | FAIL: 6 failed, 2031 passed, 10 skipped (2047) |
| Lint, typecheck (verify.sh lines 2 and 3) | PASS |
| Build | not run (stopped at first failure) |

## The six failures

All in the paid-fixing engine's Python code: the image rule (3 tests), the
in-place engine integration (2) and the inventory integration (1). The engine
crashed or declined over an embedded font where the tests expected another answer.

Likely cause, not confirmed: this machine's Python 3.9.6 has no `fontTools`
module, which the engine's font handling imports. Not installed and not
worked around: the runbook says stop and ask the owner.

## verify.sh (from the session-end guard)

PASS: 1 identity, 2 lint, 3 types, 6 no made-up scores, 7 delete guard,
10 Stripe in test, 12 loop installed, 17 upload bucket limits.

FAIL: 4 tests (above); 5 canonical document score 50, expected 42 (may share
the same cause, not confirmed); 8, 9, 11 and 16, which the runbook expects to fail
while the site is a private preview; 15 support mail not routed to Resend
(a DNS question for the owner).

## Decision

Stopped. Steps B (migration check) and C (move the live checking machine)
were not started. The owner decides between installing `fontTools` on the
Studio Mac and rerunning, or sending the failure to the builder first.

## Rerun, same day: still FAIL, earlier guess was wrong

With the owner's yes, the three libraries the engine's server build installs
(pikepdf, pillow, fonttools) were installed for this project on the Studio Mac,
and step A was rerun from the start. Same 6 failures.

The missing library was not the cause. The engine's font step refuses any
non-embedded font that is not Type1 or TrueType. The test document's
unembedded font is a CID font, so the engine declines the document before it
reaches the image rule these tests check. This is code behaviour and would be
the same on the server. Decision left to the owner and builder.

# Overnight break-it passes 6 to 9 (December 10 to 11, 2026)

Builds 64b860a, cddd768, c25000c (decisions D-048, D-049) on the review and
launch-candidate branches. Not merged, not live.

| Pass | Area | Found | Fixed |
|---|---|---|---|
| 6 | Every number and verdict a visitor sees | 5 | 4; 1 for the owner (homepage sample shows a score for an untagged file) |
| 7 | Every public promise against the code at launch | 2 false, 4 smaller | All; 2 need wording approval |
| 8 | The outside-AI review file against the code | 7 wrong statements, 0 secrets | All corrected |
| 9 | Real-browser look, phone and desktop | 3 layout faults | All; checked in the browser |

Pass 6: form-field failures were counted under the links check; two title
settings fell into a catch-all and failed twice; a self-contradicting validator
report could pass as clean; the real-text item passed when no text could be
read. Pass 7: the daily scan limit the Terms incorporate was not stated on the
FAQ; the delete box did not name the mailing-list exception Privacy states; the
updates box showed when the list was not set up; repair appeared in the sitemap
and search data while off.

Also: a Sunday runbook was written; every setting production lacks has a safe
default; the main branch can move straight to the launch build. Open for the
owner: whether the live database has three newer table updates (an earlier
read was not permitted), and wording approvals.

Tests: 1,973 passed, 24 skipped. Accessibility gates pass (64b860a).

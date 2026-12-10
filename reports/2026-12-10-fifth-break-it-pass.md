# Fifth break-it pass and report-page accessibility gates (December 10, 2026)

Build: ee1caff and b90202e (decision D-047), on the review and launch-candidate
branches. Not merged, not live.

One reviewer read the browser side: upload box, progress screen, big-document
screen, report page forms.

| # | Severity | Finding | Fixed |
|---|---|---|---|
| 1 | Medium | After a sleep over 7 minutes, a finished scan showed "taking longer than expected" | Yes |
| 2 | Low-medium | An outage or limit answer on the status check ended the progress screen in about 6 seconds, blaming the visitor's connection | Yes |
| 3 | Medium | Sending an email disabled the focused control, so keyboard focus was lost | Yes |
| 4 | Low-medium | Two error messages were not tied to their fields for screen readers | Yes |
| 5 | Low | A refused send on the big-document screen advised a reload that would lose the upload | Yes (new wording awaits owner approval) |
| 6 | Low-medium | A page restored by the browser's back-forward cache showed a frozen progress list | Yes |

Accessibility gates (axe-core WCAG A/AA, 320 px reflow, focus, forced colours)
now also run on the report page in 8 states with sample data. CI run on
b90202e: all jobs passed. A first run failed on report-page footer contrast in
forced colours; the cause was the gate measuring text positions before resizing
its window, fixed in the gate script.

Tests: 1,944 passed, 21 skipped. Typecheck and claims check clean.

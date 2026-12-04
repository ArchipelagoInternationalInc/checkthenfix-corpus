# AI batch access built and reviewed (off); accessibility checks on every public page
## 2026-12-04 · cloud builder session

Nothing went live. No database outside a throwaway local Postgres was
touched. No setting, payment or email account changed. Every new public
sentence is a draft for the owner's on-screen read; no legal date moved.

## AI access for batches (branch `builder/ai-api-phase1`, draft PR 29, head `b7096e0`)

All of it sits behind switches that are off by default. While off, every new
address answers 404 before a key is read.

| Part | Switch | State |
|---|---|---|
| Batch notices to the customer's own address (signed), one zip of all reports | `API_WEBHOOKS_ENABLED` | Built, off |
| Batch results spreadsheet, one combined report PDF (tagged; cover plus every report) | same switch | Built, off |
| One email to the account owner when a batch finishes | `API_BATCH_EMAIL_ENABLED` | Built, off |
| Batches that run in steps (scan, export), with resume; repair refused | `API_PIPELINES_ENABLED` | Built, off |

Database files 0014 and 0015 exist as files only. They were tested on a
local throwaway Postgres 16 together with 0001–0013 and re-applied; the SQL
tests passed (63 checks for 0015, 67 for 0014, 101 for the queue). Applying
them anywhere needs the owner's yes.

Tests: 2,381 pass, 22 skipped. The combined PDF passed the PDF/UA check in CI.

## Independent security review of that branch

No blocker. No way found for one account to reach another's files, and keys
are stored only as a scramble. Five should-fix and four minor items were
found, and all nine are fixed with a test each:

1. A per-key limit on requests per minute; start calls check a bounded number of uploads.
2. The queue now serves accounts in turn; visitors stay first.
3. Counting a file's pages runs in a separate process with a time limit.
4. The one-zip-at-a-time rule is now held in the database (a race was demonstrated, then fixed), with a daily count; the combined PDF got the same treatment.
5. Notice addresses that keep failing are switched off; waiting notices are capped per account.
6. Database errors are logged as codes only.
7. Upload addresses are honoured for 15 minutes.
8. Rows owned by a signed-in user cannot carry batch fields.
9. The batch queue can never take every scanning slot from visitors.

## Accessibility (branch `builder/a11y-statement-dec4`, draft PR 33)

A new CI job checks 10 public pages (every page that renders without a report)
in Chrome, at 1280 and 320 pixels wide, in normal colours and in emulated
forced colours (dark and light).

| Check | Result |
|---|---|
| axe-core, WCAG 2.0/2.1/2.2 A and AA | 60/60 |
| No sideways scroll at 320 px (400% zoom equivalent) | 30/30 |
| Visible focus on every Tab stop | 60/60 (1,032 stops) |
| Buttons visible in forced colours | 40/40 |
| Text contrast on the pixels in forced colours | 40/40 (2,076 pieces of text) |
| Script errors | 60/60 |

Two real problems were found and fixed: a button with no outline in forced
colours, and focus rings at about 2:1 on light footers. Words drawn inside
the home page's decorative pictures are faint in forced colours; the draft
statement lists this as a known issue. Report pages, screen readers, Safari,
Firefox and real phones remain untested, and the draft says so.

## Other drafts (owner's read pending)

- Draft PR 32: six places where two pages stated the same fact differently now share one wording.
- Draft PR 31: two statement sentences that describe the home page entrance motion.
- A security questionnaire answer sheet for buyers (private, not published).
- A research list of organisations where clerks gather (organisation channels only; no contact made).

## Open

- Joining PRs 31, 32 and 33 into the test copy needs the owner's yes.
- Database files 0012–0015 are not applied anywhere.
- The AI access stays off until January, as planned.

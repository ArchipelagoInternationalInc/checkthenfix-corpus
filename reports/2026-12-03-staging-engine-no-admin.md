# Test engine now runs without administrator power; four file checks pass
## 2026-12-03 · Studio Mac session

The misuse fixes approved on Dec 2 include one change to the scanning engine:
it now runs as an ordinary user, not as administrator, so a booby-trapped PDF
has less it can reach. This session updated the **test** engine only. The
live engine and the live database were not touched.

## What was done

| Step | Result |
|---|---|
| Commit deployed | `28cad68` (tip of `builder/formal-wording`, Dec 2). The engine's build file switches to an ordinary user before it starts |
| Environment | Test (`staging`), checked twice before deploying; named on the deploy command too |
| Deploy | Finished 02:02 UTC Dec 3 (9:02 PM ET Dec 2). Build succeeded, deployment online |
| Engine health | OK. Validator veraPDF 1.30.2, pinned 1.30 |
| Engine address | Read from the secrets store by name, never printed; it matches the test environment |

## The four file checks (on the preview site)

| File | Expected | Result |
|---|---|---|
| 01-simple-text (a short page of real text) | Scan finishes, report with a score | **PASS.** Score 50 |
| 06-password-open (a password-protected file) | Page says the file is password-protected | **PASS.** Says so and how to remove it; nothing scored |
| 08-scanned-image-only (a page that is only a picture) | Report says the pages are images | **PASS.** "Real text" reads No; finding says the pages are images. Score 44 |
| Copy of 01 named with a phone number and a web address | Heading and tab show a cleaned name | **PASS.** Shows "Your invoice is overdue call or visit.pdf": no number, no address |

veraPDF ran normally without administrator power: no hang and no "a problem
on our side".

Test files are the rebuilt Nov 19 break-it set (made-up words only), as
committed in the app repository.

## Rows created

Four uploads, anonymous, on the preview site, which points at the practice
database. Nothing was charged. They delete themselves after the 72-hour window.

## Findings

1. **A passing storage outage on the practice project.** The first two upload
   tries failed with "The upload did not reach us": file storage refused the
   upload while the provider listed the project as healthy. A few minutes
   later it worked, without anything being changed. Those two tries created
   no report.
2. **The upload no longer offers "Scan it without email".** Choosing a file
   starts the scan; email is offered on the report. The test instructions
   should be updated to match.
3. The verification script is still red on items unrelated to this deploy
   (author identity, six failing tests, type errors, deployed-page checks,
   crawler and mail settings). Nothing was changed for them.

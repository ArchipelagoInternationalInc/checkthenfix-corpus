# Final launch checks, Dec 19: INTERIM

checkthenfix.com has been public since Dec 15. Checks run on 3330622. Paid
repair is off. Nothing on the live site was changed.

## Result so far

The check script without its final step: 15 of 15 lines PASS. Tests: 2057
passed, 0 failed, 4 skipped. Sample agenda: 50 to 100, 0% of pixels changed.

The final step, one anonymous test document through the live site, has NOT been
run. It waits for the owner's yes.

## Findings on the way

- The six paid-repair tests failing since November now pass. Correction to the
  Dec 13 report: the agendas' fonts were embedded all along. The engine looked
  for them in the wrong place.
- Five font tests compare a page before and after repair. A Mac draws the
  "before" page with Apple's fonts, so they fail there unless Liberation stands
  in for Helvetica, Times and Courier. For this run a settings file outside the
  repository did that. The tests and the code were not changed.
- Check 4 cannot read its own test count when the terminal adds color codes.
  Setting NO_COLOR=1 fixes it.
- Two copies of the check script running at once overwrite each other's logs
  and can report a false failure. It happened once today.
- One unrelated engine test (a caller that hangs up) failed in one full run
  and passed in every later one. Probably timing; not proved.

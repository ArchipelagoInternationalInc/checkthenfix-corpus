# Final launch checks, Dec 19

checkthenfix.com has been public since Dec 15. Checks run on 3330622, plus one
handoff note. Paid repair is off. Nothing on the live site was changed except
one test row (below).

**Final result: 17 of 17 PASS on the rerun (last section).** The first run was
16 of 17.

## First run: 16 of 17 PASS, check 13 FAIL

The final check ran once, on the owner's yes. Tests: 2057 passed, 0 failed, 4
skipped. Sample agenda measured locally: 50 to 100, 0% of pixels changed.

**Check 13 (one document through the live site) failed because the script is
out of date, not because the site broke.** The site took the upload, checked it
and published the report page. The sample has no accessibility tags, and since
Dec 8 the site shows "No score" for such a file. The script still waits for a
number, so it timed out.

**One anonymous test row was created** in the live database. Nothing was
charged. The owner deleted it minutes later with the report's own delete
button, and the old link now answers 404, page not found. The site says copies
in database backups, which never include the file, go within 7 days.

**Next:** the builder updates the check to expect the "No score" answer. The
final check is not rerun before that.

## Rerun on 7210568, same day

The builder updated the check scripts and tests. Nothing on the site changed.

- All checks short of the final one: 15 of 15 PASS. Tests: 2062 passed, 0
  failed, 4 skipped. Sample agenda: 50 to 100, 0% of pixels changed.
- The font tests now set up their own fonts, so no outside settings file is
  needed.
- Still open: the automatic session-end run is not told where the Liberation
  fonts are, so one repair test fails there. It passes when the folder is set.

### Final result: 17 of 17 PASS

The final check was rerun once, on the owner's yes. Check 13 passed: the live
site took the untagged sample, checked it and showed "No score", as it should.

**One more anonymous test row was created** in the live database. Nothing was
charged. The owner deleted it with the report's own delete button, and the old
link now answers 404, page not found. That makes two test rows today, one per
final run, both deleted.

Paid repair is still off.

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

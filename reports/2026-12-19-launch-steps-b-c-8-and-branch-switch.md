# Launch steps A rerun, B, C and 8 (Dec 13), and a branch switch (Dec 19)

Studio Mac. Follows `2026-12-13-launch-step-a-fail.md`. Paid fixing was not
turned on by any of this work.

## Dec 13

| Step | Result |
|---|---|
| A, rerun on 4f57b71 | PASS against the builder's accepted list. 6 of 2047 tests failed, all in the three accepted paid-repair files. Lint, types and build passed |
| A, verify.sh (run by the owner) | 9 lines PASS, including check 15. 4, 9, 11 and 16 FAIL; 5 and 8 CANNOT-RUN (veraPDF path not set in that shell). All six are on the accepted list |
| B, migrations 0009 to 0011 | PASS as reported by the owner. Done by the builder, not run from this machine |
| C, live checking machine | PASS. Moved from Amsterdam to US East, 1 copy, rebuilt without cache from 4f57b71. Health OK twice, veraPDF 1.30.2 |
| 8, rebuild from main | PASS. Built from 4f57b71. The queued CPU limit had not been applied by the automatic rebuild |
| C, limits | PASS. CPU limit 8 to 4 vCPU, deployed on the owner's yes. Memory stayed at 8 GB. Health OK twice afterwards |

## Finding

A limit changed in the hosting dashboard stays queued until it is deployed. An
automatic rebuild from `main` does not pick it up. It was held until `main`
was the launch build, because deploying it can build from the newest commit on
the connected branch.

## Dec 19

The owner asked for the local checkout to be switched to `main`. Done. No code
changed and nothing was deployed. A leftover record of a deleted temporary
worktree was cleared, and a test-generated scores file was reset (an identical
copy is stashed). Local `main` is 481 commits behind GitHub and was not
updated; that is the owner's call.

## Still open

- The 6 paid-repair tests: to be fixed before paid repair opens.

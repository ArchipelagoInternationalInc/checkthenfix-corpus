# Break-it pass 10: the scanning service (December 11, 2026)

Build e378f1f (decision D-050) on the review and launch-candidate branches.
Not merged, not live. The scanning service changes take effect only when its
image is rebuilt and redeployed on launch day.

| # | Severity | Found | Fixed |
|---|---|---|---|
| 1 | High | A 2.6 KB file of nested form objects kept the PDF reader busy for minutes and froze the whole service | Reader runs in a separate thread, stopped past 10 s per step or 120 s per file; the file is declined as unreadable |
| 2 | High | The health page and every scan started a new Java process to ask the validator's version | Asked once at start-up and reused |
| 3 | Medium | PDF reader warnings could print words from a document into logs | Warnings switched off |
| 4 | Medium | The scan endpoint accepted any storage path | Only the two path shapes the site creates are accepted |
| 5 | Low | The repair endpoint (off at launch) had no shared slot or time limit | Shares the scan slots and 240 s limit |
| 6 | Low | The validator installer was not hash-checked during the image build | Build refuses an installer whose SHA-256 differs |

On the 2.6 KB test file the service now declines in about 3 seconds (with a
3-second test limit) and keeps answering other requests throughout.

Tests: 1,984 passed, 24 skipped.

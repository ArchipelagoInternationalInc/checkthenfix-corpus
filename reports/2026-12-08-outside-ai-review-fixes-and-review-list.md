# Outside AI review follow-ups, owner's review list cleaned up
## 2026-12-08 to 2026-12-09 · cloud builder session

Nothing went live. The live database was not touched. No live setting, DNS
record, payment or email account changed. Every new public sentence is a
draft for the owner's on-screen read; no legal date moved.

## Outside AI reviews (Gemini, Perplexity, ChatGPT), branch `builder/outside-ai-dec8`, draft PR 35

Gemini and Perplexity reviewed from a written pack; ChatGPT opened the private
test site in a real browser. Their findings were merged into one list and each
checked against the code.

| Kind | Count or state |
|---|---|
| Already fixed or not a problem (checked) | 10 |
| Wording and behaviour fixes made, needing no decision | about 15 |
| Owner decisions taken (his words: "you decide", then "Proceed") | 8 |
| Launch-day steps added | OAI-01 to OAI-08 |
| API findings parked for January | about 20 |

Fixed, among others: a paused, reloaded home page showed the sample report as
0/100 (now its real numbers); printing with motion on hid sections; the pause
button sat at the end of the page on phones; untagged PDFs now show "No
score" instead of a number; a "Delete this report now" button (not yet run
against a real database); a separate security address for security reports
and mistaken uploads; at most 10 report emails a day from one internet
address (uses the existing shared request counts, no database change).

Parked for a database change (owner's yes): a cap on scans running at once
per visitor, because the documents table does not record who started a scan.

## Owner's review list

Nine items the owner approved in his own words on Dec 7 and Dec 8 were taken
off the list and recorded (DECISIONS.md D-037). Approved items now fold away
at the end of the page. Two questions from his notes stay open: the customer
indemnity, and how to stop reports being passed off as someone else's work.

## Checks

Tests: 1,793 pass, 21 skipped. CI (gates, site-gates, archive screenshots,
report PDF/UA) green on every pushed commit checked.

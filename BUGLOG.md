# Bug log

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | The 11 PM booking slot was missing on Saturday. | `src/slots.js`: Slot generation ignored the venue's late closing schedule. | Applied the late closing time on eligible weekdays. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |
| 2 | C3 | The 5 PM slot displayed the off-peak price instead of the peak price. | `src/pricing.js`: The condition `hour > 17` excluded 5 PM from peak pricing. | Changed the condition to `hour >= 17`. | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C5 | Valid Indian mobile numbers with the +91 country code were rejected. | `src/phone.js`: `normalisePhone()` did not normalise country codes and other supported formats. | Normalised mobile numbers before validating and storing 10 digits. | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" |

## Test results

| Stage | Total | Passed | Failed |
| --- | --- | --- | --- |
| Before fixes | 39 | 22 | 17 |
| After C2 | 39 | 23 | 16 |
| After C3 | 39 | 24 | 15 |
| After C5 | 39 | 25 | 14 |

Three test failures were resolved. The remaining 14 failures were not addressed in these changes.

## Screenshot evidence

Before and after screenshots for C2, C3 and C5 are available in the `screenshots/` directory.

## The migration I added

No database migration was added as part of these three bug fixes. A database-level constraint is important because simultaneous requests can bypass a JavaScript-only availability check.

## Replay results

- Self-check day 2026-11-28: 101 responses differed from expected results. Fingerprint: `98fc236010`.
- Proof day 2026-12-05: `fingerprint 97e57d07c7`.

The remaining response mismatches were not addressed as part of the C2, C3 and C5 fixes.
## One thing I learned

I learned how to reproduce customer-reported bugs, identify their root causes and make targeted code changes. I also learned how automated testing and separate Git commits help verify fixes and track development progress.
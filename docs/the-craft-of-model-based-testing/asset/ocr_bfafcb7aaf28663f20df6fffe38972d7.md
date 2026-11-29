# Table 16.7 Test Suite Summary

| Feature | Value |
|---|---|
| Conformiq Test Specification | |
| Project | Insurance Premium Calculation |
| Generation Date | 7.3.2016 8:26 |
| Number of Tests Exported | 7 |
| Conformiq Options | |
| Automatic test case naming | True |
| Lookahead depth | 1 |
| OSI methodology support | False |
| Only finalized runs | Disabled |
| Coverage Summary | |
| Activity diagrams | 100% (55/55) |
| Decision | 100% (16/16) |
| Overall coverage | 100% (71/71) |

# Table 16.8 Condensed Version of the Seven Test Cases in Table 16.1

| Test Case | Age | Claims | goodStudent | nonDrinker | Result |
|---|---|---|---|---|---|
| 1 | 0 | — | — | — | Not eligible for insurance |
| 2 | 20 | >10 | — | — | Not eligible for insurance |
| 3 | 44 | >10 | — | — | Not eligible for insurance |
| 4 | 77 | 1–3 | False | True | Premium is $385 |
| 5 | 77 | 1–3 | True | False | Premium is $410 |
| 6 | 77 | 0 | True | True | Premium is $235 |
| 7 | 77 | 4–10 | True | False | Premium is $535 |

Tables 16.11 and 16.12 contain the 64 (reformatted) test cases from all the combinations of input data option. The test case order has been reorganized into a more discernable way in Table 16.12. These 64 test cases constitute Worst Case Normal equivalence class testing [Jørgensen 2014].
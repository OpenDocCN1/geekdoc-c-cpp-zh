Table 7.14 Decision Table for the NextDate Function

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| c1: month in | M1 | M1 | M1 | M1 | M1 | M2 | M2 | M2 | M2 | M2 |
| c2: day in | D1 | D2 | D3 | D4 | D5 | D1 | D2 | D3 | D4 | D5 |
| c3: year in | - | - | - | - | - | - | - | - | - | - |
| **actions** | | | | | | | | | | |
| a1: impossible | | | | | X | | | | | |
| a2: increment day | X | X | X | | | X | X | X | X | X |
| a3: reset day | | | | X | | | | | | X |
| a4: increment month | | | | X | | | | | | X |
| a5: reset month | | | | | | | | | | |
| a6: increment year | | | | | | | | | | |

| | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| c1: month in | M3 | M3 | M3 | M3 | M3 | M4 | M4 | M4 | M4 | M4 | M4 | M4 |
| c2: day in | D1 | D2 | D3 | D4 | D5 | D1 | D2 | D2 | D3 | D3 | D4 | D5 |
| c3: year in | - | - | - | - | - | - | Y1 | Y2 | Y1 | Y2 | - | - |
| **actions** | | | | | | | | | | | | |
| a1: impossible | | | | | | | | | | X | X | X |
| a2: increment day | X | X | X | X | | X | X | | | | | |
| a3: reset day | | | | | X | | | X | X | | | |
| a4: increment month | | | | | | | | X | X | | | |
| a5: reset month | | | | | X | | | | | | | |
| a6: increment year | | | | | X | | | | | | | |

D1, D2, and D3 for 30-day months. These can be combined similarly for day classes D1, D2, D3, and D4 in the 31-day month rules, and D4 and D5 for February. The result is in Table 7.15. The corresponding test cases are shown in Table 7.16.

# 7.4 Test Cases for the Commission Problem

The commission problem is not well served by a decision table analysis. This is not surprising because very little decisional logic is used in the problem. Because the variables in the equivalence classes are truly independent, no impossible rules will occur in a decision table in which conditions correspond to the equivalence classes. Thus, we will have the same test cases as we did for equivalence class testing.

# 7.5 Guidelines and Observations

As with the other testing techniques, decision table-based testing works well for some applications (such as NextDate) and is not worth the trouble for others (such as the Commission Problem). Not surprisingly, the situations in which it
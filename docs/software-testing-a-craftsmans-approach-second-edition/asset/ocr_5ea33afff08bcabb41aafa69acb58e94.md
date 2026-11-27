# 6.3.1 Equivalence Class Test Cases

These classes yield the following weak equivalence class test cases. As before, the inputs are mechanically selected from the approximate middle of the corresponding class:

| Case ID | Month | Day | Year | Expected Output |
|---|---|---|---|---|
| WN1 | 6 | 14 | 2000 | 6/15/2000 |
| WN2 | 7 | 29 | 1996 | 7/30/1996 |
| WN3 | 2 | 30 | 2002 | 2/31/2002 (impossible date) |
| WN4 | 6 | 31 | 2000 | 7/1/2000 (impossible input date) |

Mechanical selection of input values makes no consideration of our domain knowledge, thus the two impossible dates. This will always be a problem with "automatic" test case generation, because all of our domain knowledge is not captured in the choice of equivalence classes. The strong normal equivalence class test cases for the revised classes are:

| Case ID | Month | Day | Year | Expected Output |
|---|---|---|---|---|
| SN1 | 6 | 14 | 2000 | 6/15/2000 |
| SN2 | 6 | 14 | 1996 | 6/15/1996 |
| SN3 | 6 | 14 | 2002 | 6/15/2002 |
| SN4 | 6 | 29 | 2000 | 6/30/2000 |
| SN5 | 6 | 29 | 1996 | 6/30/1996 |
| SN6 | 6 | 29 | 2002 | 6/30/2002 |
| SN7 | 6 | 30 | 2000 | 6/31/2000 (impossible date) |
| SN8 | 6 | 30 | 1996 | 6/31/1996 (impossible date) |
| SN9 | 6 | 30 | 2002 | 6/31/2002 (impossible date) |
| SN10 | 6 | 31 | 2000 | 7/1/2000 (invalid input) |
| SN11 | 6 | 31 | 1996 | 7/1/1996 (invalid input) |
| SN12 | 6 | 31 | 2002 | 7/1/2002 (invalid input) |
| SN13 | 7 | 14 | 2000 | 7/15/2000 |
| SN14 | 7 | 14 | 1996 | 7/15/1996 |
| SN15 | 7 | 14 | 2002 | 7/15/2002 |
| SN16 | 7 | 29 | 2000 | 7/30/2000 |
| SN17 | 7 | 29 | 1996 | 7/30/1996 |
| SN18 | 7 | 29 | 2002 | 7/30/2002 |
| SN19 | 7 | 30 | 2000 | 7/31/2000 |
| SN20 | 7 | 30 | 1996 | 7/31/1996 |
| SN21 | 7 | 30 | 2002 | 7/31/2002 |
| SN22 | 7 | 31 | 2000 | 8/1/2000 |
| SN23 | 7 | 31 | 1996 | 8/1/1996 |
| SN24 | 7 | 31 | 2002 | 8/1/2002 |
| SN25 | 2 | 14 | 2000 | 2/15/2000 |
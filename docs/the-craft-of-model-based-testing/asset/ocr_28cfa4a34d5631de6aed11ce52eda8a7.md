# Table 8.3 Sample Execution Table for the Swim Lane EDPN shown in Figure 8.4

| Step | Comment | Lever Lane Marked? | Lever Lane Enabled | Wiper Lane Marked? | Wiper Lane Enabled | Dial Lane Marked? | Dial Lane Enabled |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | Initial marking | Off | — | — | — | 0 | Initialize |
| 1 | Lever move | p1, off | Off to Int | — | — | 0 | Initialize |
| 2 | Fire off to Int | Int, e/d-1 | — | — | — | 0 | Initialize |
| 3 | Fire initialize | Int, e/d-1 | — | — | 6 | 1, e/d-2 | — |
| 4 | Fire 6 | Int, e/d-1 | — | p6 | — | 1 | — |
| 5 | Event quiescent | Int, e/d-1 | — | p6 | — | 1 | — |
| 6 | Dial move | Int, e/d-1 | — | p6 | — | p3, 1 | 1 to 2 |
| 7 | Fire 1 to 2 | Int, e/d-1 | — | p6 | 12 | 2, e/d-3 | — |
| 8 | Fire 12 | Int, e/d-1 | — | p12 | — | 2 | — |
| 9 | Event quiescent | Int, e/d-1 | — | p12 | — | 2 | — |
| 10 | Dial move | Int, e/d-1 | — | p12 | — | p4, 2 | 2 to 1 |
| 11 | Fire 2 to 1 | Int, e/d-1 | — | p12 | 6 | 1, e/d-2 | — |
| 12 | Fire 6 | Int, e/d-1 | — | p6 | — | 1 | — |
| 13 | Event quiescent | Int, e/d-1 | — | p6 | — | 1 | — |
| 14 | Lever move | p2, Int, e/d-1 | Int to Off | p6 | — | 1 | — |
| 15 | Fire Int to off | Off, T | — | p6 | Off | 1 | — |
| 16 | Fire off | Off | — | p0 | — | 1 | — |
| 17 | Event quiescent | Off | — | p0 | — | 1 | — |
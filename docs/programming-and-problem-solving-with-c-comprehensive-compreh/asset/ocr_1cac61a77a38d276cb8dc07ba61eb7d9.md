![](bbox=[0.19, 0.08, 0.81, 0.52])

# FIGURE 13.9C and D

| item | first | last | middle | data[middle] | Termination of Loop |
|---|---|---|---|---|---|
| 106 | 0 | 10 | 5 | 103 | |
| | 6 | 10 | 8 | 200 | |
| | 6 | 7 | 6 | 106 | found = true |
| 400 | 0 | 10 | 5 | 103 | |
| | 6 | 10 | 8 | 200 | |
| | 9 | 10 | 9 | 300 | |
| | 10 | 10 | 10 | 400 | found = true |
| 406 | 0 | 10 | 5 | 103 | |
| | 6 | 10 | 8 | 200 | |
| | 9 | 10 | 9 | 300 | |
| | 10 | 10 | 10 | 400 | |
| | 11 | 10 | | | last < first found = false |

Notice in this table that whether we searched for 106, 400, or 406, the loop never executed more than four times. In fact, it never executes more than four times in a list of 11 components because the list is being cut in half each time
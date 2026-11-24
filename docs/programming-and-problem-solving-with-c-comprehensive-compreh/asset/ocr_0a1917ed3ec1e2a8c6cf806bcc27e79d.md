| | Group 1 | Group 2 | Group 3 | Group 4 |
|---|---|---|---|---|
| Class 1 | |||| / | / | |||| |||| / | |||| |
| Class 2 | |||| |||| | / | |||| | // |
| Class 3 | // | |||| |||| | |||| |||| |||| | /// |
| Class 4 | |||| | |||| /// | |||| |||| /// | // |

FIGURE 11.18 Vote-Counting Table

![](bbox=[0.15, 0.27, 0.85, 0.5])

FIGURE 11.19 Data Structures for Favorite Rock Group Program

```
# Main
# Level 0

Get group names
Set votes array to 0
Read level, group from voteFile
WHILE NOT EOF on voteFile
    Increment votes[level-1][group-1] by 1
    Read level, rockGroup from voteFile
Write report to reportFile
Write totals per group to reportFile
Write totals per level to reportFile
```
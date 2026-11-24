![](bbox=[0.05, 0.1, 0.85, 0.38])

```
Main                                      Level 0

Get group names
Set votes array to O
Read level, group from voteFile
WHILE NOT EOF on voteFile
   Increment votes[level-1][group-1] by 1
   Read level, rockGroup from voteFile
Write report to reportFile
Write totals per group to reportFile
Write totals per level to reportFile
```

```
Get RockGroup Names (Out: name)           Level 1

Print "Enter the names of the rock groups, one per line,
in the order they appear on the ballot."
FOR rockGroup going from O through NUM_ROCK_GROUPS - 1
   Read name[rockGroup]
```

(Note that each rock group's name is stored in the slot in the name array corresponding to its group's number (minus) 1). These names are useful when the totals are printed.

```
Set Votes to Zero (Out: votes)

FOR each level
   FOR each group
      Set votes[level][group] to O
```
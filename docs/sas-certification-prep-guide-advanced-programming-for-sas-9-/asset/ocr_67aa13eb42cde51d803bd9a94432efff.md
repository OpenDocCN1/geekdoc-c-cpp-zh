# Example

Suppose you want to delete the records for all frequent-flyer program members who have used up all of their frequent flyer miles or have spent more miles than they had in their accounts.

First, you create the temporary table Work.Frequentflyers2 by copying a subset of columns from the existing table Sasuser.Frequentflyers:

```
proc sql;
    create table work.frequentflyers2 as
    select ffd, milestraveled,
           pointsearned, pointsused
    from sasuser.frequentflyers;
```

The first 10 rows of Work.Frequentflyers2 are shown below.

| FFID | MilesTraveled | PointsEarned | PointsUsed |
|---|---|---|---|
| WD7152 | 30833 | 31333 | 0 |
| WD8472 | 25570 | 26070 | 0 |
| WD1576 | 56144 | 58644 | 27000 |
| WD3947 | 40922 | 45922 | 23000 |
| WD9347 | 4839 | 9839 | 0 |
| WD8375 | 30007 | 30507 | 25000 |
| WD7208 | 48943 | 49443 | 30000 |
| WD6061 | 60142 | 60642 | 40000 |
| WD0646 | 87044 | 89544 | 25000 |
| WD9829 | 1901 | 4401 | 0 |

Next, you write a PROC SQL step that deletes the specified rows:

```
proc sql;
    delete from work.frequentflyers2
    where pointsearned-pointsaused < 0;
```

A message in the SAS log tells you how many rows were deleted.

# Table 5.17 SAS Log

```
NOTE: 13 rows were deleted from WORK.FREQUENTFLYERS2
```

To delete all of the rows in the table, remove the WHERE clause from the DELETE statement.
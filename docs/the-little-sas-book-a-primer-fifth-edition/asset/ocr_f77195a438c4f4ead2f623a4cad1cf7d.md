```
```sas
PROC SORT DATA = ordered;
    BY AgeGroup Time;
* Keep the first observation in each age group;
DATA winners;
    SET ordered;
    BY AgeGroup;
    IF FIRST.AgeGroup = 1;
PROC PRINT DATA = winners;
    TITLE 'Winners in Each Age Group';
RUN;
```
```

The second part of this program produces a list of the top finishers in each age category. The ORDERED data set containing the new Place variable is sorted by AgeGroup and Time. In the DATA step, the SET statement reads the ORDERED data set. The BY statement in the DATA step generates the FIRST.AgeGroup and LAST.AgeGroup temporary variables. The subsetting IF statement, IF FIRST.AgeGroup = 1, keeps only the first observation in the BY group. Since the winners data set is sorted by AgeGroup and Time, the first observation in each BY group is the top finisher of that group.

Here are the results of the two PRINT procedures. The first page shows the data after sorting by Time and including the new variable Place. Notice that the _N_ temporary variable does not appear in the printout. The second page shows the results of the second part of the program—the winners for each age category and their overall place:

# Results of Walk

| Obs | Entry | AgeGroup | Time | Place |
|---:|---:|---|---:|---:|
| 1 | 3 | adult | 19.0 | 1 |
| 2 | 21 | adult | 21.6 | 2 |
| 3 | 11 | adult | 21.9 | 3 |
| 4 | 6 | adult | 25.8 | 4 |
| 5 | 13 | senior | 29.0 | 5 |
| 6 | 54 | youth | 35.5 | 6 |
| 7 | 32 | youth | 38.6 | 7 |
| 8 | 19 | youth | 39.6 | 8 |
| 9 | 38 | senior | 40.3 | 9 |
| 10 | 41 | adult | 43.0 | 10 |
| 11 | 25 | youth | 47.3 | 11 |
| 12 | 8 | senior | 54.3 | 12 |

# Winners in Each Age Group

| Obs | Entry | AgeGroup | Time | Place |
|---:|---:|---|---:|---:|
| 1 | 3 | adult | 19.0 | 1 |
| 2 | 13 | senior | 29.0 | 5 |
| 3 | 54 | youth | 35.5 | 6 |
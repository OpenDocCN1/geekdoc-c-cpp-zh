The team wants two additional variables in their data set. One shows the cumulative number of runs for the season, and the other shows the maximum number of runs in a game to date. The following program uses a sum statement to compute the cumulative number of runs, and the RETAIN statement and MAX function to determine the maximum number of runs in a game to date:

```
```sas
* Using RETAIN and sum statements to find most runs and total runs;
DATA gamestats;
   INFILE 'c:\\MyRawData\\Games.dat';
   INPUT Month 1 Day 3-4 Team $ 6-25 Hits 27-28 Runs 30-31;
   RETAIN MaxRuns;
   MaxRuns = MAX(MaxRuns, Runs);
   RunsToDate + Runs;
RUN;
PROC PRINT DATA = gamestats;
   TITLE "Season's Record to Date";
RUN;
```
```

The variable MaxRuns is set equal to the maximum of its value from the previous iteration of the DATA step (since it appears in the RETAIN statement) or the value of the variable Runs. The variable RunsToDate adds the number of runs per game, Runs, to itself while retaining its value from one iteration of the DATA step to the next. This produces a cumulative record of the number of runs.

Here are the results:

# Season's Record to Date

| Obs | Month | Day | Team | Hits | Runs | MaxRuns | RunsToDate |
|---:|---:|---:|---|---:|---:|---:|---:|
| 1 | 6 | 19 | Columbia Peaches | 8 | 3 | 3 | 3 |
| 2 | 6 | 20 | Columbia Peaches | 10 | 5 | 5 | 8 |
| 3 | 6 | 23 | Plains Peanuts | 3 | 4 | 5 | 12 |
| 4 | 6 | 24 | Plains Peanuts | 7 | 2 | 5 | 14 |
| 5 | 6 | 25 | Plains Peanuts | 12 | 8 | 8 | 22 |
| 6 | 6 | 30 | Gilroy Garlics | 4 | 4 | 8 | 26 |
| 7 | 7 | 1 | Gilroy Garlics | 9 | 4 | 8 | 30 |
| 8 | 7 | 4 | Sacramento Tomatoes | 15 | 9 | 9 | 39 |
| 9 | 7 | 4 | Sacramento Tomatoes | 10 | 10 | 10 | 49 |
| 10 | 7 | 5 | Sacramento Tomatoes | 2 | 3 | 10 | 52 |
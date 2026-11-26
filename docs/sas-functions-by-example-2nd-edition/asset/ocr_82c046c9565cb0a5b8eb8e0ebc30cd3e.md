```
proc datasets library=work;
    delete _temp_;
    run;
    quit;
%mend assign;
```

To demonstrate this macro, I provide the following calling sequence to create a SAS data set called RANDOM, with 100 subjects assigned to four groups. In addition, the sequence uses a user-selected seed of 12345 and produces a report, listing the subject numbers and group assignments.

```
%assign (Dsn=mydta, n=100, k=4, seed=12345, Report=yes)
```

Here is a partial listing from this program:

| Subj | Group | Subj | Group | Subj | Group | Subj | Group |
|---|---|---|---|---|---|---|---|
| 1 | 2 | 14 | 2 | 27 | 1 | 40 | 1 |
| 2 | 3 | 15 | 2 | 28 | 1 | 41 | 4 |
| 3 | 4 | 16 | 4 | 29 | 4 | 42 | 4 |
| 4 | 1 | 17 | 2 | 30 | 1 | 43 | 3 |
| 5 | 1 | 18 | 1 | 31 | 3 | 44 | 1 |
| 6 | 3 | 19 | 1 | 32 | 1 | 45 | 2 |
| 7 | 1 | 20 | 1 | 33 | 4 | 46 | 3 |
| 8 | 3 | 21 | 2 | 34 | 4 | 47 | 3 |
| 9 | 3 | 22 | 3 | 35 | 2 | 48 | 4 |
| 10 | 4 | 23 | 2 | 36 | 1 | 49 | 1 |
| 11 | 2 | 24 | 4 | 37 | 2 | 50 | 4 |
| 12 | 1 | 25 | 3 | 38 | 1 | 51 | 1 |
| 13 | 1 | 26 | 2 | 39 | 4 | 52 | 4 |
| etc. | | | | | | | |
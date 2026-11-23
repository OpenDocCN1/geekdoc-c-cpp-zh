# Debugging WHERE= Clauses

You saw earlier that if the LEVELS=ALL option is removed from the LIST statement with the BYGROUP option, the statement might produce no output. Similarly, when using WHERE= clauses, it is safer to use the LEVELS=ALL option in order to have the entire document included in the search.

In Program 4.19, the user wanted a list of all directories pertaining to the WEIGHT variable in WORK.CARS (this data set was produced by Program 1.1 in the quick-start guide).

```
Program 4.19: When WHERE= Statements Fail
proc document name=mylib.quickstart;
/* type here refers to a data set variable, NOT the
/ document variable object type. */
/* the lack of underscore means data set variables */
/* list unrestricted where=(type='Weight'); */
run;
quit;
```

Program 4.20 produces no output. To see the problem, remove the WHERE= clause 1 to see the unrestricted directory of the pathname listed. This is demonstrated in Program 4.20.

```
Program 4.20: Debug by Removing the WHERE= Clause
proc document name=mylib.quickstart;
list unrestricted /levels=1;
run;
```

Output 4.15: Unrestricted Output

| Debugging |
|---|
| Listing of: Mylib.Quickstart\Univariate#1 |
| Order by: Insertion |
| Number of levels: 1 |
| Obs | Path | Type |
| 1 | ByGroup#1 | Dir |
| 2 | ByGroup#2#1 | Dir |
| 3 | ByGroup#3#1 | Dir |
| 4 | ByGroup#4#1 | Dir |
| 5 | ByGroup#5#1 | Dir |
| 6 | ByGroup#6#1 | Dir |

Without the WHERE= clause, the LIST statement shows that there are no output objects at this level, and therefore nothing to test. Data set variables can be tested in WHERE clauses only on output objects.

If you wanted to get a list of all output objects pertaining to the variable WEIGHT, one way to do this would be Program 4.21.

```
Program 4.21: Corrected Version
proc document name=mylib.quickstart;
list unrestrict(where=(upcase(_path_) ? 'WEIGHT')) / levels=all;
run;
quit;
```
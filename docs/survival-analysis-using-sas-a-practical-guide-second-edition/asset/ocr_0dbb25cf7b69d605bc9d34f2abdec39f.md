# Output 7.1 First 20 Cases of Person-Year Data Set for Job Durations

| Obs | dur | event | ed | prestige | salary | year | quit |
|-----|-----|-------|----|----------|--------|------|------|
| 1 | 1 | 1 | 7 | 3 | 19 | 1 | 1 |
| 2 | 4 | 1 | 14 | 62 | 17 | 1 | 0 |
| 3 | 4 | 1 | 14 | 62 | 17 | 2 | 0 |
| 4 | 4 | 1 | 14 | 62 | 17 | 3 | 0 |
| 5 | 4 | 1 | 14 | 62 | 17 | 4 | 1 |
| 6 | 5 | 0 | 16 | 70 | 18 | 1 | 0 |
| 7 | 5 | 0 | 16 | 70 | 18 | 2 | 0 |
| 8 | 5 | 0 | 16 | 70 | 18 | 3 | 0 |
| 9 | 5 | 0 | 16 | 70 | 18 | 4 | 0 |
| 10 | 5 | 0 | 16 | 70 | 18 | 5 | 0 |
| 11 | 2 | 1 | 12 | 43 | 135 | 1 | 0 |
| 12 | 2 | 1 | 12 | 43 | 135 | 2 | 1 |
| 13 | 3 | 1 | 9 | 18 | 12 | 1 | 0 |
| 14 | 3 | 1 | 9 | 18 | 12 | 2 | 0 |
| 15 | 3 | 1 | 9 | 18 | 12 | 3 | 1 |
| 16 | 1 | 1 | 11 | 31 | 12 | 1 | 1 |
| 17 | 1 | 1 | 13 | 26 | 6 | 1 | 1 |
| 18 | 1 | 1 | 10 | 1 | 4 | 1 | 1 |
| 19 | 2 | 1 | 12 | 28 | 17 | 1 | 0 |
| 20 | 2 | 1 | 12 | 28 | 17 | 2 | 1 |

Now we're ready to estimate a logistic regression model for these data. The following program accomplishes this task:

```
PROC LOGISTIC DATA=jobyrs;
CLASS year / PARAM=GLM;
MODEL quit(DESC)=ed prestige salary year;
RUN;
```

By specifying YEAR as a CLASS variable, we tell PROC LOGISTIC to treat this variable as categorical rather than quantitative. The PARAM=GLM option overrides the default effect coding and tells PROC LOGISTIC to create a set of four indicator (dummy) variables, with the reference category being YEAR=5 (the highest value). The DESC option specifies that the model will predict the probability of a 1 for QUIT rather than a 0.

Output 7.2 shows the results. Comparing these estimates with the partial likelihood estimates in Output 5.10, we see that the coefficients of ED, PRESTIGE, and SALARY are similar, as are the chi-square statistics. Again, this is not surprising because they are simply alternative ways of estimating the same model.
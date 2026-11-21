In the second imputation step, use of the monotone LOGISTIC method, the preferred method for imputation of the binary classification variables, OBESE and IRRPULSE, is specified. In this monotone imputation step, PROC MI creates an output data set containing the final repetitions called c6ex3_2_imp_2ndstep for subsequent use in MI steps 2 and 3.

```
proc mi data=c6ex3_2_imp_1ststep nimpute=1 seed=2013
out=c6ex3_2_imp_2ndstep;
where ridstatr=2 and ridageyr >=2;
by _imputation_;
class riagendr ridreth1 sdmvstra sdmvpsu irrpulse
obese;
var riagendr ridreth1 ridageyr wtmec2yr
sdmvstra_sdmvpsu obese irrpulse;
monotone logistic (obese/details) logistic
(irrpulse/details);
run;
```

# Output 6.15: Model Information and Missing Data Patterns for Second Imputation

| | |
|---|---|
| Data Set | WORK.C6EX3_2_IMP_1STSTEP |
| Method | Monotone |
| Number of Imputations | 1 |
| Seed for random number generator | 1552526718 |

| Method | Imputed Variables |
|---|---|
| Regression | RIDAGEYR WTMEC2YR |
| Logistic Regression | obese irrpulse |
| Discriminant Function | sdmvstra_sdmvpsu |

| Group | RIDAGEGN | RIDRETH1 | RIDAGEYR | WTMEC2YR | sdmvstra_sdmvpsu | obese | irrpulse | Freq | Percent | RIDAGEYR | WTMEC2YR |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | X | X | X | X | X | X | X | 9164 | 96.24 | 34.930604 | 30822 |
| 2 | X | X | X | X | X | X | . | 349 | 3.80 | 37.320631 | 30204 |
| 3 | X | X | X | X | X | . | . | 15 | 0.16 | 46.533333 | 30598 |

Output 6.15 details the missing data pattern as monotone and presents the number of records left to impute for the two classification variables. The
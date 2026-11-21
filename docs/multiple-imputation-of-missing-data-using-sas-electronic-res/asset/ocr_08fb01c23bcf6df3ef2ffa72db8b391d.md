```
sdmvstra_sdmvpsu irrpulse obese;
run;
```

# Output 6.10: Missing Data Patterns, Group Means, and Univariate Statistics

| Group | IRRPULSE | OBESITY | IRRAGE | WTMEC2YR | sdmvstra_sdmvpsu | irregular | obese | Freq | Percent | IRRPULSE | OBESITY | IRRAGE | WTMEC2YR | ... |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | x | x | x | x | x | x | x | x | 9008 | 99.24 | 1.020206 | 27002.172 | 34.822270 | ... |
| 2 | x | x | x | x | x | x | . | . | 95 | 1.00 | 1.447102 | 27756.44 | 35.117838 | ... |
| 3 | x | x | x | x | x | . | x | . | 245 | 0.80 | 1.886050 | 21030.034 | 37.103851 | ... |
| 4 | x | x | x | x | . | x | . | . | 19 | 0.10 | 1.323330 | 12092.000 | 45.023333 | ... |

Output 6.10 reveals missing data for the two binary indicator variables: irregular pulse (IRRPULSE) and obesity (OBESE). We observe 3.60% missing data on irregular pulse only, 1.00% missing on just the obese indicator, and 0.16% missing on both variables. Therefore, the grid indicates an arbitrary missing data pattern with two classification variables to be imputed.

Prior to imputation, full sample replicate weights are generated and stored in an output data set called repwgts_c6_ex3. This process follows the approach outlined in Section 4.5 and is needed with a complex sample data set when a WHERE statement is used to subset the data records processed during the imputation. The replicate weights will be used in MI step 2 with the jackknife repeated replication method for variance estimation.

```
proc surveymeans data=c6_ex3 varmethod=jk
(outweights=repwgts_c6_ex3);
strata sdmvstra; cluster sdmvpsu; weight wtmec2yr;
run;
```

In the first step of the PROC MI imputations, the FCS logistic method is used to impute missing values for IRRPULSE and OBESE. The repetition data sets are output to c6ex3_1_imp_fcs. The CLASS statement is used to declare gender, race, combined strata/PSU, irregular pulse, and obese as classification variables. The FCS LOGISTIC statement requests use of the FCS logistic regression model to impute both IRRPULSE and OBESE. The VAR statement lists the variables to be used in the imputation in the desired order. Use of the WHERE statement subsets the imputation to
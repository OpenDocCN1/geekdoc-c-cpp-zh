
In practice, establishing correlation/association with the imputed variable is a simple matter of performing a correlation/regression analysis or a test of association among the variables. Evaluating “related to missingness” can be done by regressing (e.g. logit/probit) a binary indicator of missingness for a variable (1=observed, 0=missing) on the candidate set of covariates and selecting those that are important predictors of the missing outcome. Refer to Chapter 2, Section 2.1, for a discussion of choosing the imputation model variables intelligently or Shafer (1997) or Allison (2001) for more details on this topic.

As an introductory example, consider the data set, teen_behavior, which includes a number of variables pertaining to adolescent behavior. We first use PROC CONTENTS to examine variables and number of observations in the data set.

```
proc contents data=teen_behavior;
run;
```

## Output 3.1: Partial Output from CONTENTS Listing of the Teen_Behavior Data Set

| # | Variable | Type | Len | Format | Informat | Label |
|---|---|---|---|---|---|---|
| 6 | FamilyIncomePastYear | Num | 8 | BEST8. | F8. | Family Income Past Year |
| 1 | ID | Num | 8 | BEST8. | F8. | ID |
| 4 | NumberDrinksPast30Days | Num | 8 | BEST8. | F8. | # Drinks Past 30 Days |
| 5 | NumberDrugsPast30Days | Num | 8 | BEST8. | F8. | # Drugs Past 30 Days |
| 2 | PreTeenIntercourse | Num | 8 | BEST8. | F8. | Pre-Teen Intercourse |
| 3 | STDPast12Months | Num | 8 | BEST8. | F8. | STD Past 12 Months |
| 7 | age | Num | 8 | BEST8. | F8. | Age |

Output 3.1 shows the variables are all Type= Num (numeric) with n=15. For the sake of simplicity and ease of inspection, we use small data sets in this chapter but turn to larger data sets in later chapters. The description of each variable is as follows:

Family Income during the Past Year (FAMILYINCOMEPASTYEAR): continuous numeric variable representing family income during the past year

Case Identifier (ID): continuous numeric variable used as a case identifier

Number of Drinks Past 30 Days (NUMBERDRINKSPAST30DAYS): continuous numeric variable with a count of number of drinks during past 30 days

Number of Drugs Used Past 30 Days (NUMBERDRUGSPAST30DAYS): with a count of number of times used drugs during past 30 days

Sexual Intercourse Prior to Age 13 (PRETEENINTERCOURSE): numeric binary variable indicating if the respondent had sexual intercourse prior to age 13

Sexually Transmitted Disease Past 12 Months (STDPAST12MONTHS): numeric binary indicator indicating if the respondent had sexually transmitted disease during past 12 months

Age Interviewed (AGE): continuous numeric variable representing age at interview

As a prelude to the later sections of this book, we introduce a key method to examine the missing data pattern and group means: PROC MI with NIMPUTE=0 and a SIMPLE option. This approach to exploring missing data patterns and rates is used extensively because it provides a concise grid display of the missing data pattern, the amount of missing data for each variable and group as well as group means, and univariate and correlation statistics for the specified variables. This example uses a CLASS statement with the FCS statement to illustrate how to incorporate categorical variables such as indicators of having sexual intercourse prior to age 13 and having a sexually transmitted disease during the past 12 months.

```
proc mi data=teen_behavior nimpute=0 simple;
class preteenintercourse stdpast12months;
fcs;
var Id FamilyIncomePastYear NumberDrinksPast30Days NumberDrugsPast30Days PreTeenIntercourse STDPast12Months age;
run;
```

## Output 3.2: Missing Data Pattern for Teen Behavior Data Set

| Group | FamilyIncomePastYear | NumberDrinksPast30Days | NumberDrugsPast30Days | PreTeenIntercourse | STDPast12Months | age | Freq | Percent | Group ID | FamilyIncomePastYear | NumberDrinksPast30Days | NumberDrugsPast30Days | PreTeenIntercourse | STDPast12Months | age | Freq | Percent |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | x | x | x | x | x | x | 10 | 30.37 | 7.000000 | 0.0446 | 0.1748088 | 2.000000 | 1.000000 | | | |
| 2 | x | x | x | x | x | x | 20 | 26.67 | 8.000000 | 0.4603 | 0.1446667 | 2.000000 | 10.000000 | | | |
| 3 | x | x | x | x | x | x | 2 | 12.12 | 10.000000 | 0.4403 | 0.1100000 | 5.000000 | 10.000000 | | | |

Output 3.2 shows an arbitrary missing data pattern where PRETEENINTERCOURSE and FAMILYINCOMEPASTYEAR both have some missing data.

## Output 3.3: Descriptive Statistics for the Teen Behavior Data Set

| Variable | N | Mean | Std Dev | Minimum | Maximum | Missing Values Count | Missing Values Percent |
|---|---|---|---|---|---|---|---|
| ID | 15 | 8.00000 | 4.47214 | 1.00000 | 15.00000 | 0 | 0.00 |
| FamilyIncomePastYear | 13 | 95683 | 27257 | 23400 | 99000 | 2 | 13.33 |
| NumberDrinksPast30Days | 15 | 11.13333 | 8.79015 | .0 | 30.00000 | 0 | 0.00 |
| NumberDrugsPast30Days | 15 | 4.66667 | 4.02995 | .0 | 13.00000 | 0 | 0.00 |
| age | 15 | 15.73333 | 1.57963 | 13.00000 | 18.00000 | 0 | 0.00 |

| | ID | FamilyIncomePastYear | NumberDrinksPast30Days | NumberDrugsPast30Days | age |
|---|---|---|---|---|---|
| ID | 1.000000000 | 0.294723434 | 0.221677037 | 0.206107012 | 0.101111597 |
| FamilyIncomePastYear | 0.294723434 | 1.000000000 | -0.378103192 | 0.174529629 | -0.673985185 |
| NumberDrinksPast30Days | 0.221677037 | -0.378103192 | 1.000000000 | -0.157962843 | 0.739367633 |
| NumberDrugsPast30Days | 0.206107012 | 0.174529629 | -0.157962843 | 1.000000000 | -0.048826221 |
| age | 0.101111597 | -0.673985185 | 0.739367633 | -0.048826221 | 1.000000000 |

In Output 3.3, we see the result of specifying the SIMPLE option on the PROC MI statement. Note that the variables PRETEENINTERCOURSE and STDPast12MONTHS are both coded as binary indicators with values of 0 or 1 and are not treated as continuous variables in this exploratory analysis. The output includes standard univariate statistics as well as a count and percent of missing values for the continuous variables in the example data set. This option also produces estimates of pairwise correlations for the continuous variables.

For the imputation step, the binary indicator variables would be declared as classification variables in the CLASS statement, as demonstrated above. Our data exploration shows that two variables, PRETEENINTERCOURSE and FAMILYINCOMEPASTYEAR, have missing values that need to be imputed. The remaining fully observed variables (with the exception of the case ID) will be included in the multivariate imputation model.

## 3.3 Amount and Pattern of Missing Data

Evaluation of the amount and pattern of missing data is an important step in our multiple imputation. We briefly introduced this step in Section 3.2 but go into more detail here. This exploratory step will help to determine if the missing data problem can be addressed using PROC MI options for imputing monotone missing data (see Section 2.3.2) or requires one of the MCMC or FCS approaches that are appropriate for imputation of arbitrary patterns of missing data (see Section 2.3.3). Recall from Chapter 2 that in cases where the missing data pattern is arbitrary but the amount of missing data for all but a few variables is small, it is possible in SAS to use the MCMC method and MONOTONE option to convert the problem to a monotone pattern and then apply the MONOTONE procedure to complete the imputation for the remaining variables.

For now, let’s not worry about the exact multiple imputation method that we will use. We will cover that in detail in later chapters and examples. Let’s focus here on how to analyze the basic rates and pattern of missingness in our key variables. In practice, these missing data characteristics can be described and/or visualized through study of printouts from PROC PRINT (assuming the data set is small), frequency tables from PROC FREQ (best for classification variables), distribution analysis using PROC MEANS/PROC UNIVARIATE (best for continuous numeric variables), or through the use of PROC MI with the NIMPUTE=0 option.

As previously stated, the latter approach, using PROC MI and

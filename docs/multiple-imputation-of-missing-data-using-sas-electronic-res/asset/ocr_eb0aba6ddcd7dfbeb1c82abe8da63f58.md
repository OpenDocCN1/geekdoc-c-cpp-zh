# Output 7.14: Model, Variance, and Parameter Information for Number of Seizures Model

# The MIANALYZE Procedure
# Model Information

| | |
|---|---|
| PARMS Data Set | WORK.CT_EX2_OUT_GENMOD |
| Number of Imputations | 10 |

# Variance Information

| Parameter | time | Between | Within | Total | DF | Relative Increase in Variance | Fraction Missing Information | Relative Efficiency |
|---|---|---|---|---|---|---|---|---|
| intercept | | 0.001330 | 0.143244 | 0.144706 | 88098 | 0.010211 | 0.010130 | 0.998968 |
| time | 1 | 0.002382 | 0.023146 | 0.025767 | 870.01 | 0.113225 | 0.103787 | 0.989730 |
| time | 2 | 0.000330 | 0.005508 | 0.005899 | 3272.6 | 0.065632 | 0.062380 | 0.993901 |
| time | 3 | 0.000221 | 0.015514 | 0.015758 | 3796.1 | 0.015695 | 0.015505 | 0.998452 |
| time | 4 | 0 | 0 | 0 | . | . | . | . |
| age | 0.000000683 | 0.000137 | 0.000138 | 18051.1 | 0.007111 | 0.007072 | 0.999289 |
| tx | 0.000651 | 0.030454 | 0.031169 | 17068 | 0.023503 | 0.023077 | 0.997098 |
| baseline | 0.000000925 | 0.000026299 | 0.000027317 | 6498 | 0.038692 | 0.037547 | 0.996259 |

# Parameter Estimates

| Parameter | time | Estimate | Std Error | 95% Confidence Limits | DF | Minimum | Maximum | Theta0 | Parameter=Theta0 | Pr > |t| |
|---|---|---|---|---|---|---|---|---|---|---|
| intercept | | 0.441011 | 0.380403 | -0.30458 | 1.189597 | 88099 | 0.402258 | 0.527320 | 0 | 1.16 | 0.2483 |
| time | 1 | 0.038407 | 0.160520 | -0.27864 | 0.354368 | 870.01 | -0.050652 | 0.122375 | 0 | 0.24 | 0.8110 |
| time | 2 | 0.078296 | 0.079807 | -0.07232 | 0.228914 | 3272.6 | 0.044951 | 0.102838 | 0 | 1.02 | 0.3081 |
| time | 3 | 0.134109 | 0.125529 | -0.11193 | 0.380150 | 3799.1 | 0.112429 | 0.159161 | 0 | 1.07 | 0.2854 |
| time | 4 | 0 | 0 | . | . | . | 0 | 0 | 0 | . | . |
| age | 0.027882 | 0.011730 | 0.00498 | 0.050843 | 18051.1 | 0.025945 | 0.028882 | 0 | 2.37 | 0.0176 |
| tx | -0.238440 | 0.178549 | -0.58450 | 0.107604 | 17068 | -0.279650 | -0.186240 | 0 | -1.35 | 0.1786 |
| baseline | 0.093764 | 0.005227 | 0.07352 | 0.094009 | 6498 | 0.082227 | 0.095938 | 0 | 16.03 | <.0001 |

Based on Output 7.14, age and number of seizures at baseline are positive and significant predictors of seizures during the clinical trial, holding all other covariates constant. Controlling for other factors in the Poisson regression model, neither the trial treatment for epilepsy (TX) nor the time period of observation during the trial results in a significant change in seizure episodes. The variances and standard errors in this analysis are adjusted for both the repeated measures for individuals and the imputation variability through use of the REPEATED statement in PROC GENMOD and the pooled estimates from PROC MIANALYZE.
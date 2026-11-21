| Parameter | Estimate | Std Error | 95% Confidence Limits | | DF | Minimum | Maximum | Theta0 | t for H0: Parameter=Theta0 | Pr > |t| |
|---|---|---|---|---|---|---|---|---|---|---|
| intercept | 154.892708 | 11.780348 | 128.7513 | 181.0141 | 10.344 | 144.578749 | 161.571197 | 0 | 13.15 | <.0001 |
| bpxsy1 | 0.237971 | 0.100794 | -0.0083 | 0.4800 | 10.054 | 0.171935 | 0.328008 | 0 | 2.16 | 0.0643 |
| maxam | 10.008948 | 2.918442 | 4.2461 | 16.9712 | 11.935 | 0.094160 | 12.250182 | 0 | 3.64 | 0.0034 |
| male | 8.738244 | 2.511874 | 1.2988 | 12.1897 | 12.441 | 5.472085 | 7.914728 | 0 | 2.88 | 0.0194 |

Output 5.22 includes selected output from PROC MI ANALYZE. The Model Information table lists the data set used in the MI ANALYZE analysis and verifies that M=10 imputation repetitions were used. The Variance Information shows the highest FMI for the systolic blood pressure variable with smaller impacts for Mexican-Americans and males. This is expected since there was missing data only for the blood pressure predictor and the dependent variable, total cholesterol.

Based on the Parameter Estimates table of MI regression coefficient estimates, we conclude that all else being equal, a one unit increase in systolic blood pressure has a positive and marginally significant (at the α= 0.05 level) effect on total cholesterol while being male or Mexican/American results in positive and significant estimated increases in total cholesterol. These MI ANALYZE results incorporate the increased variability in the estimated parameters due to both the imputation of missing data and the NHANES complex sample design.

# 5.5 Summary

Chapter 5 has presented common methods for imputation of continuous variables with either a monotone or an arbitrary missing data pattern. Numerous options in both PROC MI/PROC MI ANALYZE are demonstrated through applications to standard and complex sample design data sets. We also provide comparisons of imputation methods applied to the same missing data problem.
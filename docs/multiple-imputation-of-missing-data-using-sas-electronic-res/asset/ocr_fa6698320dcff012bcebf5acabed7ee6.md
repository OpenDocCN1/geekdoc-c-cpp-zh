only when a subset of data records are used in the imputation of missing data derived from a complex sample design survey. The third step of the MI process is not affected by this process and as usual, combines results from the SURVEY procedure analyses to produce the desired MI estimates and CIs.

# Output 5.7: Missing Data Patterns

| Group | RAGEGENDR | RIDRETH1 | RDMAGETH | VITSTATER | sdmvstra_sdmvpsu | BPXPLS | BPXD1_1 | Pulse | Percent | RAGEGENDR | RIDRETH1 | RDMAGETH | VITSTATER | Group Means | sdmvstra_sdmvpsu | BPXPLS_1 | BPXD1_1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| . | X | X | X | X | X | X | X | 748 | 91.15 | 1.000000 | 2.778302 | 0.100000 | 22784 | 81.944449 | 73.6724 | 8212309 |
| X | . | X | X | X | X | X | X | 277 | 4.40 | 1.000000 | 2.774444 | 0.100000 | 22784 | 81.756670 | 73.6724 | 8212309 |
| X | X | . | X | X | X | X | X | 249 | 4.30 | 1.000000 | 2.774444 | 0.100000 | 22784 | 81.756670 | 73.6724 | 8212309 |

| Variable | N | Mean | Std Dev | Minimum | Maximum | Missing Values Count | Missing Values Percent |
|---|---|---|---|---|---|---|---|
| RAGEGENDR | 8185 | 1.50675 | 0.49496 | 1.000000 | 2.000000 | 0 | 0.00 |
| RIDRETH1 | 8185 | 2.71911 | 1.14461 | 1.000000 | 5.000000 | 0 | 0.00 |
| RDMAGETH | 8185 | 4.00027 | 2.21643 | 0.500000 | 5.000000 | 0 | 0.00 |
| VITSTATER | 8185 | 1.00000 | 0.00000 | 1.000000 | 1.000000 | 0 | 0.00 |
| sdmvstra_sdmvpsu | 8185 | 13.3086 | 11.2176 | 1.000000 | 28.000000 | 0 | 0.00 |
| BPXPLS | 785 | 73.507612 | 15.1220 | 40.000000 | 230.000000 | 429 | 5.24 |
| BPXD1_1 | 749 | 80.163030 | 15.1038 | 2.000000 | 254.000000 | 729 | 8.97 |

For the age-restricted data set, Output 5.7 shows missing data on both BPXPLS (Pulse Rate) and BPXD1_1 (Diastolic Blood Pressure) with all other variables fully observed (n=8,185). This output presents a monotone missing data pattern with missing data on the two continuous variables just mentioned. Note from the Univariate Statistics output that although RIAGENDR, RIDRETH1, and SDMVSTRA_SDMVPSU are classification variables, the univariate statistics are generated. In the actual PROC MI run below with the monotone method, these variables are declared as CLASS variables in the command syntax and are handled accordingly in the regression modeling that generates the imputations for the pulse rate and diastolic blood pressure missing data.

One step that is often overlooked in regression imputation of continuous variables is a standard check of the linear regression model assumptions including: normality, model specification, and regression diagnostics. Of course, any preliminary diagnostics are limited to the observed data. But even with this limitation, it is important to conduct some preliminary investigation of variable and model properties to ensure that the estimated
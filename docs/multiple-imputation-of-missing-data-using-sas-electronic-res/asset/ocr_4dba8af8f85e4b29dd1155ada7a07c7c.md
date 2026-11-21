weight and the stratum X cluster interaction) performs well and generally avoids the instability problems sometimes encountered in estimating the full fixed effects model for design parameters:

```
y_i = \beta x_i + \delta w_i + \gamma_{\text{strata x cluster,i}} + \epsilon_i
where :
W_i = the survey analysis weight for case i = 1,..., n;
\gamma_{\text{strata x cluster,i}} = fixed effect corresponding to the stratum / cluster to which the case belongs.
```

The above expression represents the general form of the design variable indicator variable coding that we will use in this text for all PROC MI examples that are based on complex sample data. Implementation of this approach to incorporating the complex design in the SAS MI procedure is straightforward. We will now illustrate it here using the NHANES 2009–2010 data set.

In this example, our analysis objective is to estimate the mean of the household-income-to-poverty-line ratio (INDFMPIR) for U.S. males and females of all ages based on data for respondents in the 2009–2010 NHANES household interview sample. Additional NHANES covariates included in the imputation model are: Gender (RIAGENDR), Age in Years (RIDAGEYR), and Race/Ethnicity (RIDRETH1). We first outline and execute the steps in the analysis based on the preceding recommendation for including the design and analysis weight in the imputation model. We then replicate the MI analysis twice, once ignoring the design variables and weights in specifying the imputation model and a second re-analysis that includes the stratum and cluster in the imputation model but uses the FREQ statement in PROC MI to incorporate the weights into the estimation formulae used to derive the regression and discriminant classification parameters for the predictive distributions for the item missing values. The results of these three approaches to treatment of the design variables are compared in a demonstration of the example-specific sensitivity of the final results to the treatment of the design variables in the imputation process.
| Variable | Details |
|---|---|
| Comment | Space to provide comments about the particular thresholds. Has no impact on analysis. |

# ## 3.2.2 Thresholds for User-Added Risk Indicators

In Section 2.2.1.2 we added the new variable Computed Eligibility Violations to the Study Risk Data Set using Update Study Risk Data Set. In actually, Computed Eligibility Violations was added to a database of user-defined variables that will be added to the Study Risk Data Set of every new study added to JMP Clinical for the purposes of RBM analysis and review. As you may have noticed in “2.4 Reviewing Risk Indicators” on page 53, no risk thresholds were applied to Computed Eligibility Violations, Computed Eligibility Violations per Randomized Subject, or Computed Eligibility Violations per PatientWeek since none of the cells for these variables were colored green, yellow, or red to indicate the level of risk for the individual sites or countries. This is due to the fact that the Default Risk Threshold data set does not initially contain rows for these newly defined risk indicators, meaning that no risk thresholds are defined. To ensure that these newly added risk indicators have thresholds defined to identify safety or quality signals in Risk-Based Monitoring, the user must first run Define Study Risk Data Set to add the new risk indicator rows to the data table.

For example, if you run Define Study Risk Data Set and choose Default Risk Threshold as the Risk Threshold Data Set (initially, it will be your only choice), a data table will be presented with added rows corresponding to Computed Eligibility Violations below the rows for the overall risk indicators (Figure 3.6 on page 87). All variables for these rows will be missing (blank). Clicking Save Risk Threshold Data Set and providing a name at this point (say, New Default) will add the variables to a new risk threshold data set that can be selected from drop-down menus in the dialogs, but because thresholds are missing for the Computed Eligibility Violations variables, they will still not be evaluated for risk nor added to any overall risk indicators.

![](bbox=[0.135, 0.69, 0.83, 0.72])

| Label | Category | Yellow Percent of Center | Yellow Magnitude | Red Percent of Center | Red Magnitude | Weight for Overall Risk Indicator | Center Flag | Center Value | Direction for Risk Signal |
|---|---|---|---|---|---|---|---|---|---|
| Computed Eligibility Violations | Manually Entered | . | . | . | . | . | . | . | . |
| Computed Eligibility Violations per Randomized Subject | Manually Entered | . | . | . | . | . | . | . | . |
| Computed Eligibility Violations per PatientWeek | Manually Entered | . | . | . | . | . | . | . | . |

We can add any risk limits we choose, but let’s make things easy by copying and pasting the values from Computed Deviations, Computed Deviations per Randomized Subject, and Computed Deviations per PatientWeek into the Computed Eligibility Violations rows (Figure 3.7 on page 88). Click Save Risk Threshold Data Set. Based on these definitions, no thresholds are applied to Computed Eligibility Violations, and Computed Eligibility Violations per PatientWeek will be incorporated into the Overall Risk Indicator and Overall Risk
+   - Height Weight study for SASHELP.CLASS Data
+   - Table 1: Weight vs. Height for Females
+   - Graph 1: Line of Best Fit (Females)
+   - Table 2: Weight vs. Height for Males
+   - Graph 2: Line of Best Fit (Males)

# Destination File

SASHELP.CLASS Analysis
Table 1: Parameter Estimates
Model: MODEL1
Dependent Variable: Weight
Sort

| Variable | Parameter Estimate | Standard Error | t Value | Pr > |t| |
|---|---|---|---|---|
| Intercept | -141.0989 | 40.6074 | -3.48 | 0.0044 |
| Height | 3.4246 | 0.9744 | 3.51 | 0.0040 |

![](bbox=[0.02, 0.35, 0.4, 0.55])

# Sas-M

| Variable | Parameter Estimate | Standard Error | t Value | Pr > |t| |
|---|---|---|---|---|
| Intercept | -141.0989 | 40.6074 | -3.48 | 0.0044 |
| Height | 3.4246 | 0.9744 | 3.51 | 0.0040 |

Note: The t test in the model statement is testing H0: beta=0 not H0: beta=1. Height is measured in inches with a 5 inch intercept. To test H0: beta=1 use the ESTIMATE statement. Confidence limits and p-values for the ESTIMATE statement are considered to be generally accepted statistical procedure.

![](bbox=[0.48, 0.35, 0.82, 0.55])

This is the custom report that has developed throughout this chapter. At this point, not only can you do a basic replay of your SAS procedure output to multiple destinations without rerunning, but you can also build custom reports that would be challenging to build without the document. This is a powerful arsenal to create and manage your output without having to rerun the original analysis. Of course, you can now print this to any destination that supports graphs.
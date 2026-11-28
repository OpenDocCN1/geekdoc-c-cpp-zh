# VARIABLES CHARTS: THE x̄ AND R CHARTS

Perhaps the most common variable charts are the x̄ (x-bar) and R charts. While these are separate charts, they are usually considered together. For each chart you need to compute, and then draw, the central line and the control limits. There are two control limits—the upper control limit (UCL) and the lower control limit (LCL). The LCL and UCL are used to determine if the process is in control or out of control.

The following steps are used to prepare x̄ and R charts for each variable you want to measure.

+   1. Choose a sample size n and how often a sample is selected. Sample sizes usually contain four to seven items.
+   2. Collect the data. Compute the mean and range of each sample.
+   3. Start the control charts.
+   4. Determine the central lines. The central lines are determined by computing the average mean of the samples x̄̄ and the average range R̄. Thus, the central lines are y = x̄̄ and y = R̄.
+   5. Determine the control limits.
+   6. Draw the central lines and the upper and lower control limits.
+   7. Interpret the chart.

Example 13.33 shows how this is done, using some data from the manufacturing of bearings.

The control limits for the x̄ and R charts are supposed to be ±3 standard deviations (±3σ) from the central line in each chart. The problem is that σ is the population standard deviation and we normally do not have that figure. So, the upper and lower control limits for the x̄ chart are

```
UCLx̄ = x̄̄ + A₂R̄
LCLx̄ = x̄̄ − A₂R̄
```

where A₂ is a number from Table 13.5.

For the R chart, the average of the sample ranges R̄ is multiplied by the D₃ and D₄ factors in Table 13.5.

```
UCLR = D₃R̄
LCLR = D₄R̄
```

| n | A | A₂ | d₂ | D₁ | D₂ | D₃ | D₄ |
|---|---|---|---|---|---|---|---|
| 4 | 1.500 | 0.729 | 2.059 | 0 | 4.698 | 0 | 2.282 |
| 5 | 1.342 | 0.577 | 2.326 | 0 | 4.918 | 0 | 2.114 |
| 6 | 1.225 | 0.483 | 2.534 | 0 | 5.078 | 0 | 2.004 |
| 7 | 1.134 | 0.419 | 2.704 | 0.204 | 5.204 | 0.076 | 1.924 |
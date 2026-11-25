
## Figure 3.9 Modified Overall Risk Indicator Weights for Adverse Events and Manually Entered

| Variable | Label | Category | Yellow Percent of Center | Yellow Magnitude | Red Percent of Center | Red Magnitude | Risk for Outlier | Weight for Overall Risk Indicator | Center | Center Value | Direction for Risk Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PINDLTH | Deaths per Patient/Week | Adverse events | 5 | 0 | 10 | 0 | 0 | 2 | Median | + | 0 |
| PMED | ADEs per Patient/Week | Adverse Events | 5 | 0 | 15 | 0 | 0 | 2 | Median | + | 0 |
| PMEDALL | All ADEs per Patient/Week | Adverse Events | 5 | 0 | 15 | 0 | 0 | 2 | Median | + | 0 |
| PMEDNRAB | Computerized Eligibility Triggers per Patient/Week | Manually Entered | 5 | 0 | 15 | 0 | 0 | 1 | Median | + | 0 |
| PMEDNRMD | Computerized Eligibility Triggers per Patient/Week | Manually Entered | 5 | 0 | 15 | 0 | 0 | 1 | Median | + | 0 |
| PNTOT7D | Queries per Patient/Week | Manually Entered | 5 | 2 | 15 | 2 | 0 | 0 | Median | + | 0 |
| PNTOT7D | Queries per Patient/Week | Manually Entered | 5 | 2 | 15 | 2 | 0 | 0 | Median | + | 0 |
| PNTOT7D | Mixing Errors per Patient/Week | Manually Entered | 5 | 0 | 15 | 0 | 0 | 0 | Median | + | 0 |
| PNTOT7D | Copy Response Time | Manually Entered | 5 | 0 | 15 | 0 | 0 | 0 | Median | + | 0 |
| PNTOT7D | Copy Response Time | Manually Entered | 5 | 0 | 15 | 0 | 0 | 0 | Median | + | 0 |

## Figure 3.10 Modified Overall Risk Indicators for Adverse Events and Manually Entered

| | Study Site Identifier | Country | Overall Risk Indicator Adverse Events | Overall Risk Indicator Manually Entered |
|---|---|---|---|---|
| | 1 01 | USA | 0.295 | 0.000 |
| | 2 02 | USA | 0.478 | 0.000 |
| | 3 03 | USA | 0.175 | 0.129 |
| | 4 04 | FRA | 0.649 | 0.000 |
| | 5 05 | ITA | 1.658 | 2.837 |
| | 6 06 | USA | 2.585 | 1.870 |
| | 7 07 | CHN | 1.302 | 2.051 |
| | 8 08 | GBR | 1.013 | 0.001 |
| | 9 09 | CAN | 0.428 | 0.000 |
| | 10 10 | USA | 0.775 | 0.172 |
| | 11 11 | DEU | 0.965 | 0.039 |
| | 12 12 | CAN | 0.371 | 0.000 |
| | 13 16 | USA | 0.462 | 0.000 |
| | 14 17 | USA | 0.824 | 0.020 |
| | 15 18 | JPN | 0.376 | 0.366 |
| | 16 19 | CAN | 0.218 | 1.037 |
| | 17 20 | FRA | 0.381 | 0.445 |
| | 18 21 | ESP | 0.330 | 0.764 |
| | 19 22 | CAN | 1.320 | 0.000 |
| | 20 23 | USA | 0.166 | 0.000 |
| | 21 24 | CHN | 0.167 | 0.000 |
| | 22 25 | USA | 0.822 | 0.384 |
| | 23 26 | DEU | 0.450 | 0.339 |
| | 24 27 | CHE | 0.141 | 0.000 |
| | 25 28 | CAN | 0.069 | 0.000 |
| | 26 29 | USA | 1.156 | 0.945 |
| | 27 30 | USA | 3.530 | 2.468 |
| | 28 31 | ITA | 2.703 | 2.538 |
| | 29 32 | USA | 0.145 | 0.000 |
| | 30 33 | USA | 0.307 | 0.761 |
| | 31 34 | CHN | 1.132 | 1.003 |
| | 32 35 | USA | 0.112 | 0.385 |
| | 33 36 | USA | 0.588 | 2.166 |
| | 34 37 | ESP | 0.307 | 0.461 |
| | 35 39 | USA | 0.642 | 0.331 |
| | 36 40 | GBR | 0.212 | 0.000 |
| | 37 42 | GBR | 0.049 | 0.075 |
| | 38 44 | USA | 0.130 | 0.000 |
| | 39 45 | JPN | 0.338 | 0.166 |
| | 40 46 | USA | 0.190 | 0.011 |

Finally, while it currently isn't possible to switch the categories (Enrollment Metrics, Disposition, Adverse Events, and Manually Entered) for variables within the Site- or Country-Level Risk Indicators data tables, it is possible to choose which subgroup overall risk indicator a variable belongs to by switching the Category in a risk threshold data set. For example, because patients often discontinue clinical trials due to some safety or tolerability issue, it may make sense to incorporate Percent Discontinued of Randomized Subjects into the Overall Risk Indicator Adverse Event. Run Define Risk Threshold Data Set using Default Risk Threshold as the Risk Threshold Data Set. Change Category for Percent Discontinued of Randomized Subjects to Adverse Events, and Click Save Risk Threshold Data Set to save as Overall AE (Figure 3.11 on page 93, using Rows > Move Rows).

## Figure 3.11 Adding Percent Discontinued of Randomized Subjects to Overall Indicator Adverse Events

| Variable | Label | Category | Yellow Percent of Center | Yellow Magnitude | Red Percent of Center | Red Magnitude | Weight for Overall Risk Indicator | Center Flag | Center Value | Direction for Risk Signal |
|---|---|---|---|---|---|---|---|---|---|---|
| PCTDISCON | Percent Discontinued of Randomized Subjects | Adverse Events | 51 | - | 30 | - | 1 | - | - | - |
| DEATH | Deaths | Adverse Events | - | - | - | - | - | - | - | - |
| FATALOUT | Fatality or Death of Randomized Subjects | Adverse Events | - | 0 | 10 | - | - | 1 | Median | - |
| PUBLISH | Results per Protocolbook | Adverse Events | - | 0 | 10 | - | - | 1 | Median | - |
| ANGINA | Angina pectoris | Adverse Events | - | - | - | - | - | - | - | - |
| ANGINA | Angina pectoris per Randomized Subject | Adverse Events | - | 0 | 15 | - | - | 0 | Median | - |
| FATAL | Total Fatality | Adverse Events | - | - | - | - | - | - | - | - |
| TOTGAE | Total TEAE per Study | Adverse Events | - | - | - | - | - | - | - | - |
| TOTGAE | Total TEAE per Randomized Subject | Adverse Events | - | - | - | - | - | - | - | - |
| PUBLISH | Results per Protocolbook | Adverse Events | - | - | - | - | - | - | - | - |

Run Risk-Based Monitoring with Overall AE as the Risk Threshold Data Set. Compare the updated Overall Risk Indicator Adverse Event in Figure 3.12 on page 94 (uses Cols > Reorder Columns) to the one contained in Figure 2.15.

As a final exercise, think about how you could modify Category in the Risk Threshold Data Set to reproduce the Overall Risk Indicator using one of the other overall variables.

## 3.2.4 Defining Actions for Elevated Risk

Most actions in the Default Risk Threshold data set are limited to the overall risk indicators (Table 2.6 on page 48 26). In order to modify current or define additional actions, the analyst must run Define Risk Threshold Data Set, add or modify criteria for Yellow Recommended Action and/or Red Recommended Action, and save the risk threshold data set with a new name. Just as no default risk thresholds are provided for user-defined indicators added using Add Variable in Update Study Risk Data Set, no recommended actions are provided either.

## Figure 3.12 Overall Risk Indicator Adverse Events Including Percent Discontinued of Randomized Subjects

| Study Site Identifier | Country | Overall Risk Indicator Adverse Events |
| :--- | :--- | :--- |
| 1 01 | USA | 0.345 |
| 2 02 | USA | 0.590 |
| 3 03 | USA | 0.278 |
| 4 04 | FRA | 0.408 |
| 5 05 | ITA | 1.881 |
| 6 06 | USA | 2.183 |
| 7 07 | CHN | 1.538 |
| 8 08 | GBR | 1.125 |
| 9 09 | CAN | 0.457 |
| 10 10 | USA | 0.623 |
| 11 12 | DEU | 0.998 |
| 12 14 | CAN | 0.626 |
| 13 16 | USA | 0.768 |
| 14 17 | USA | 0.885 |
| 15 18 | JPN | 0.700 |
| 16 19 | CAN | 0.446 |
| 17 20 | FRA | 0.310 |
| 18 21 | ESP | 0.358 |
| 19 22 | CAN | 0.921 |
| 20 23 | USA | 0.126 |
| 21 24 | CHN | 0.375 |
| 22 25 | USA | 0.979 |
| 23 26 | DEU | 0.637 |
| 24 27 | CHE | 0.216 |
| 25 28 | CAN | 0.222 |
| 26 29 | USA | 0.946 |
| 27 30 | USA | 0.910 |
| 28 31 | ITA | 2.310 |
| 29 32 | USA | 0.197 |
| 30 33 | USA | 0.184 |
| 31 34 | CHN | 1.005 |
| 32 35 | USA | 0.279 |
| 33 36 | USA | 1.003 |
| 34 37 | ESP | 0.260 |
| 35 39 | USA | 0.404 |
| 36 40 | GBR | 0.298 |
| 37 42 | GBR | 0.173 |
| 38 44 | USA | 0.141 |
| 39 45 | JPN | 0.660 |
| 40 46 | USA | 0.312 |

## 3.3 Performing Additional Statistical and Graphical Analyses

### 3.3.1 Statistical Analyses

### 3.3.1.1 Hierarchical Clustering of Sites

Since I've described the five report buttons under the **Risk-Based Monitoring** menu, and addressed all of the drill-down buttons within each report, some readers may incorrectly conclude that there are no additional features or functionality available to them. Nothing could be further from the truth. The country-, site-, and even the subject-level risk indicator data tables are of a format (each row is an independent observation) that make them employable by many if not most JMP platforms under the **Analyze** and **Graph** menus, as well as the JMP Clinical reports under **Clinical > Pattern Discovery** and **Clinical > Predictive Modeling**. In fact, I illustrated this flexibility in Section 2.4.1.2, when I used **Analyze > Distribution** to generate histograms for risk indicators that are not be represented in the distribution summary tabs. Here, I'll describe a few more examples to inspire analysts to take their RBM analyses and reviews further.

Upon reviewing the **Site-Level Risk Indicator** data table (Figure 2.15), a natural question arises: Which sites are similar to one another in terms of their performance? This information can be useful to identify the set of sites to utilize in future trials. More specifically, it can help distinguish which sites to approach first based upon how they are grouped according to their risk indicators and the characteristics of the upcoming study. For example, is safety of primary concern in the upcoming trial because of a particularly at-risk study population? This could suggest to the sponsor to select from those sites that neither over- or under-report adverse events or other safety issues. Further, grouping sites according to their performance can be useful in order to develop and apply training or other intervention strategies in an efficient and cost-effective manner. Given the multitude of criteria available, manually determining appropriate clusters of sites can be a challenging task. Here, we'll group sites using the hierarchical clustering methods available under **Analyze > Multivariate Methods > Cluster**.

Run the **Risk-Based Monitoring** report for Nicardipine using the **Default Risk Threshold** data set, and click anywhere within the **Site-Level Risk Indicator** data table to make it the current data table. Click on **Overall Risk Indicator Adverse Events** in the **Risk Indicator** drill down. Go to **Analyze > Multivariate Methods > Cluster** (Figure 3.13 on page 96). For this analysis we'll cluster clinical sites based on **Deaths per Patient/Week**, **AEs per Patient/Week**, **SAEs per Patient/Week**, and **Percent Discontinued of Randomized Subjects** to get a better understanding of how sites are related based upon several important safety indicators. I've included **Percent Discontinued of Randomized Subjects** since patients often discontinue clinical trials for safety or tolerability reasons. If I wanted to get more specific and limit discontinuation reasons to those specifically due to death or AE, prior to opening the **Clustering** dialog I could calculate new columns in the risk indicator data table to get specific discontinuation

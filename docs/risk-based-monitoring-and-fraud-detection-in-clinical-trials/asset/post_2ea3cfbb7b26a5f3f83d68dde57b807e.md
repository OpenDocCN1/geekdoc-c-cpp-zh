
### Figure 2.15 Subject-Level Risk Indicator Data Table

| Subject ID | Visit | Parameter | Result | Unit | Reference Range | Flag |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | | | | | | |

In Figure 2.15 on page 55, three and nine clinical sites were identified as having moderate and severe risk, respectively, for the Overall Risk Indicator based on the risk thresholds defined at the tail end of Table 2.5 on page 44. From the Site-Level Distributions tab (discussed below), we can easily determine the median value of this variable as 0.47148 from the summary table of the appropriate histogram. If interested, users can add an additional variable to the data table to calculate the exact percentage above or below this median value. For example, right-click on a blank column, select New Column, and name it Percentage Above the Overall Median. Right-click again and choose Formula, and use the formula editor to define this value as ((Overall Risk Indicator - Col Quantile(Overall Risk Indicator, 0.5)) / Col Quantile(Overall Risk Indicator, 0.5)) * 100. In addition, you can select sites based on the risk severity for further analysis by using the Select Rows Using Risk Indicator. This drill down allows you to select any combination of green, yellow, or red severities based on the variable selected in the Risk Indicator drill down. Selecting rows using this drill down, the cursor, or Rows > Rows Selection will highlight or emphasize these particular sites in the histograms and maps on the other site-level tabs. I’ll show some additional functionality of selection in Sections “2.4.2 Country-Level Risk” on page 66 and “2.4.3 Subject-Level Risk” on page 70

The Report Actions drill down will open a summary table containing the suggested actions by clinical site for any risk indicators displaying moderate or severe risk. For example, using Select Rows Using Risk Indicator to select the sites with severe risk for the Overall Risk Indicator provides the table in Figure 2.16 on page 57 when clicking Report Actions. This table shows the recommended actions for all moderate and severe risks for all risk indicators for these sites. Using Analyze > Distribution and choosing Study Site Identifier, Label and Recommended Action for Y, Columns can be used to collapse the table into a set of distinct actions (Figure 2.17 on page 58). Selecting a particular site, such as site 36, will highlight the Recommended Action histogram to show how many times an action was suggested. Alternatively, users may add a Local Data Filter through the red triangle menu and Script > Local Data Filter to subset histograms to particular sites or actions. An example is described in “2.4.1.2 Distributions” on page 60.

### Figure 2.16 Site Actions for Moderate or Severe Risk

| Study Site Identifier | Variable | Value | Label | Recommended Action |
|---|---|---|---|---|
| 1 | AVEREQ | 1.16 | Average Overdue Queries per Randomized Subject | Contact site principal investigator for overdue queries. |
| 2 | AVEREQ | 2.10 | Average Overdue Queries per Randomized Subject | Contact site principal investigator for overdue queries. |
| 3 | OVERALL | 1.288 | Overall Risk Indicator Adverse Events | Assess data remotely. Schedule onsite monitor visit. |
| 4 | OVERALL | 3.66 | Overall Risk Indicator Disposition | Access data remotely. Schedule onsite monitor visit. |
| 5 | OVERALL | 1.122 | Overall Risk Indicator Enrollment | Access data resources. Contact site coordinator. |
| 6 | OVERALL | 0.622 | Overall Risk Indicator Enrollment | Access data resources. Contact site coordinator. |
| 7 | AVEREQ | 1.429 | Average Overdue Queries per Randomized Subject | Contact site principal investigator for overdue queries. |
| 8 | OVERALL | 1.443 | Overall Risk Indicator | Access data remotely. Schedule onsite monitor visit. |
| 9 | OVERALL | 1.288 | Overall Risk Indicator Adverse Events | Assess data remotely. Schedule onsite monitor visit. |
| 10 | OVERALL | 2.288 | Overall Risk Indicator Disposition | Access data remotely. Schedule onsite monitor visit. |
| 11 | OVERALLM | 1.431 | Overall Risk Indicator Manually Entered | Schedule onsite monitor visit. |
| 12 | AVEREQ | 1.4 | Average Overdue Queries per Randomized Subject | Contact site principal investigator for overdue queries. |
| 13 | OVERALL | 3.4 | Overall Risk Indicator | Access data remotely. Schedule onsite monitor visit. |
| 14 | OVERALL | 1.682 | Overall Risk Indicator Adverse Events | Assess data remotely. Schedule onsite monitor visit. |
| 15 | OVERALL | 1.107 | Overall Risk Indicator Disposition | Access data remotely. Schedule onsite monitor visit. |
| 16 | OVERALL | 0.622 | Overall Risk Indicator Manually Entered | Schedule onsite monitor visit. |
| 17 | OVERALL | 0.662 | Overall Risk Indicator | Access data remotely. Schedule onsite monitor visit. |
| 18 | OVERALL | 1.282 | Overall Risk Indicator Disposition | Access data remotely. Schedule onsite monitor visit. |
| 19 | OVERALL | 0.669 | Overall Risk Indicator Enrollment | Access data resources. Contact site coordinator. |
| 20 | OVERALL | 0.669 | Overall Risk Indicator Enrollment | Access data resources. Contact site coordinator. |
| 21 | AVEREQ | 1.111 | Average Overdue Queries per Randomized Subject | Contact site principal investigator for overdue queries. |
| 22 | OVERALL | 0.721 | Overall Risk Indicator | Access data remotely. Schedule onsite monitor visit. |
| 23 | OVERALL | 1.288 | Overall Risk Indicator Adverse Events | Assess data remotely. Schedule onsite monitor visit. |
| 24 | OVERALL | 1.178 | Overall Risk Indicator Enrollment | Access data resources. Contact site coordinator. |
| 25 | OVERALLM | 0.752 | Overall Risk Indicator Manually Entered | Schedule onsite monitor visit. |
| 26 | AVEREQ | 1.375 | Average Overdue Queries per Randomized Subject | Contact site principal investigator for overdue queries. |
| 27 | OVERALL | 1.288 | Overall Risk Indicator Adverse Events | Assess data remotely. Schedule onsite monitor visit. |
| 28 | OVERALL | 0.633 | Overall Risk Indicator Adverse Events | Assess data remotely. Contact site principal investigator |
| 29 | OVERALL | 0.648 | Overall Risk Indicator Disposition | Access data remotely. Contact site principal investigator |
| 30 | OVERALL | 0.622 | Overall Risk Indicator Manually Entered | Schedule onsite monitor visit. |
| 31 | AVEREQ | 2.4 | Average Overdue Queries per Randomized Subject | Contact site principal investigator for overdue queries. |
| 32 | OVERALL | 0.778 | Overall Risk Indicator | Access data remotely. Schedule onsite monitor visit. |
| 33 | OVERALL | 0.752 | Overall Risk Indicator Adverse Events | Assess data remotely. Schedule onsite monitor visit. |
| 34 | OVERALL | 0.622 | Overall Risk Indicator Disposition | Access data remotely. Schedule onsite monitor visit. |
| 35 | OVERALL | 0.948 | Overall Risk Indicator Manually Entered | Schedule onsite monitor visit. |
| 36 | AVEREQ | 2 | Average Overdue Queries per Randomized Subject | Contact site principal investigator for overdue queries. |
| 37 | OVERALL | 2.288 | Overall Risk Indicator | Access data remotely. Schedule onsite monitor visit. |
| 38 | OVERALL | 2.288 | Overall Risk Indicator Adverse Events | Assess data remotely. Schedule onsite monitor visit. |
| 39 | OVERALL | 2.383 | Overall Risk Indicator Disposition | Access data remotely. Schedule onsite monitor visit. |
| 40 | OVERALL | 1.12 | Overall Risk Indicator Enrollment | Access data resources. Contact site coordinator. |
| 41 | OVERALL | 1.12 | Overall Risk Indicator Enrollment | Access data resources. Contact site coordinator. |
| 42 | AVEREQ | 0.833 | Average Overdue Queries per Randomized Subject | Contact site principal investigator for overdue queries. |
| 43 | OVERALL | 0.62 | Overall Risk Indicator | Access data remotely. Schedule onsite monitor visit. |
| 44 | OVERALL | 0.62 | Overall Risk Indicator Adverse Events | Assess data remotely. Schedule onsite monitor visit. |
| 45 | OVERALL | 1.445 | Overall Risk Indicator Disposition | Access data remotely. Schedule onsite monitor visit. |
| 46 | OVERALLM | 0.571 | Overall Risk Indicator Manually Entered | Schedule onsite monitor visit. |

When Site Active Date is supplied using Update Study Risk Data Set, the study team is able to calculate and compare enrollment at the clinical sites in two ways (Figure 2.18 on page 59). Expected Randomized is calculated at Weeks Active using a rate based on combining the enrollment performance of all sites together. Target Randomized is calculated based on the supplied target enrollment rate from the study dialog (default half-a-subject per week). Using the thresholds supplied in Default Risk Threshold, severity is determined for Observed Minus Expected Randomized or Observed Minus Target Randomized by comparing how far the difference in subjects is below the overall median for the sites. Examining over-performance for these variables is worthwhile to identify sites that could potentially enroll patients not meeting eligibility criteria.

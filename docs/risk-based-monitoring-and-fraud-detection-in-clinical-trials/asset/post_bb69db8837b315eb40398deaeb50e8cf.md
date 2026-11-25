
### Figure 2.8 Post-Import Study Risk Data Table

| # | Study Site Identifier | Country | Total Queries | Overdue Queries | Query Response Time | CRF Entry Response Time | Missing Pages | Computed Deviations |
|---|---|---|---|---|---|---|---|---|
| 1 | 01 | USA | 1020 | 111 | 20.990370438 | 3.220552009 | 55 | 11 |
| 2 | 02 | USA | 322 | 68 | 8.46534239 | 6.602138461 | 27 | 8 |
| 3 | 03 | ITA | 390 | 55 | 4.279920443 | 3.011253984 | 24 | 7 |
| 4 | 04 | FRA | 285 | 55 | 39.485126643 | 5.363466802 | 25 | 1 |
| 5 | 05 | ITA | 40 | 17 | 0.687924522 | 5.7768557692 | 5 | 4 |
| 6 | 06 | USA | 93 | 22 | 79.190547114 | 20.020370461 | 13 | 6 |
| 7 | 07 | DEU | 31 | 22 | 18.196222202 | 3.120210062 | 4 | 3 |
| 8 | 08 | GBR | 402 | 47 | 12.256180714 | 9.344497701 | 21 | 7 |
| 9 | 09 | CAN | 272 | 87 | 16.762846096 | 10.195021519 | 45 | 3 |
| 10 | 10 | USA | 207 | 37 | 8.531837065 | 2.897389126 | 14 | 5 |
| 11 | 11 | DEU | 240 | 19 | 6.182491174 | 10.897492829 | 14 | 3 |
| 12 | 12 | CAN | 861 | 153 | 10.736117733 | 0.3972567581 | 68 | 8 |
| 13 | 13 | USA | 619 | 81 | 14.396042465 | 17.540476098 | 33 | 6 |
| 14 | 14 | USA | 245 | 43 | 4.209569788 | 1.115852638 | 20 | 4 |
| 15 | 15 | DEU | 381 | 70 | 20.906579882 | 10.515935266 | 19 | 10 |
| 16 | 16 | CAN | 85 | 32 | 2.045392183 | 12.866208478 | 14 | 4 |
| 17 | 17 | FRA | 236 | 42 | 5.1312291727 | 5.9843420227 | 21 | 3 |
| 18 | 18 | DEU | 170 | 43 | 10.462122294 | 10.864262248 | 4 | 6 |
| 19 | 19 | CAN | 339 | 40 | 16.55520645 | 5.0952164177 | 30 | 4 |
| 20 | 20 | USA | 431 | 64 | 8.6243275932 | 11.217032026 | 17 | 2 |
| 21 | 21 | CHN | 300 | 69 | 8.464220695 | 8.136796579 | 17 | 5 |
| 22 | 22 | USA | 118 | 41 | 11.26892269 | 2.012700311 | 23 | 5 |
| 23 | 23 | DEU | 89 | 18 | 20.864620302 | 10.797210002 | 6 | 1 |
| 24 | 24 | CHE | 352 | 63 | 70.121406977 | 78.52820277 | 28 | 4 |
| 25 | 25 | CAN | 1027 | 151 | 15.071066987 | 19.74989846 | 82 | 6 |
| 26 | 26 | USA | 121 | 17 | 3.604204466 | 10.63820038 | 20 | 6 |
| 27 | 27 | USA | 36 | 24 | 12.027259801 | 3.300689334 | 3 | 4 |
| 28 | 28 | ITA | 62 | 20 | 21.384122385 | 10.792520743 | 8 | 1 |
| 29 | 29 | USA | 478 | 101 | 16.495320855 | 0.8756501591 | 48 | 7 |
| 30 | 30 | DEU | 111 | 37 | 26.10242164 | 3.714161956 | 8 | 4 |
| 31 | 31 | CHN | 72 | 32 | 38.201548230 | 5.3176955557 | 9 | 3 |
| 32 | 32 | USA | 104 | 36 | 2.9484694737 | 6.8126982604 | 10 | 1 |
| 33 | 33 | USA | 72 | 18 | 7.531826447 | 4.4653535849 | 8 | 6 |
| 34 | 34 | ESP | 246 | 50 | 7.310140044 | 0.6462409588 | 11 | 5 |
| 35 | 35 | USA | 193 | 52 | 4.7989798077 | 9.2855098057 | 24 | 4 |
| 36 | 36 | GBR | 639 | 91 | 11.542093177 | 16.437074022 | 53 | 6 |
| 37 | 37 | GBR | 344 | 46 | 14.070341356 | 10.651234135 | 14 | 5 |
| 38 | 38 | USA | 318 | 79 | 17.394492211 | 4.5228405436 | 33 | 4 |
| 39 | 39 | JPN | 333 | 54 | 10.507130727 | 5.392409967 | 21 | 2 |
| 40 | 40 | USA | 290 | 61 | 24.443796039 | 4.562624214 | 40 | 8 |

A few final notes about the importing and exporting process: First, any sites without a monitor assigned (i.e., Monitor is blank) will be exported to a JMP data table called Unassigned.jmp. This is true if only a handful or even all of the clinical sites are unassigned. Second, the importing process only updates values from the monitor tables that are not missing (i.e., not a dot). In other words, if value(s) in the values tables are missing (say, a monitor had insufficient time to calculate the number of missing pages on a given week), the previous values in the Study Risk Data Set will be kept as is after import in order to maintain the most recent data available for analysis. My final comments have to do with whether your company is using JMP Clinical as a desktop product (local mode) or in server mode, connecting to a SAS metadata server to access study data. When operating locally, each analyst will have his or her own version of the Study Risk Data Set to develop and maintain (similar to how each person needs to register studies individually). The monitor tables can be placed in a network folder that can be accessed by everyone; each person will need to perform the importing process. Anyone who connects to the server with JMP Clinical and has the appropriate study permissions will have immediate access to the updated Study Risk Data Set. Analyses using Risk-Based Monitoring can proceed with the knowledge that the Study Risk Data Set is up to date.

Table 2.2 on page 37 summarizes Monitor, Site Active Date, and the six predefined risk indicators and their corresponding averages that can be used to supplement the study database for RBM analysis and review. Details for additional variables added to the Study Risk Data Set are described below.

### Table 2.2 Risk Indicators from Supplemental Data

| Grouping | Variable | Details |
|---|---|---|
| Site Identifiers | Monitor | Name of the individual with primary oversight of the clinical site |
| Enrollment Metrics | Site Active Date | Date the site becomes capable to enroll patients. This date is required to generate many of the enrollment indicators |
| Manually Entered Site Metrics | Total Queries | Number of queries at the clinical site |
| | Average Queries per Randomized Subject | Total Queries / Randomized |
| | Queries per PatientWeek | Total Queries / PatientWeeks |
| | Overdue Queries | Number of overdue queries at the clinical site, based on some predefined turnaround time for resolution |
| | Overdue Queries per Randomized Subject | Overdue Queries / Randomized |
| | Overdue Queries per PatientWeek | Overdue Queries / PatientWeeks |
| | Query Response Time | The average query response time. Units are unimportant, but should be consistent for all sites |
| | CRF Entry Response Time | The average CRF entry response time. Units are unimportant, but should be consistent for all sites. |
| | Missing Pages | Number of missing pages out of those expected |
| | Average Missing Pages per Randomized Subject | Missing Pages / Randomized |
| | Missing Pages per PatientWeek | Missing Pages / PatientWeeks |
| | Computed Deviations | Number of computed protocol deviations |
| | Average Computed Deviations per Randomized Subject | Computed Deviations / Randomized |
| | Computed Deviations per PatientWeek | Computed Deviations / PatientWeeks |

Though JMP Clinical supplies six predefined risk indicators, it may be that other data are of interest and required for the RBM analysis. The user can add a new variable using the **Add Variable** drill down. Click this button, and add a new variable called **Computed Eligibility Violations**, for example (Figure 2.9 on page 38). This new variable will be added to the end of the data table.

### Figure 2.9 Add Variable Drill Down

![](img/18ac11667c06ef28be00500e68b70893_49_0.png)

Let's simulate some sample data for eligibility violations. Right-click on Computed Eligibility Violations in the data table and go to Formula > Random > Random Poisson. Fill in the value 15 for lambda and click OK (Figure 2.10 on page 40). The data table is now populated with some random values which we will assume are the frequencies of eligibility violations at the site, though a more appropriate simulated value would consider the number of subjects randomized at the clinical site (Figure 2.11 on page 41, uses Cols > Reorder Columns). Note that the random values you obtain may differ from those in Figure 2.11, which will cause some differences in later analyses of this variable. If you would prefer to match analyses exactly, you can enter the data manually from Figure 2.11 or download Computed Eligibility Violations.jmp from the companion website. Drag the data table onto the JMP Clinical starter menu to open, then copy and paste the Computed Eligibility Violations column into the Study Risk Data Set. Click Save Study Risk Data Set. For advanced users, it is only possible to set a seed to obtain the same set of randomly-generated values when scripting with Random Reset().

You only need to add a particular variable once to make it available for future studies. In other words, if I were to register a new study to JMP Clinical to perform RBM analysis and review, Computed Eligibility Violations would be available in the Study Risk Data Set upon first running Update Study Risk Data Set. Similar to the other six predefined risk indicators, if this (or any other) added variable is not relevant to the current study, you may simply ignore it.

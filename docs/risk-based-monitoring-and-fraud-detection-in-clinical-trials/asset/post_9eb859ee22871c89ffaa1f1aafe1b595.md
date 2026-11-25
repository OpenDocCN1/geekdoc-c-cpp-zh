
### Figure 2.17 Distributions of Site Actions

![](img/18ac11667c06ef28be00500e68b70893_69_0.png)

In "2.2.1.1 Risk Indicators from CDISC-Formatted Data Sets" on page 22, I indicated that it is possible to perform sensitivity analyses for data from the AE, DV, or IE data domains using the WHERE statements in the Risk-Based Monitoring dialog. To illustrate the use of these statements, let's perform an analysis where we limit the AEs to those that are of moderate or severe severity. For the Filter to Choose Adverse Events for RBM in the dialog, write the text AESEV in ("MODERATE", "SEVERE"). This will limit the analysis to moderate and severe AEs and provide us an opportunity to examine whether there is any under- or over-reporting of more severe events. Compare the results of Figure 2.19 on page 60 with those of Figure 2.4 on page 27. The large number of cells indicating severe risk could be interpreted as sites having large variability around the median of the AE risk indicators. Of course, any number of sensitivity analyses could be performed for adverse events, protocol deviations, or inclusion or exclusion criteria not met. This would require some understanding of the contents of the CDISC data tables; statisticians, programmers, and/or data managers from the study team can assist with variable names and values.

### Figure 2.18 Enrollment Risk Indicators

| | | Study Site Identifier | Country | Site Active Date | Weeks Active | Randomized per Week-Active | Expected Randomized | Observed Minus Expected Randomized | Target Randomized | Observed Minus Target Randomized |
|---|---|---|---|---|---|---|---|---|---|---|
| * | 1 01 | USA | USA | 24c5e1987 | 102.14 | 0.499 | 31 | 20 | 51 | 0 |
| * | 2 02 | USA | USA | 060c1e887 | 91.71 | 0.349 | 28 | 4 | 46 | -14 |
| * | 3 03 | USA | USA | 20d4a1987 | 87.71 | 0.348 | 28 | -5 | 46 | -17 |
| * | 4 04 | FRA | FRA | 20c4c1987 | 86.43 | 0.254 | 20 | -4 | 40 | -23 |
| * | 5 05 | ITA | ITA | 28b1e1988 | 84.14 | 0.059 | 26 | -21 | 42 | -27 |
| * | 6 06 | USA | USA | 64a1e1988 | 61.57 | 0.114 | 19 | -12 | 31 | -24 |
| * | 7 07 | CHN | CHN | 13d4a1988 | 68.71 | 0.270 | 21 | -18 | 34 | -29 |
| * | 8 08 | DEU | DEU | 05c2a1989 | 69.00 | 0.256 | 23 | -5 | 45 | -22 |
| * | 9 09 | CAN | CAN | 13c10c1987 | 99.43 | 0.402 | 30 | 10 | 50 | -10 |
| * | 10 10 | USA | USA | 11a1e1988 | 86.57 | 0.196 | 27 | -10 | 43 | -25 |
| * | 11 11 | DEU | DEU | 17a4e1988 | 59.71 | 0.268 | 18 | -2 | 39 | -14 |
| * | 12 12 | CAN | CAN | 16d4a1988 | 84.57 | 0.333 | 29 | 46 | 47 | 26 |
| * | 13 16 | USA | USA | 04a4e1988 | 74.57 | 0.523 | 23 | 16 | 37 | 2 |
| * | 14 17 | USA | USA | 27b4c1987 | 97.43 | 0.185 | 30 | -12 | 49 | -21 |
| * | 15 18 | JPN | JPN | 24a4e1988 | 71.71 | 0.307 | 22 | -4 | 36 | -14 |
| * | 16 19 | CAN | CAN | 04c4e1988 | 84.86 | 0.230 | 21 | -12 | 35 | -18 |
| * | 17 20 | FRA | FRA | 07a1e1988 | 65.43 | 0.275 | 20 | -4 | 33 | -15 |
| * | 18 21 | ESP | ESP | 10a4e1988 | 73.71 | 0.136 | 23 | -12 | 37 | -27 |
| * | 19 22 | CAN | CAN | 03a4e1988 | 79.14 | 0.291 | 24 | -1 | 40 | -17 |
| * | 20 23 | USA | USA | 02d4e1988 | 101.14 | 0.383 | 25 | 1 | 41 | -11 |
| * | 21 24 | CHN | CHN | 03a4e1988 | 79.14 | 0.265 | 24 | -3 | 40 | -19 |
| * | 22 25 | USA | USA | 05a4e1988 | 87.43 | 0.172 | 27 | -12 | 44 | -29 |
| * | 23 26 | DEU | DEU | 04a4e1989 | 35.29 | 0.227 | 11 | -3 | 18 | -10 |
| * | 24 27 | CAN | CAN | 22a4e1988 | 74.14 | 0.191 | 22 | -1 | 36 | -12 |
| * | 25 28 | CAN | CAN | 14a4e1987 | 74.86 | 0.786 | 29 | 45 | 47 | 27 |
| * | 26 29 | USA | USA | 13b4e1988 | 59.43 | 0.202 | 18 | -6 | 30 | -18 |
| * | 27 30 | USA | USA | 16a4e1988 | 42.29 | 0.118 | 13 | -8 | 21 | -16 |
| * | 28 31 | ITA | ITA | 25a4e1988 | 76.00 | 0.406 | 22 | 18 | 26 | -36 |
| * | 29 32 | USA | USA | 16d4e1988 | 66.86 | 0.543 | 25 | 28 | 41 | 4 |
| * | 30 33 | USA | USA | 03a4e1988 | 66.00 | 0.136 | 20 | -11 | 33 | -24 |
| * | 31 34 | CHN | CHN | 22a4e1988 | 41.43 | 0.169 | 13 | -6 | 21 | -14 |
| * | 32 35 | USA | USA | 07a4e1988 | 69.86 | 0.115 | 21 | -13 | 35 | -27 |
| * | 33 36 | USA | USA | 11a4e1988 | 66.00 | 0.404 | 28 | 14 | 32 | -36 |
| * | 34 37 | ESP | ESP | 13c4e1987 | 90.71 | 0.143 | 28 | -15 | 45 | -32 |
| * | 35 39 | USA | USA | 29a4e1988 | 53.57 | 0.317 | 16 | 1 | 27 | -10 |
| * | 36 40 | GBR | GBR | 20a4e1988 | 39.29 | 0.481 | 18 | 20 | 39 | 8 |
| * | 37 41 | GBR | GBR | 29a4e1988 | 31.00 | 0.432 | 12 | 3 | 16 | -16 |
| * | 38 44 | USA | USA | 30a4e1988 | 62.14 | 0.611 | 19 | 19 | 31 | 7 |
| * | 39 45 | JPN | JPN | 18c5e1988 | 50.71 | 0.414 | 16 | 5 | 25 | -4 |
| * | 40 46 | USA | USA | 31a4e1988 | 53.29 | 0.601 | 16 | 18 | 27 | 5 |

One last important feature to highlight for the Site-Level Risk Indicator tab involves the ability for users to make and save notes at the site level using the Add Notes and View Notes drill downs. These particular drill downs are described in detail in Section 6.4 and can be used to create notes at the analysis, patient, or record level. In Risk-Based Monitoring, you can create date-time-stamped notes for clinical sites to remind yourself of any important details that may be pertinent to future analyses or for mention in the clinical study report. To add a note for one or more sites, select the rows of interest and click Add Notes. Once you click OK, the note is saved to a database to be retrieved at a later time. Any available notes can be accessed by selecting the relevant sites and clicking View Notes. For example, use Select Rows Using Risk Indicator to select sites where the Overall Risk Indicator is severe (red). Click Add Notes and enter some text (Figure 2.20 on page 61). Click OK to save the note. With the same set of sites selected, clicking View Notes will open a data table of all the available notes for these sites. Though a single note was entered, a separate note record was entered for each of the selected clinical sites.

### Figure 2.19 Risk Indicators for Moderate and Severe Adverse Events

| | Study Site Identifier | Country | Total AEs on Study | Average AEs per Randomized Subject | AEs per Patient/Week | Total SAEs on Study | Average SAEs per Randomized Subject | SAEs per Patient/Week |
|---|---|---|---|---|---|---|---|---|
| | 1 01 | USA | 277 | 5.43 | 3.14 | 51 | 1.00 | 0.58 |
| | 2 02 | USA | 44 | 1.38 | 0.75 | 13 | 0.41 | 0.22 |
| | 3 03 | USA | 72 | 3.13 | 1.94 | 10 | 0.43 | 0.27 |
| | 4 04 | FRA | 106 | 4.08 | 2.23 | 25 | 0.96 | 0.53 |
| | 5 05 | ITA | 29 | 5.80 | 4.41 | 3 | 0.60 | 0.46 |
| | 6 06 | USA | 59 | 8.43 | 5.43 | 15 | 2.14 | 1.38 |
| | 7 07 | CAN | 36 | 2.39 | 0.84 | 4 | 0.69 | 0.46 |
| | 8 08 | GBR | 157 | 5.83 | 3.83 | 36 | 1.57 | 0.88 |
| | 9 09 | CAN | 104 | 2.60 | 1.75 | 22 | 0.55 | 0.37 |
| | 10 10 | USA | 58 | 3.41 | 2.03 | 20 | 1.18 | 0.70 |
| | 11 12 | DEU | 71 | 4.44 | 2.66 | 17 | 1.06 | 0.64 |
| | 12 14 | CAN | 160 | 2.13 | 1.23 | 29 | 0.39 | 0.22 |
| | 13 16 | USA | 61 | 5.56 | 3.08 | 5 | 1.33 | 0.86 |
| | 14 17 | USA | 103 | 5.72 | 3.29 | 25 | 1.39 | 0.80 |
| | 15 18 | JPN | 41 | 1.86 | 1.07 | 8 | 0.36 | 0.21 |
| | 16 19 | CAN | 16 | 1.78 | 1.14 | 5 | 0.56 | 0.36 |
| | 17 20 | FRA | 32 | 1.78 | 1.06 | 12 | 0.67 | 0.40 |
| | 18 21 | ESP | 58 | 5.80 | 3.01 | 13 | 1.30 | 0.67 |
| | 19 22 | CAN | 124 | 5.14 | 2.39 | 35 | 2.39 | 1.15 |
| | 20 23 | USA | 114 | 3.93 | 2.51 | 17 | 0.59 | 0.37 |
| | 21 24 | CHN | 63 | 3.00 | 1.91 | 10 | 0.48 | 0.30 |
| | 22 25 | USA | 94 | 6.27 | 3.68 | 19 | 1.27 | 0.74 |
| | 23 26 | DEU | 15 | 1.88 | 1.06 | 2 | 0.25 | 0.14 |
| | 24 27 | CHE | 80 | 3.33 | 1.83 | 20 | 0.83 | 0.46 |
| | 25 28 | CAN | 329 | 4.45 | 2.37 | 68 | 0.92 | 0.49 |
| | 26 29 | USA | 40 | 3.33 | 1.88 | 17 | 1.42 | 0.87 |
| | 27 30 | USA | 3 | 0.60 | 0.36 | 1 | 0.20 | 0.12 |
| | 28 31 | ITA | 15 | 3.00 | 3.50 | 5 | 1.00 | 1.17 |
| | 29 32 | USA | 215 | 4.78 | 2.77 | 42 | 0.93 | 0.54 |
| | 30 33 | USA | 27 | 3.00 | 2.01 | 6 | 0.67 | 0.45 |
| | 31 34 | CHN | 41 | 5.86 | 3.34 | 16 | 2.29 | 1.38 |
| | 32 35 | USA | 41 | 3.73 | 2.88 | 5 | 0.95 | 0.85 |
| | 33 36 | USA | 25 | 4.17 | 2.16 | 1 | 0.17 | 0.09 |
| | 34 37 | ESP | 37 | 2.85 | 1.61 | 3 | 0.23 | 0.13 |
| | 35 39 | USA | 60 | 3.53 | 2.59 | 16 | 0.94 | 0.69 |
| | 36 40 | GBR | 55 | 1.45 | 0.83 | 16 | 0.42 | 0.24 |
| | 37 42 | GBR | 54 | 2.70 | 1.62 | 13 | 0.65 | 0.39 |
| | 38 44 | USA | 150 | 3.95 | 2.33 | 20 | 0.53 | 0.31 |
| | 39 45 | JPN | 34 | 1.14 | 0.78 | 1 | 0.03 | 0.03 |
| | 40 46 | USA | 138 | 1.51 | 2.46 | 17 | 0.32 | 0.26 |

## 2.4.1.2 Distributions

The Site-Level Distributions tab displays histograms and box plots for a majority of the available risk indicators (Figure 2.21 on page 62). Here the analyst can determine the distributions of the risk indicators, identify any outliers (colored according to the Risk Indicator drill down), and review quantiles and summary statistics. For example, while nine centers are considered to have

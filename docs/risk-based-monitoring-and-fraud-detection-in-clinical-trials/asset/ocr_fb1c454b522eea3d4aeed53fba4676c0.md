Total and Overdue Queries, Missing Pages and Computed Deviations and Eligibility Violations to the column drop zone (Figure 3.33 on page 121). This provides the sum of these variables across all 40 clinical sites. To get the average of CRF Entry Response Time and Query Response Time, first drag the summary statistic Mean just past the last column to create a Mean column (Figure 3.34 on page 122).

# Figure 3.34 Adding Columns for Means

| Randomized Sum | Total Queries Sum | Overdue Queries Sum | Missing Pages Sum | Computed Deviations Sum | Computed Eligibility Violations Sum |
|---|---|---|---|---|---|
| Sum | 906 | 7565 | 485 | 29 | 163 | 589 |

Now drag CRF Entry Response Time and Query Response Time to this mean column to compute the averages across the 40 sites. Finally, drag Monitor to the first blank column to produce sums and averages within each monitor (Figure 3.35 on page 122). Click Done to finish the table. Go to the red triangle, then Script > Save Script to Script Window. This script can be used to create a monitor-level data table Add-In (Example Code 3.4 on page 122). Script for Monitors.jsl is available from the companion site. In this script, I use the Tabulate call I just created with the addition of <<Make Into Data Table( Output Table( "Monitor Summary" )) to output the data into a data table named Monitor Summary. The table << Close Window closes the Tabulate output window once the data table is created. The line dtm = Data Table( "Monitor Summary" ) creates a reference to more easily refer to our new data table. Subsequent lines should look familiar from previous examples: We create two risk indicators for queries and use Distribution to summarize them. Notice here we use the Name function when referring to some of the variables. This is necessary to mask the parentheses so they are not interpreted as part of a formula. Any number of analyses is possible; users are encouraged to modify the Script for Monitors.jsl to add summary figures prior to creating their own Add-In (Figure 3.36 on page 123).

# Figure 3.35 Manually Entered Risk Indicators at the Monitor Level

| Monitor | Randomized Sum | Total Queries Sum | Overdue Queries Sum | Missing Pages Sum | Computed Deviations Sum | Computed Eligibility Violations Sum | Query Response Time Mean | CRF Entry Response Time Mean |
|---|---|---|---|---|---|---|---|---|
| Monitor A | 131 | 1119 | 48 | 1 | 13 | 58 | 5.840 | 3.951 |
| Monitor B | 136 | 1325 | 76 | 1 | 13 | 40 | 5.674 | 3.780 |
| Monitor C | 69 | 417 | 26 | 3 | 16 | 46 | 4.419 | 1.529 |
| Monitor D | 94 | 221 | 39 | 1 | 8 | 44 | 3.951 | 0.701 |
| Monitor E | 57 | 504 | 33 | 1 | 12 | 47 | 4.645 | 2.416 |
| Monitor F | 79 | 412 | 32 | 3 | 17 | 41 | 10.289 | 2.894 |
| Monitor G | 91 | 1207 | 39 | 0 | 10 | 61 | 5.894 | 0.897 |
| Monitor H | 34 | 247 | 37 | 3 | 8 | 54 | 5.933 | 0.837 |
| Monitor I | 91 | 702 | 56 | 2 | 16 | 77 | 8.306 | 4.922 |
| Monitor J | 81 | 722 | 39 | 1 | 14 | 65 | 5.064 | 0.644 |
| Monitor K | 33 | 756 | 45 | 2 | 10 | 37 | 6.382 | 6.294 |
| Monitor L | 43 | 451 | 32 | 1 | 10 | 39 | 4.297 | 4.954 |

# Example Code 3.4 Script to Create Data Table and Analysis at the Monitor Level

```
Names Default To Here( 1 );
dt = Current Data Table();
```
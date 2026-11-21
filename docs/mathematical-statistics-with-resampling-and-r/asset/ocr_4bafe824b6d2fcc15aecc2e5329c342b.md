| Carrier | Delayed More Than 30 Min? | | |
|---|---|---|---|
| | No | Yes | Total |
| American Airlines | 2513 | 393 | 2906 |
| United Airlines | 919 | 204 | 1123 |

For the flight delays data set, although we can inspect the distribution of the lengths of the delays with a table by partitioning the values into nonoverlapping intervals (Table 2.3), a visual representation is often more informative.

A histogram representing Table 2.3 is shown in Figure 2.2. Note that the height of each bar reflects the frequency of flights whose delays fall in the corresponding interval. For example, 722 flights departed on time or earlier than scheduled, while 249 flights were delayed by at most 50 min. Some software will give users the option to create bar heights equal to proportions or percentages.

We describe this distribution as right skewed. Most of the flights departed on time (or we early) and the counts of late departures decrease as time increases.

Average January temperatures in the state of Washington follow a left-skewed distribution (Figure 2.3); in most years, average temperature fell in the 30–35 °F interval, and the number of years in which temperatures were less than 30 °F decreases as temperature decreases.

**Remark** The exact choice of subintervals to use is discretionary. Different software packages utilize various algorithms for determining the length of the subintervals; also, some software packages may use subintervals of the form [a, b) instead of (a, b]. ||

For small data sets, a dot plot is an easy graph to create by hand. A dot represents one observation and is placed above the value it represents. The number of dots in a column represents the frequency of that value.

The dot plot for the data 4, 4.5, 4.5, 5, 5, 5, 6, 6, 6.5, 7, 7, 7 is shown in Figure 2.4.

| Time Interval | Number of Flights |
|---|---|
| (-50, 0] | 722 |
| (0, 50] | 249 |
| (50, 100] | 86 |
| (100, 150] | 39 |
| (150, 200] | 14 |
| (200, 250] | 7 |
| (250, 300] | 3 |
| (350, 400] | 2 |
| (400, 450] | 1 |
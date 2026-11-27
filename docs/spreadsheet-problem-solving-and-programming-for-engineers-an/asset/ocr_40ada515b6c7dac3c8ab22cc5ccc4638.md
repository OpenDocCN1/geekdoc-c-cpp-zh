| Bin | Bin Center | Frequency |
|---|---|---|
| 604 | 622.5 | 0 |
| 651 | 677.5 | 1 |
| 678 | 722.5 | 0 |
| 725 | 772.5 | 7 |
| 79 | 77.5 | 17 |
| 80 | 82.5 | 37 |
| 86 | 87.5 | 14 |
| 90 | 92.5 | 94 |
| 92 | 97.5 | 156 |
| 95 | 102.5 | 156 |
| 1051 | 107.5 | 176 |
| 1101 | 112.5 | 159 |
| 116 | 117.5 | 56 |
| 120 | 122.5 | 36 |
| 1251 | 127.5 | 16 |
| 1281 | 132.5 | 4 |
| 1301 | 137.5 | 2 |
| More | | 0 |

![](bbox=[0.38, 0.09, 0.87, 0.33])

# FIGURE 8.15 Use of bin centers for bar labels with bar chart with improved format.

There are several ways to improve the appearance and meaning of the histogram chart. One is to label the bars by the centers of the bins. Figure 8.15 shows this and the resulting chart, which has been reformatted significantly to make it more presentable. The bin centers shown are calculated with formulas based on the bin values. These are used to replace the previous labels via the Chart Design << Select Data >> Edit Horizontal Axis Labels. The bars have been widened to occupy the entire interval using Format Data Series >> Series Options << Gap Width = 0, and a pattern fill has been employed for the bars.

An interesting aspect of the histogram chart is its comparison to a theoretical distribution. Of course, in our example, we expect close agreement. To carry this out, we want to compute the number of items that would occur in each bin interval given the normal distribution. To do this, we need estimates of the mean and standard deviation, and we take these as the average and sample standard deviation, respectively. Using the NORM.DIST function, we can calculate the probability for a bin and scale that up by the number of items in our data set. Figure 8.16 shows

| M | N | O | P | Q | R |
|---|---|---|---|---|---|
| 2 | Bin | Bin Center | Frequency | Prob | Normal |
| 3 | 40 | 40.5 | 0 | 0 | 0.5 |
| 4 | 45 | 65.5 | 1 | 0.2 | 0.7 |
| 5 | 70 | 70.5 | 7 | 0.5 | 0.5 |
| 6 | 75 | 75.5 | 7 | 0.5 | 0.5 |
| 7 | 80 | 80.5 | 17 | 0.6 | 0.7 |
| 8 | 85 | 85.5 | 36 | 0.7 | 0.7 |
| 9 | 90 | 90.5 | 94 | 0.7 | 0.7 |
| 10 | 95 | 95.5 | 156 | 0.7 | 0.7 |
| 11 | 100 | 100.5 | 156 | 0.7 | 0.7 |
| 12 | 105 | 105.5 | 176 | 0.7 | 0.7 |
| 13 | 110 | 110.5 | 159 | 0.7 | 0.7 |
| 14 | 115 | 115.5 | 56 | 0.7 | 0.7 |
| 15 | 120 | 120.5 | 36 | 0.7 | 0.7 |
| 16 | 125 | 125.5 | 16 | 0.7 | 0.7 |
| 17 | 130 | 130.5 | 4 | 0.7 | 0.7 |
| 18 | 135 | 135.5 | 2 | 0.7 | 0.7 |
| 19 | More | | | | |

![](bbox=[0.5, 0.69, 0.88, 0.88])

# FIGURE 8.16 Adding normal distribution predictions to the histogram data chart.
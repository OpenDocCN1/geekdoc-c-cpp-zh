# 2.2.3 Shape

To describe the shape of a data set, we may use skewness and kurtosis (see page 28.) However, more common and intuitive is to use the *five-number summary*: the minimum, first quartile, median, third quartile, and maximum value.

**Example 2.4** Consider the 15 numbers 9 10, 11, 11, 12, 14, 16, 17, 19, 21, 25, 31, 32, 41, 61. The median is 17. Now, find the median of the numbers less than or equal to 17. This will be the first quartile $Q_1 = 11.5$. The median of the numbers greater than or equal to 17 is the third quartile $Q_3 = 28$. Thus, the five-number summary is 9, 11.5, 17, 28, 31.

**Remark** Different software packages use different algorithms for computing quartiles, so do not be alarmed if your results do not match exactly.

# 2.3 BOXPLOTS

A boxplot is a type of graph that can be used to visualize the five-number summary of a set of numeric values.

**Example 2.5** Consider the following set of 21 values (Table 2.4).

**TABLE 2.4 A Set of 21 Data Values**

| 5 | 6 | 6 | 8 | 9 | 11 | 11 |
|---|---|---|---|---|---|---|
| 14 | 17 | 17 | 19 | 20 | 21 | 21 |
| 22 | 23 | 24 | 32 | 40 | 43 | 49 |

The five-number summary for this data is 5, 11, 19, 23, 48 and the interquartile range is 23–11 = 12. The corresponding boxplot is shown in Figure 2.5.

# To create a boxplot

+   - Draw a box with the bottom placed at the first quartile and the top placed at the third quartile. Draw a line through the box at the median.
+   - Compute the number $Q_3 + 1.5 \times \text{IQR}$, called the *upper fence*, and then place a cap at the largest observation that is less than or equal to this number.
+   - Similarly, compute the *lower fence*, $Q_1 - 1.5 \times \text{IQR}$, and place a cap at the smallest observation that is greater than or equal to this number.
+   - Extend *whiskers* from the edge of the box to the caps.
+   - The observations that fall outside the caps will be considered *outliers* and separate points are drawn to indicate these values.
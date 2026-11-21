
| Carrier | Delayed More Than 30 Min? | | |
|---|---|---|---|
| | No | Yes | Total |
| American Airlines | 2513 | 393 | 2906 |
| United Airlines | 919 | 204 | 1123 |

For the flight delays data set, although we can inspect the distribution of the lengths of the delays with a table by partitioning the values into nonoverlapping intervals (Table 2.3), a visual representation is often more informative.

A histogram representing Table 2.3 is shown in Figure 2.2. Note that the height of each bar reflects the frequency of flights whose delays fall in the corresponding interval. For example, 722 flights departed on time or earlier than scheduled, while 249 flights were delayed by at most 50 min. Some software will give users the option to create bar heights equal to proportions or percentages.

We describe this distribution as right skewed. Most of the flights departed on time (or were early) and the counts of late departures decrease as time increases.

Average January temperatures in the state of Washington follow a left-skewed distribution (Figure 2.3); in most years, average temperature fell in the 30–35 °F interval, and the number of years in which temperatures were less than 30 °F decreases as temperature decreases.

**Remark** The exact choice of subintervals to use is discretionary. Different software packages utilize various algorithms for determining the length of the subintervals; also, some software packages may use subintervals of the form [a, b) instead of (a, b].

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

![](img/8b39554766b5ae2263c68dd2c62fa4d6_31_0.png)

FIGURE 2.2 Histogram of lengths of flight delays for United Airlines. The distribution is right skewed.

## 2.2 NUMERIC SUMMARIES

It is often useful to have numerical descriptions of variables. Unfortunately, the old adage “a picture is worth a thousand words” cuts both ways—doing without a picture limits what we can say without thousands of words. So we focus on key characteristics—center, spread, and sometimes shape.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_31_1.png)

FIGURE 2.3 Histogram of average January temperatures in Washington state (1895–1999). The distribution is left skewed.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_32_0.png)

FIGURE 2.4 Example of a dot plot.

### 2.2.1 Center

First consider center. By eyeballing the histogram (Figure 2.2) of flight delay times, we might put the center around 0. Two statistics commonly used to describe the center of a variable include the mean and median. If x1, x2, ..., xn are n data values, then the mean is

$$ \bar{x} = \frac{1}{n} \sum_{i=1}^n x_i. $$

The median is the middle value in a sorted arrangement of the values; that is, half the values are less than or equal to the median and half are greater. If y1 <= y2 <= ... <= yn denotes a sorted list of values and n is odd, the median is the middle value y(n+1)/2. If n is even, then the median is the average of the two middle values, (1/2)(yn/2 + y(n/2+1)).

A compromise between the mean and the median is a trimmed mean. The mean is the average of all observations, while the median is the average of the middle one or two observations. For a 25% trimmed mean, for example, you sort the data, omit 25% of the observations on each side, and take the mean of the remaining middle 50% of the observations. The 25% trimmed mean is also known as midmean.

Example 2.1 The mean of the 12 values 1, 3, 3, 4, 4, 7, 8, 10, 14, 21, 24, 26 is 10.42, the median is the average of the sixth and seventh values, (7 + 8)/2 = 7.5, and the midmean is the average of fourth through ninth values, 7.83.

The mean of the 15 values 1, 3, 3, 4, 4, 7, 8, 10, 14, 21, 24, 28, 30, 34 is 14.73, the median is the 8th value, 10, and the midmean is the average of the 4th through 12th values, 13.33.

Example 2.2 The mean length of a departure delay for United Airlines was 15.9831 min. The median length of a departure delay was -1.00 min; that is, half of the flights left more than 1 min earlier than their scheduled departure time.

**Remark** Software may differ in how it calculates trimmed means. In R, mean(x, trim = 0.25) rounds 0.25n down; thus, for n = 15, three observations are omitted.

### 2.2.2 Spread

To describe spread, three common choices are the range, the interquartile range, and the standard deviation.

The range is the difference between the largest and smallest values.

The interquartile range (IQR) is the difference between the third and the first quartiles. It gives a better measure of the center of the data than does the range and is not sensitive to outliers.

The sample standard deviation, or standard deviation, is

s = \sqrt{\frac{1}{n-1} \sum_{i=1}^n (x_i - \bar{x})^2}. (2.1)

To motivate the standard deviation, we begin with a less common measure of spread, the mean absolute deviation (MAD), (1/n) \sum_{i=1}^n |x_i - \bar{x}|. This is the average distance from the mean and is a natural measure of spread. In contrast, the standard deviation is roughly the average squared distance from the mean, followed by a square root; the combination is roughly equal to the MAD, though usually a bit larger. The standard deviation tends to have better statistical properties.

There are a couple of versions of standard deviation. The population standard deviation is the square root of the population variance, which is the average of the squared distances from the mean, (1/n) \sum_{i=1}^n (x_i - \bar{x})^2. The sample variance is similar but with a divisor of n - 1,

s^2 = \frac{1}{n-1} \sum_{i=1}^n (x_i - \bar{x})^2. (2.2)

and the sample standard deviation is its square root. The population versions are appropriate when the data are the whole population. When the data are a sample from a larger population, we use the sample versions; in this case, the population versions tend to be too small—we are biased; we will return to this point in Section 6.3.1. For n large, there is little practical difference between using n - 1 or n.

Example 2.3 The standard deviation of the departure delay times for United Airlines flights is 45.119 min. Since the observations represent a population (we compiled all United Airlines flights for the months of May and June), we use the definition with the 1/n term rather than the 1/(n - 1) term. Using Equation 2.1 gives 45.139.

### 2.2.3 Shape

To describe the shape of a data set, we may use skewness and kurtosis (see page 28). However, more common and intuitive is to use the *five-number summary*: the minimum, first quartile, median, third quartile, and maximum value.

**Example 2.4** Consider the 15 numbers 9, 10, 11, 11, 12, 14, 16, 17, 19, 21, 25, 31, 32, 41, 61. The median is 17. Now, find the median of the numbers less than or equal to 17. This will be the first quartile $Q_1 = 11.5$. The median of the numbers greater than or equal to 17 is the third quartile $Q_3 = 28$. Thus, the five-number summary is 9, 11.5, 17, 28, 31.

**Remark** Different software packages use different algorithms for computing quartiles, so do not be alarmed if your results do not match exactly.

## 2.3 BOXPLOTS

A boxplot is a type of graph that can be used to visualize the five-number summary of a set of numeric values.

**Example 2.5** Consider the following set of 21 values (Table 2.4).

**TABLE 2.4 A Set of 21 Data Values**

| 5 | 6 | 6 | 8 | 9 | 11 | 11 |
|---|---|---|---|---|---|---|
| 14 | 17 | 17 | 19 | 20 | 21 | 21 |
| 22 | 23 | 24 | 32 | 40 | 43 | 49 |

The five-number summary for this data is 5, 11, 19, 23, 48 and the interquartile range is 23–11 = 12. The corresponding boxplot is shown in Figure 2.5.

### To create a boxplot

- Draw a box with the bottom placed at the first quartile and the top placed at the third quartile. Draw a line through the box at the median.
- Compute the number $Q_3 + 1.5 \times \text{IQR}$, called the *upper fence*, and then place a cap at the largest observation that is less than or equal to this number.
- Similarly, compute the *lower fence*, $Q_1 - 1.5 \times \text{IQR}$, and place a cap at the smallest observation that is greater than or equal to this number.
- Extend *whiskers* from the edge of the box to the caps.
- The observations that fall outside the caps will be considered *outliers* and separate points are drawn to indicate these values.

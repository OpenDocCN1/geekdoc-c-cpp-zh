
## 8 Applied Statistics

### CHAPTER OBJECTIVES

- Be able to activate the Analysis Toolpak Data Analysis add-ins for statistical calculations
- Use built-in statistical functions and the Descriptive Statistics tool to characterize a data set
- Learn about statistical distributions and Excel's built-in functions along with random number generation using the Data Analysis tool
- Be able to implement typical statistical hypothesis tests and interpret their results
- Learn how to fit models to data with linear regression techniques using the Data Analysis regression tool
- Be able to employ the Solver to carry out nonlinear regression
- See how Excel's Trendline feature can be used for fitting empirical models

Although there are many capable software packages dedicated to applied statistics, most of them require purchase or annual license fees. An exception is the open-source R package, but that requires coding, which is not attractive to some users. Many of the day-to-day statistical calculations can be accomplished with Excel, which provides both built-in functions and the Analysis Toolpak add-in. Although the purpose of this chapter is not to teach applied statistics in depth, we will introduce common statistical calculations and how they can be implemented efficiently on the spreadsheet.

Most engineers and scientists have basic knowledge of probability and applied statistics but are not experts. Statistical calculations and their interpretation are particularly susceptible to misinterpretation. Many results are generated automatically, and care must be taken in reaching conclusions based on these as if the computer is an infallible black box. In this chapter, we will emphasize common applications of Excel to obtain statistical results and correct, cautious interpretation.

After reviewing how to install and activate the Analysis Toolpak add-ins, we introduce the use of Excel’s built-in statistical functions for descriptive statistics, which generate live results, and compare these to the Descriptive Statistics tool, which provides fixed output on the spreadsheet. At this point, we introduce common statistical distributions, their built-in supporting functions, and the ability to generate random numbers according to the uniform and normal distributions using the Data Analysis tool.

Making claims based on data is an important activity for engineers and scientists. We introduce several, common hypothesis tests for this purpose, contrasting again built-in functions with Data Analysis tools. Following this, we move on to fitting models to data with regression analysis. Here, we include the use of the Trendline tool and point out its limitations. Again, there is a comparison with on-sheet live calculations using built-in functions, including the vector-matrix collection, and the Data Analysis Regression tool. Finally, we introduce how to build models with stepwise regression and assessing model adequacy.

To use the Data Analysis tools, you have to activate the Analysis Toolpak as an add-in. This is accomplished with the Add-Ins dialog box, which is available via File ➜ Options ➜ Add-ins ➜ Go... or the shortcut Alt+T+I. In the Add-ins dialog box, you should ensure that the Analysis Toolpak is checked, then click OK. Since we will use the Analysis Toolpak - VBA add-in later, you might as well activate that too.

To confirm the activation of the Analysis Toolpak, you can check the Analyze group on the Data tab of the Ribbon and see the Data Analysis listed.

### 8.1 DESCRIPTIVE STATISTICS

At the heart of statistics are the concepts of the population and a sample, which are illustrated in Figure 8.1. The population may be finite or infinite. A finite population has a countable number of members, such as a census, whereas, an infinite population is typically a continuous property, such as temperature or pressure. Practical observations can convert an infinite population into a finite one. For example, if we are measuring temperature over a range from 0°C to 100°C with an instrument with a resolution of 0.1°C, there would only be 1,000 possible values. This is therefore finite. However, if the number of values is large, it will be a good approximation to an infinite population.

A statistical sample is a set of individual observations from within a population to estimate characteristics of the entire population. The number of items in

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_237_0.png)

FIGURE 8.1 The population and a sample data set obtained through observation.

the data set, n, is called the sample size. Generally, the greater is n, the better we are able to characterize the population. However, making measurements can be costly and take time, so there is a tradeoff. Also, the nature of the population may change with time, called being nonstationary, making it difficult to obtain an adequate snapshot with the data set if it takes too long to obtain the observations.

If we are making measurements over a narrow range, the resolution of our instrument may be limiting. For example, if relative humidity varies from 30% to 35%, and our gauge has a resolution of 0.5%, our data set will have only 11 distinct values. If we require a finer resolution, we may need to purchase a humidistat that costs ten times more than our current instrument.

When it comes to measurement, apart from resolution, there is the issue of accuracy. Accuracy is the ability to measure truth and is judged by comparison to an established standard. Instrument vendors will often certify accuracy by quantifying inaccuracy based on calibration to a standard. There are secondary standards available that have been calibrated against the primary standards. The difference between the expected value and the standard is sometimes called bias.

Data sets can be the measurement of a single quantity or simultaneous measurements of two or more different quantities. There are many characteristics of measured data, but two of the most important are central tendency and dispersion. We assume here that the items in a data set vary. There are different ways to characterize these concepts. One way is graphically with several types of plots: dot diagrams, stem-and-leaf charts, histogram charts, and scatter plots among them.

We will describe the latter two later in this chapter. An example dot diagram is shown in Figure 8.2. You will notice that the dots are positioned on a horizontal axis according to their value and stacked where there are repeated values. For many scenarios, there will be a clustering of dots around a central value and fewer dispersed values away from the center.

For a set of n measurements, there are three common measures of central value: arithmetic average, median, and mode. We are familiar with the arithmetic average: the sum the n sample values and divide by n. The median is the middle value obtained by sorting the data set. If n is even, the median is the average of the two middle values. The mode is the value in the data set that occurs most frequently. The mode is more relevant for larger data sets.

An example data set shown in Figure 8.3 contains 25 measurements (in grams) of commercial sugar packets. The resolution of measurement for this example is 0.1 g. On the right, the measurements are sorted in ascending order and the median and mode are noted. The computation of the average is shown using

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_238_0.png)

FIGURE 8.2 Example dot diagram.

| | A | B | C | D | E |
|---|---|---|---|---|---|
| 2 | 2.68 | 2.87 | 2.80 | 2.88 | 2.58 |
| 3 | 3.09 | 3.05 | 2.93 | 2.70 | 2.97 |
| 4 | 2.88 | 3.07 | 2.68 | 2.85 | 2.85 |
| 5 | 2.77 | 2.94 | 2.98 | 2.92 | 2.97 |
| 6 | 3.02 | 2.83 | 2.72 | 2.92 | |
| 7 | | | | wt. in grams | |

| K |
|---|
| 2 | 2.58 |
| 3 | 2.60 |
| 4 | 2.68 |
| 5 | 2.70 |
| 6 | 2.72 |
| 7 | 2.77 |
| 8 | 2.80 |
| 9 | 2.80 |
| 10 | 2.82 |
| 11 | 2.83 |
| 12 | 2.85 |
| 13 | 2.87 |
| 14 | 2.88 |
| 15 | 2.88 |
| 16 | 2.92 |
| 17 | 2.93 |
| 18 | 2.94 |
| 19 | 2.95 |
| 20 | 2.97 |
| 21 | 2.98 |
| 22 | 2.98 |
| 23 | 3.02 |
| 24 | 3.05 |
| 25 | 3.07 |
| 26 | 3.09 |

| | A | B |
|---|---|---|
| 8 | n | 25 |
| 9 | sum | 71.75 |
| 10 | avg | 2.87 |
| 13 | AVERAGE | 2.87 |
| 14 | MEDIAN | 2.88 |
| 15 | MODE | 2.88 |

| | A | B |
|---|---|---|
| 8 | n | =COUNT(wt) |
| 9 | sum | =SUM(wt) |
| 10 | avg | =sum/n |
| 13 | AVERAGE | =AVERAGE(wt) |
| 14 | MEDIAN | =MEDIAN(wt) |
| 15 | MODE | =MODE(wt) |

FIGURE 8.3 Sugar packet sample data set with central tendency calculations.

the COUNT and SUM functions. Confirming these, Excel's built-in AVERAGE, MEDIAN, and MODE functions are applied to the data set. For this data set, we note that the median and mode are the same values, and the average is slightly different, but close. The average can be significantly influenced by measurements at the boundaries of dispersion, especially outliers¹. That is not the case with the median and mode.

There are additional measures of central tendency that are available. These include the geometric and harmonic means (built-in GEOMEAN and HARMEAN functions) and the n-estimator. The latter can be developed as a user-defined function with VBA.

Similar to central tendency, there are several common measures of dispersion. One often used for small data sets (n ≤ 5) is the range, which is simply the difference between the largest and smallest items in the set. This can be divided by √n for a rough estimate of the population standard deviation.

The most common measure is the sample standard deviation, computed by the formula

```
s = \sqrt{\frac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n - 1}}
(8.1)
```

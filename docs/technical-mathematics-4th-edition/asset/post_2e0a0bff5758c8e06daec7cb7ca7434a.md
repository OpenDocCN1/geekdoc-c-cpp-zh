
![](img/dc317dd5d49b1e251f8b6236a66beb18_670_0.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_670_1.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_670_2.png)

Pressing 2nd Y= [STAT PLOT] 1, moving to the Type line, and selecting the fifth type and then pressing GRAPH produces the box plot in Figure 13.5c. Note that you do not have to change the window settings.

Pressing STAT [CALC] 1 [1-Var Stats] 2nd L1, 2nd L2 ENTER produces results in Figure 13.5d, and if you hold down the down arrow key you will eventually get the results in Figure 13.5e.

From Figure 13.5d we see that the mean is x̄ = 10.0214. We will wait until Section 13.3 to discuss the rest of the information in Figure 13.5d. In Figure 13.5e we see that Q1 = 10.01, Med = Q2 = 10.02, and Q3 = 10.04. Notice that we cannot get the mode with the calculator.

## APPLICATION COMMUNICATIONS

### EXAMPLE 13.20

Use a TI-83 or TI-84 calculator to draw a histogram and determine the mean of the average monthly cell phone bill, in dollars, from the data in Table 13.2.

### TABLE 13.2 Average Monthly Cell Phone Bill, 1990–2009

| Year | 1990 | 1991 | 1992 | 1993 | 1994 | 1995 | 1996 | 1997 | 1998 | 1999 |
|---|---|---|---|---|---|---|---|---|---|---|
| Bill ($) | 80.90 | 72.74 | 68.68 | 61.48 | 56.21 | 51.00 | 47.70 | 42.78 | 39.43 | 41.24 |
| Year | 2000 | 2001 | 2002 | 2003 | 2004 | 2005 | 2006 | 2007 | 2008 | 2009 |
| Bill ($) | 45.27 | 47.37 | 48.40 | 49.91 | 50.64 | 49.98 | 50.56 | 49.79 | 50.07 | 48.16 |

![](img/dc317dd5d49b1e251f8b6236a66beb18_670_3.png)

### SOLUTION

The data in Table 13.2 is not grouped, but that is not necessary for the calculator to draw the histogram. Enter the years in L1 and the monthly bills in L2. Press 2nd Y= [STAT PLOT]. Turn on Plot1 and use down arrow to move to the line labeled Type: and select the histogram. Now, we need to tell the calculator where to find the class values and the frequencies. Press down arrow [LIST] to indicate that the class values are in list L1. The frequencies will be 1. If the Freq: line is not already selected, press down arrow ALPHA 1 ENTER. When you have finished, your screen should look like Figure 13.6a. Press ZOOM 9 [ZoomStat] and you get the histogram in Figure 13.6b. This is a histogram of the data but it is not very informative. A quick look at the data shows that the most expensive monthly payment was $80.90 in 1990 and the least expensive was $39.43 in 1998. If we change the window settings so that Xmin = 35, Xmax = 85, and Xscl = 5, we will get 10 subdivisions. With these changes, the first bar of the histogram in Figure 13.6c represents the interval [35, 40), the second interval is [40, 45), ... , and the last interval is [80, 85). Pressing GRAPH results in the histogram in Figure 13.6c.

To determine the mean, press STAT [CALC] [1-Var Stats] 2nd L2 ENTER. This produces the results in Figure 13.6d and we see that the mean is about 52.62. From this we conclude that the average (mean) cellular phone bill from 1990 through 2009 was $52.62.

## USING A SPREADSHEET

## APPLICATION BUSINESS

### EXAMPLE 13.21

Use a spreadsheet and the data for the 500 steel rods in Table 13.1 to draw a histogram and box plot, and determine the mean, median, and quartiles.

### SOLUTION

We have reproduced the table below.

| Diameter | 9.97 | 9.98 | 9.99 | 10.00 | 10.01 | 10.02 | 10.03 | 10.04 | 10.05 | 10.06 | 10.07 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Frequency | 10 | 30 | 0 | 80 | 60 | 100 | 90 | 60 | 40 | 20 | 10 |

To construct a histogram, enter the data in two columns similar to Table 13.1.

### Construction of a histogram:

- 1. Highlight the frequencies. Click on Insert, and then click on Chart to begin the process.

- 2. Choose Column and then the type of column graph that you want. We will select the first one under the “2-D Column” heading and the graph will appear, but it will not have the proper horizontal axis scale.

- 3. Right click on the horizontal axis and click on “Select Data...” This will produce a popup window. On the right-hand side of that popup window under the heading “Horizontal (Category) Axis Labels”, click on “Edit”. This will produce another popup window with the heading “Axis Label Range.”

![](img/dc317dd5d49b1e251f8b6236a66beb18_672_0.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_672_1.png)

| | A | B | C | D |
|---|---|---|---|---|
| 1 | Diameter | Frequency | | |
| 2 | 9.97 | 10 | 99.7 | |
| 3 | 9.98 | 30 | 299.4 | |
| 4 | 9.99 | 0 | 0 | |
| 5 | 10.00 | 80 | 800 | |
| 6 | 10.01 | 60 | 600.6 | |
| 7 | 10.02 | 100 | 1002 | |
| 8 | 10.03 | 90 | 902.7 | |
| 9 | 10.04 | 60 | 602.4 | |
| 10 | 10.05 | 40 | 402 | |
| 11 | 10.06 | 20 | 201.2 | |
| 12 | 10.07 | 10 | 100.7 | |
| 13 | | Mean | 500 | 5010.7 |
| 14 | | | | 10.0214 |

| | A | B | C | D |
|---|---|---|---|---|
| 1 | Diameter | Frequency | | Cumulative Freq. |
| 2 | 9.97 | 10 | 99.7 | 10 |
| 3 | 9.98 | 30 | 299.4 | 40 |
| 4 | 9.99 | 0 | 0 | 40 |
| 5 | 10.00 | 80 | 800 | 120 |
| 6 | 10.01 | 60 | 600.6 | 180 |
| 7 | 10.02 | 100 | 1002 | 280 |
| 8 | 10.03 | 90 | 902.7 | 370 |
| 9 | 10.04 | 60 | 602.4 | 430 |
| 10 | 10.05 | 40 | 402 | 470 |
| 11 | 10.06 | 20 | 201.2 | 490 |
| 12 | 10.07 | 10 | 100.7 | 500 |
| 13 | | Mean | 500 | 5010.7 |
| 14 | | | | 10.0214 |

Highlight the column (or row) of the diameters. Click OK and then click on OK again and you should get a figure like the one in Figure 13.7a.

- 4. Technically this is not a histogram because there are gaps between the columns. To make it into a histogram, right click on a column and then click on “Format Data Series...” Slide the Gap Width to No Gap and click close to produce a histogram like the one in Figure 13.7b.

- 5. When you were at “Format Data Series...” there were several other options you could have made. For example, you can change the color or type fill for the columns and the color and width of the column borders.

### Determine the mean:

There are two ways to find the mean of this data.

- (a) To find the mean of this data, extend the table one column by adding a column representing the sum of all the entries in that row. For example, since there are 10 rods with a diameter of 9.97, then the sum of the diameters of those 10 rods is 10 × 9.97 = 99.7. The 30 rods with a diameter of 9.98 add up to 30 × 9.98 = 299.4, and so on. Adding those products gives us the sum of all the diameters from which we can obtain the mean.

The mean is found by first finding the sum of the frequencies in Column B (Cell B13: =SUM(B2:B12)) and then dividing the total sum by the number of rods (Cell C14: =C13/B13). (See Figure 13.7c.)

### EXAMPLE 13.21 (Cont.)

| Minimum | 9.97 |
|---|---|
| 1st Quartile | 10.01 |
| Median | 10.02 |
| 3rd Quartile | 10.04 |
| Maximum | 10.07 |

![](img/dc317dd5d49b1e251f8b6236a66beb18_673_0.png)

Figure 13.7e

Figure 13.7f

- (b) The second method uses two of the built-in functions of Excel: SUMPRODUCT and SUM. To use this type =SUMPRODUCT( and select the diameters of the rods, type a comma, select the frequencies, and type a right parenthesis “)”. What you have should look like this: =SUMPRODUCT(A2:A12, B2:B12). This is to be divided by the sum, so in the same cell as the SUMPRODUCT type /SUM(, select the frequencies, type ). When you have finished, the cell should look something like this:

```
= SUMPRODUCT(A2:A12, B2:B12)/SUM(B2:B12)
```

Press Return and the mean of 10.0214 should result.

### Determine the median:

The median is the middle number. A new column is again added to the original table. The fourth column, cumulative frequency, shows the total of the frequencies to that point. (See Figure 13.7d.) We can see that the median is 10.02 since the 250th data entry will occur in that row.

### Determine the mode:

The mode is obtained by reviewing the data. It is apparent that the diameter that occurs most frequently is 10.02. Thus 10.02 is the mode.

### Create a box plot:

The closest a spreadsheet can come at easily producing a box plot is a scatterplot of the five quartile points used in a box plot: the minimum, the first quartile, the median, the third quartile, and the maximum. Figure 13.7e shows the data and Figure 13.7f the result.

## APPLICATION COMMUNICATIONS

### EXAMPLE 13.22

Use a spreadsheet to draw a histogram of the average monthly cell phone bill, in dollars, from the data in Table 13.2 in Example 13.20. The table is copied below.

| Year | 1990 | 1991 | 1992 | 1993 | 1994 | 1995 | 1996 | 1997 | 1998 | 1999 |
|---|---|---|---|---|---|---|---|---|---|---|
| Bill ($) | 80.90 | 72.74 | 68.68 | 61.48 | 56.21 | 51.00 | 47.70 | 42.78 | 39.43 | 41.24 |


![](img/b30cee89e6bb5e1b38816376a8ca7aa5_54_0.png)

### FIGURE 2.3 Moving chart to its own sheet and changing markers.

There are alternate choices for many of the steps in Figures 2.3–2.5. Font styles, sizes, bold, or italic can all be changed to suit your needs. The size and style of the markers along with interior and border can be adjusted. Users generally adopt an overall appearance that they consider to be clear and appealing. For engineering and scientific plots, it is usually preferable to keep things simple and not divert attention from the substance of the plot.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_54_1.png)

### FIGURE 2.4 Adding and formatting axis labels and chart titles.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_55_0.png)

### FIGURE 2.5 Formatting the axis tick labels.

The chart in Figure 2.5 could be changed by adding straight lines interconnecting the data marks. This procedure is described in Figure 2.6 and the resulting plot in Figure 2.7.

If the gridlines appear too faint in Figure 2.7, it is possible to change their intensity from light to darker gray. It is also possible to remove the vertical or horizontal gridlines, or both. These options are available via the Gridlines option on the Add Chart Element drop-down menu.

You will note that, to produce an acceptable plot, many steps were taken. If we are going to repeat that procedure many times, it will become tedious and

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_55_1.png)

### FIGURE 2.6 Adding interconnecting straight lines between the data markers.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_56_0.png)

### FIGURE 2.7 Plot with straight lines interconnecting the data markers.

time-consuming. As we will see in Section 2.5, it is possible to streamline the process with templates. Next, we consider creating a plot of a much larger data set.

## 2.1.2 PLOTTING LARGE DATA SETS

Because of several factors, today's engineers and scientists frequently need to make sense of very large datasets. For example, advances in measurement technology such as probes and remote sensing allow the collection of high-frequency time series. Problems ranging from climate change to demographics often require many decades of observations to understand and substantiate long-term patterns that are critical for anticipating the future. The following example illustrates one such analysis where an Excel-generated graph provides insights that cannot be gleaned from merely examining a table of numbers.

### Example 2.2 Plotting a Large Data Set

Data are available on the history of global average temperature deviation from the average of the 20th century from NOAA's National Centers for Environmental Information (NCEI) – Climate at a Glance website. These can be

### TABLE 2.2
Global Average Temperature Deviation from 1880 to 2019 (°C) from the National Centers for Environmental Information (NCEI) – Climate at a Glance

| Year | Value | Year | Value | Year | Value | Year | Value | Year | Value | Year | Value | Year | Value |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1880 | -0.12 | 1900 | -0.08 | 1920 | -0.23 | 1940 | 0.16 | 1960 | 0.05 | 1980 | 0.28 | 2000 | 0.43 |
| 1881 | -0.09 | 1901 | -0.16 | 1921 | -0.16 | 1941 | 0.27 | 1961 | 0.10 | 1981 | 0.33 | 2001 | 0.57 |
| 1882 | -0.10 | 1902 | -0.26 | 1922 | -0.25 | 1942 | 0.11 | 1962 | 0.11 | 1982 | 0.19 | 2002 | 0.62 |
| 1883 | -0.18 | 1903 | -0.38 | 1923 | -0.25 | 1943 | 0.11 | 1963 | 0.12 | 1983 | 0.36 | 2003 | 0.64 |
| 1884 | -0.27 | 1904 | -0.46 | 1924 | -0.25 | 1944 | 0.28 | 1964 | -0.14 | 1984 | 0.17 | 2004 | 0.58 |
| 1885 | -0.26 | 1905 | -0.28 | 1925 | -0.18 | 1945 | 0.18 | 1965 | -0.07 | 1985 | 0.16 | 2005 | 0.67 |
| 1886 | -0.25 | 1906 | -0.21 | 1926 | -0.08 | 1946 | -0.01 | 1966 | -0.01 | 1986 | 0.24 | 2006 | 0.64 |
| 1887 | -0.29 | 1907 | -0.39 | 1927 | -0.17 | 1947 | -0.04 | 1967 | 0.00 | 1987 | 0.39 | 2007 | 0.62 |
| 1888 | -0.14 | 1908 | -0.44 | 1928 | -0.18 | 1948 | -0.05 | 1968 | -0.03 | 1988 | 0.40 | 2008 | 0.55 |
| 1889 | -0.10 | 1909 | -0.45 | 1929 | -0.33 | 1949 | -0.07 | 1969 | 0.11 | 1989 | 0.30 | 2009 | 0.65 |
| 1890 | -0.36 | 1910 | -0.41 | 1930 | -0.11 | 1950 | -0.15 | 1970 | 0.06 | 1990 | 0.45 | 2010 | 0.73 |
| 1891 | -0.27 | 1911 | -0.45 | 1931 | -0.06 | 1951 | 0.00 | 1971 | -0.06 | 1991 | 0.39 | 2011 | 0.58 |
| 1892 | -0.32 | 1912 | -0.34 | 1932 | -0.13 | 1952 | 0.05 | 1972 | 0.04 | 1992 | 0.24 | 2012 | 0.64 |
| 1893 | -0.34 | 1913 | -0.32 | 1933 | -0.26 | 1953 | 0.13 | 1973 | 0.20 | 1993 | 0.29 | 2013 | 0.68 |
| 1894 | -0.32 | 1914 | -0.14 | 1934 | -0.11 | 1954 | -0.10 | 1974 | -0.06 | 1994 | 0.35 | 2014 | 0.74 |
| 1895 | -0.25 | 1915 | -0.10 | 1935 | -0.16 | 1955 | -0.13 | 1975 | 0.02 | 1995 | 0.47 | 2015 | 0.93 |
| 1896 | -0.10 | 1916 | -0.33 | 1936 | -0.12 | 1956 | -0.18 | 1976 | -0.07 | 1996 | 0.33 | 2016 | 1.00 |
| 1897 | -0.11 | 1917 | -0.40 | 1937 | -0.01 | 1957 | 0.07 | 1977 | 0.21 | 1997 | 0.52 | 2017 | 0.91 |
| 1898 | -0.28 | 1918 | -0.31 | 1938 | -0.02 | 1958 | 0.13 | 1978 | 0.12 | 1998 | 0.65 | 2018 | 0.83 |
| 1899 | -0.16 | 1919 | -0.25 | 1939 | 0.01 | 1959 | 0.08 | 1979 | 0.23 | 1999 | 0.44 | 2019 | 0.95 |

downloaded as a comma-delimited text file (.csv) that can be opened in Excel. A table of these 140 data points is shown in Table 2.2. If we create a plot of these data using markers (or markers with lines), the plot looks too cluttered. Consequently, we use the scatter plot choice with straight lines, no markers, as shown in Figure 2.9.

The data in Table 2.2 are entered on a worksheet in a single pair of columns. Using steps like those in Example 2.1, the plot is generated. One extra change required for this plot is to modify the crossing point on the vertical axis of the horizontal axis to place it at the bottom of the plot. Figure 2.8 shows how this change is implemented.

As in Figure 2.9, the plot shows a relatively flat pattern up to the 1940s (WWII), where there is a peak. Then, starting in the 1970s, there is a linear, upward trend. There is considerable variability of about ±0.1°C that underlies these trends. Our “picture” has revealed some interesting observations that are not obvious in Table 2.2.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_58_0.png)

### FIGURE 2.8 Changing the crossing point of the horizontal axis.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_58_1.png)

### FIGURE 2.9 History of global average temperature anomaly from 1880 to 2019.

## 2.2 PLOTTING MORE THAN ONE SERIES

In adding a second series to a plot, we consider two common scenarios: the additional series is similar to the one already plotted, or it is quite different in magnitude and range. For the first case, we consider adding to the data in Table 2.1 to include different temperatures. For the second case, we include a series of world population data, which is very different from the temperature anomaly data.

### Example 2.3 Plotting the Density of Salt Solutions at Different Temperatures

In Figure 2.7, we created a plot of salt solution density versus concentration at 25°C. If we are interested in the effect of temperature on density, we might consider Table 2.3 that presents additional data at 0°C and 80°C. This table provides us the basis to create a plot with three series using the markers-with-lines style of Figure 2.7.

We start by selecting all four columns of data, including the column headings, and inserting a markers-with-straight lines scatter plot as illustrated in Figure 2.10. Although the initial plot needs work, you will notice right away that a legend has been created at the bottom with the labels from the column headings. Also, default colors have been used to differentiate the three series, although they may only be visible here as shades of gray. To improve the appearance of the plot, we carry out the following steps:

- Move the chart to its own sheet
- Change the y-axis scale to Bounds of 0.95 to 1.25 with Major Units 0.05
- Change the y-axis tick labels to Number with 2 decimal places

### TABLE 2.3
Density of Aqueous Solutions of Salt (NaCl) at 0°C, 25°C, and 80°C

| Concentration (wt% NaCl) | 0°C | 25°C | 80°C |
| :--- | :--- | :--- | :--- |
| 1 | 1.00747 | 1.00409 | 0.97850 |
| 2 | 1.01509 | 1.01112 | 0.98520 |
| 4 | 1.03038 | 1.02530 | 0.99880 |
| 8 | 1.06121 | 1.05412 | 1.02640 |
| 12 | 1.09224 | 1.08365 | 1.05490 |
| 16 | 1.12419 | 1.11401 | 1.08420 |
| 20 | 1.15663 | 1.14533 | 1.11460 |
| 24 | 1.18999 | 1.17776 | 1.14630 |
| 26 | 1.20709 | 1.19443 | 1.16260 |

Source: http://butane.chem.uiuc.edu/pshapley/genchem1/l21/1.html

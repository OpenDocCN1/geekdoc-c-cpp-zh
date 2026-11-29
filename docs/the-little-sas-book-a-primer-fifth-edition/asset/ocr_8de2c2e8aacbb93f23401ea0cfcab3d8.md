**Example** The following data show the winning race times for the men's 1500 meter run at the Olympics. The Olympic year is followed by the time rounded to the nearest second. Note that each line of data contains several observations.

```
```
1896 273 1900 246 1904 245 1906 252 1908 243 1912 237 1920 242
1924 234 1928 233 1932 231 1936 228 1948 230 1952 225 1956 221
1960 216 1964 218 1968 215 1972 216 1976 219 1980 218 1984 213
1988 216 1992 220 1996 216 2000 212 2004 214 2008 213 2012 215
```
```

This program reads the data and overlays two fitted curves for the race times: a loess plot and a regression plot. The CLM option on the LOESS statement generates the 95% confidence limit band for the mean predicted values, while the NOLEGCLM option tells SAS not to include the confidence limit band in the legend.

```
```sas
DATA Olympic1500;
   INFILE 'C:\MyRawData\Olympic1500.dat';
   INPUT Year Men @@;
RUN;
PROC SGPLOT DATA = Olympic1500;
   LOESS X = Year Y = Men / NOMARKERS CLM NOLEGCLM;
   REG X = Year Y = Men;
   LABEL Men = 'Time in Seconds';
   TITLE "Olympic Times for Men's 1500 Meter Run";
RUN;
```
```

Here is the result:

![](bbox=[0.306, 0.486, 0.747, 0.732])

This graph shows the data points with both a regression line and a loess curve. Because the NOMARKERS option was included on the LOESS statement, the data points are only plotted once. The confidence limits for mean predicted values, based on the loess fit, are shown by the gray band surrounding the loess line.
5. Click the **OK** button. The formula =TODAY() is entered in cell B4, and the current date is displayed in the cell.

Note that Excel automatically formats cells containing the TODAY function to display the value in Short Date format.

# Date Calculations with Working Days

Businesspeople are often more interested in workdays rather than in all of the days of the week. For example, to estimate a delivery date in which packages are not shipped or delivered on weekends, it is more useful to know the date of the next weekday rather than the date of the next day.

To display the date of a weekday that is a specified number of weekdays past a start date, Excel provides the WORKDAY function

```
WORKDAY(start_date,days[,holidays])
```

where start is a start date, days is the number of workdays after that starting date, and holidays is an optional list of holiday dates to skip. For example, if cell A1 contains the date 12/20/2018, a Thursday, the following formula displays the date 1/2/2019, a Wednesday that is nine working days later:

```
=WORKDAY(A1,9)
```

The optional holidays argument references a series of dates that the WORKDAY function will skip in performing its calculations. So, if both 12/25/2018 and 1/1/2019 are entered in the range B1:B2 as holidays, the following function will return the date 1/4/2019, a Friday that is nine working days, excluding the holidays, after 12/20/2018:

```
=WORKDAY(A1,9,B1:B2)
```

To reverse the process and calculate the number of working days between two dates, use the NETWORKDAYS function

```
NETWORKDAYS(start_date,end_date[,holidays])
```

where start is the starting date and end is the ending date. So, if cell A1 contains the date 12/20/2018 and cell A2 contains the date 1/3/2019, the following function returns 9, indicating that there are nine working days between the start and ending, excluding the holidays specified in the range B1:B2:

```
=NETWORKDAYS(A1,A2,B1:B2)
```

For international applications in which the definition of working day differs between one country and another, Excel supports the WORKDAY.INTL function. See Excel Help for more information.

Corn seed is sold in a wide variety of hybrids used to create corn of different quality, size, resistance to parasites, and growth rates. Jane wants the Growth worksheet to display data about the corn hybrid she chose for Wingait Farm. You can retrieve that data using a lookup function.
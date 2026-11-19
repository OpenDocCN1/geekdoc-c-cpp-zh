problem-solving process. To make problem-solving flow smoothly, this example begins by using function abstraction to isolate details from design; only later does it implement the details.

For this example, the problem is first broken into two subproblems: get input from the user, and print the calendar for the month. At this stage, you should be concerned with what the subproblems will achieve, not with how to get input and print the calendar for the month. You can draw a structure chart to help visualize the decomposition of the problem (see Figure 6.11a).

![](bbox=[0.15, 0.22, 0.85, 0.33])

FIGURE 6.11 (a) The structure chart shows that the printCalendar problem is divided into two subproblems, readInput and printMonth. (b) printMonth is divided into two smaller subproblems, printMonthTitle and printMonthBody.

You can use the cin object to read input for the year and the month. The problem of printing the calendar for a given month can be broken into two subproblems: print the month title, and print the month body, as shown in Figure 6.11b. The month title consists of three lines: month and year, a dashed line, and the names of the seven days of the week. You need to get the month name (e.g., January) from the numeric month (e.g., 1). This is accomplished in printMonthName (see Figure 6.12a).

![](bbox=[0.15, 0.54, 0.85, 0.64])

FIGURE 6.12 (a) To accomplish printMonthTitle, you need printMonthName. (b) The printMonthBody problem is refined into several smaller problems.

To print the month body, you need to know which day of the week is the first day of the month (getStartDay) and how many days the month has (getNumberOfDaysInMonth), as shown in Figure 6.12b. For example, August 2013 has thirty-one days, and the first day of the month is Thursday, as shown in Figure 6.10.

How would you get the start day for a month? There are several ways to find it. Assume that you know that the start day (startDay1800 = 3) for January 1, 1800, was Wednesday. You could compute the total number of days (totalNumberOfDays) between January 1, 1800, and the start day of the calendar month. The computation is (totalNumberOfDays + startDay1800) % 7, because every week has seven days. So the getStartDay problem can be further refined as getTotalNumberOfDays, as shown in Figure 6.13a.

To get the total number of days, you need to know whether a year is a leap year and how many days are in each month. So getTotalNumberOfDays is further refined into two subproblems: isLeapYear and getNumberOfDaysInMonth, as shown in Figure 6.13b. The complete structure chart is shown in Figure 6.14.
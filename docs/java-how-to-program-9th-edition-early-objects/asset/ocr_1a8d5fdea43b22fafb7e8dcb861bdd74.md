# G.7 Printing Dates and Times

The conversion character t (or T) is used to print dates and times in various formats. It’s always followed by a conversion suffix character that specifies the date and/or time format. When conversion character T is used, the output is displayed in uppercase letters. Figure G.6 lists the common conversion suffix characters for formatting date and time compositions that display both the date and the time. Figure G.7 lists the common conversion suffix characters for formatting dates. Figure G.8 lists the common conversion suffix characters for formatting times. For the complete list of conversion suffix characters, visit java.sun.com/javase/6/docs/api/java/util/Formatter.html.

| Conversion suffix character | Description |
|---|---|
| c | Display date and time formatted as day month date hour:minute:second time-zone year with three characters for day and month, two digits for date, hour, minute and second and four digits for year—For example, Mar 03 16:30:25 GMT-05:00 2004. The 24-hour clock is used. GMT-05:00 is the time zone. |
| F | Display date formatted as year-month-date with four digits for the year and two digits each for the month and date (e.g., 2004-05-04). |
| D | Display date formatted as month/day/year with two digits each for the month, day and year (e.g., 03/03/04). |
| r | Display time in 12-hour format as hour:minute:second AM/PM with two digits each for the hour, minute and second (e.g., 04:30:25 PM). |
| R | Display time formatted as hour:minute with two digits each for the hour and minute (e.g., 16:30). The 24-hour clock is used. |
| T | Display time as hour:minute:second with two digits for the hour, minute and second (e.g., 16:30:25). The 24-hour clock is used. |

**Fig. G.6** | Date and time composition conversion suffix characters.

| Conversion suffix character | Description |
|---|---|
| A | Display full name of the day of the week (e.g., Wednesday). |
| a | Display the three-character name of the day of the week (e.g., Wed). |
| B | Display full name of the month (e.g., March). |
| b | Display the three-character short name of the month (e.g., Mar). |
| d | Display the day of the month with two digits, padding with leading zeros as necessary (e.g., 03). |
| m | Display the month with two digits, padding with leading zeros as necessary (e.g., 07). |

**Fig. G.7** | Date formatting conversion suffix characters. (Part 1 of 2.)
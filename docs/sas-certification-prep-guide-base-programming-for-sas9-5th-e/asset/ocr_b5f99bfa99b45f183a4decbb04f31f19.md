# Reading Dates and Times with Informats

# Overview

SAS date and time informats read date and time expressions and convert them to SAS date and time values. Like other SAS informats, date and time informats have several parts:

+   - an informat name
+   - a field width
+   - a period delimiter

SAS informat names indicate the form of date expression that can be read using that particular informat. This chapter covers commonly used date and time informats such as these:

+   - DATEw.
+   - DATETIMEw.
+   - MMDDYYw.
+   - TIMEw.

There are several ways to represent a date. For example, all the following expressions represent the date October 15, 2017. Each of these common date expressions can be read using the appropriate SAS date informat.

# Table 13.1 Date Expressions and Corresponding SAS Date Informats

| Date Expression | SAS Date Informat |
|---|---|
| 10/15/17 | MMDDYYw. |
| 15Oct17 | DATEw. |
| 15-10-17 | DDMMYYw. |
| 17/10/15 | YYMMDDw. |

# The MMDDYYw. Informat

The informat MMDDYYw. reads date values in the form mmddyy or mmddyyyy.

```
Syntax, values read with MMDDYYw. informat:
mmddyy or mmddyyyy
```

+   - mm is an integer between 01 and 12, representing the month.
+   - dd is an integer between 01 and 31, representing the day.
+   - yy or yyyy is an integer that represents the year.
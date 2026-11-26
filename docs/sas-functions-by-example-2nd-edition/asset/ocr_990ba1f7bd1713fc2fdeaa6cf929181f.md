Listing of Data Set DATES

Date1       Date2
01JAN1960   15JAN1960
02MAR1961   18FEB1962
25DEC2000   03JAN2001
01FEB2002   31MAR2002

# Functions That Extract the Year, Month, Day, etc. from a SAS Date

This group of functions takes a SAS date value and returns parts of the date, such as the year, the month, or the day of the week. Since these functions are demonstrated in a single program, let's supply the syntax and examples.

# Function: YEAR

Purpose: To extract the year from a SAS date.

```
Syntax: YEAR(date)
```

date is a SAS date value.

# Examples

| Function | Returns |
|---|---|
| YEAR('16AUG2002'd) | 2002 |
| YEAR('16AUG02'd) | 2002 |

See Program 4.5.
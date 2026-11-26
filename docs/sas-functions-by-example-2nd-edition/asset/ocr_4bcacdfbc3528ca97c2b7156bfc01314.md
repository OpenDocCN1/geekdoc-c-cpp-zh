# Explanation

The variable DT is a SAS datetime value (computed as a SAS datetime constant), and T is a SAS time value (computed as a SAS time constant). The program demonstrates that the HOUR, MINUTE, and SECOND functions can take either SAS datetime or time values as arguments. The listing follows:

```
Listing of Data Set TIME

DT       T      Hour_dt  Hour_Minute_Minute_Second_Second_  dt      time
01JAN60:05:15:30 36323  5        10          15          5       30     23
```

# Functions That Extract the Date or Time from SAS Datetime Values

The DATEPART and TIMEPART functions extract either the date or the time from a SAS datetime value (the number of seconds from January 1, 1960).

# Function: DATEPART

+   Purpose: To compute a SAS date from a SAS datetime value.

+   Syntax: DATEPART(date-time-value)

date-time-value is a SAS datetime value.

# Examples

For these examples, DT = '02JAN1960:5:10:15'dt.

| Function | Returns |
|---|---|
| DATEPART(DT) | 1 (01JAN1960 – formatted) |
| DATEPART('4JUN2003:20:48:15'DT) | 15860 (04JUN2003 – formatted) |

See Program 4.7.
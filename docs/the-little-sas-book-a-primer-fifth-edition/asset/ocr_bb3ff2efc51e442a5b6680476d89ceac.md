# 3.4 Selected SAS Numeric Functions

| Function name | Syntax⁵ | Definition |
|---|---|---|
| **Numeric** | | |
| INT | INT(arg) | Returns the integer portion of argument |
| LOG | LOG(arg) | Natural logarithm |
| LOG10 | LOG10(arg) | Logarithm to the base 10 |
| MAX | MAX(arg-1,arg-2,...,arg-n) | Largest non-missing value |
| MEAN | MEAN(arg-1,arg-2,...,arg-n) | Arithmetic mean of non-missing values |
| MIN | MIN(arg-1,arg-2,...,arg-n) | Smallest non-missing value |
| N | N(arg-1,arg-2,...,arg-n) | Number of non-missing values |
| NMISS | NMISS(arg-1,arg-2,...,arg-n) | Number of missing values |
| ROUND | ROUND(arg, round-off-unit) | Rounds to nearest round-off unit |
| SUM | SUM(arg-1,arg-2,...,arg-n) | Sum of non-missing values |
| **Date** | | |
| DATEJUL | DATEJUL(julian-date) | Converts a Julian date to a SAS date value² |
| DAY | DAY(date) | Returns the day of the month from a SAS date value |
| MDY | MDY(month,day,year) | Returns a SAS date value from month, day, and year values |
| MONTH | MONTH(date) | Returns the month (1–12) from a SAS date value |
| QTR | QTR(date) | Returns the yearly quarter (1–4) from a SAS date value |
| TODAY | TODAY() | Returns the current date as a SAS date value |
| WEEKDAY | WEEKDAY(date) | Returns day of week (1=Sunday) from SAS date value |
| YEAR | YEAR(date) | Returns year from a SAS date value |
| YRDIF | YRDIF(start-date,end-date,'AGE') | Computes difference in years between two SAS date values taking leap years into account |
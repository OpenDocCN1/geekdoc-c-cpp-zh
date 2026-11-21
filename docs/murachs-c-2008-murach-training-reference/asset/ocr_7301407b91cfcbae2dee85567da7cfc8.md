# Standard DateTime formatting codes

| d | Short date | f | Long date, short time |
|---|---|---|---|
| D | Long date | F | Long date, long time |
| t | Short time | g | Short date, short time |
| T | Long time | G | Short date, long time |

# Custom DateTime formatting codes

| d | Day of the month without leading zeros | h | Hour without leading zeros |
|---|---|---|---|
| dd | Day of the month with leading zeros | hh | Hour with leading zeros |
| ddd | Abbreviated day name | H | Hour on a 24-hour clock without leading zeros |
| dddd | Full day name | HH | Hour on a 24-hour clock with leading zeros |
| M | Month without leading zeros | m | Minutes without leading zeros |
| MM | Month with leading zeros | mm | Minutes with leading zeros |
| MMM | Abbreviated month name | s | Seconds without leading zeros |
| MMMM | Full month name | ss | Seconds with leading zeros |
| y | Two-digit year without leading zero | f | Fractions of seconds (one f for each decimal place) |
| yy | Two-digit year with leading zero | t | First character of AM/PM designator |
| yyyy | Four-digit year | tt | Full AM/PM designator |
| / | Date separator | : | Time separator |

# Statements that format dates and times

```
```vb
DateTime currentDate = DateTime.Now;    // 1/30/2009 10:37:32 PM
String::Format("{0:d}", currentDate)    // 1/30/2009
String::Format("{0:D}", currentDate)    // Friday, January 30, 2009
String::Format("{0:t}", currentDate)    // 10:37 PM
String::Format("{0:T}", currentDate)    // 10:37:32 PM
String::Format("{0:0 dddd, MMM d, yyyy}",
currentDate)    // Fri, Jan 30, 2009
String::Format("{0:M/d/yy}", currentDate)    // 1/30/09
String::Format("{0:HH:mm:ss}", currentDate)    // 22:37:32
```
```
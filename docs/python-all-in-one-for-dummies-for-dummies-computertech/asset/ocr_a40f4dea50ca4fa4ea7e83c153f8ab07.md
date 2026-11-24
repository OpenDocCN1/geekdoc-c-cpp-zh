Here is the output of that print() statement with no formatting:

```
2019-12-31 23:59:00
```

Table 1-9 shows examples of formatting the datetime using directives shown back in Table 1-6.

# Sample Datetime Format Strings

| Format String | Example |
| :--- | :--- |
| %A, %B %d at %I:%M%p | Tuesday, December 31 at 11:59PM |
| %m/%d/%y at %H:%M%p | 12/31/19 at 23:59 |
| %I:%M %p on %b %d | 11:59 PM on Dec 31 |
| %x | 12/31/19 |
| %c | Tue Dec 31 23:59:00 2019 |
| %m/%d/%y at %I:%M %p | 12/31/19 at 11:59 PM |
| %I:%M %p on %m/%d/%y | 1:59 PM on 12/31/2019 |

# Calculating timespans

Sometimes just knowing the date or time isn't enough. Sometimes you need to know the duration or _timespan_ as it's typically called in the computer world. In other words, not the date, not the o'clock, but the "how long" in terms of years, months, weeks, days, hours, minutes, or whatever. For timespans, the Python datetime module includes the datetime.timedelta class.

A timedelta object is created automatically whenever you subtract two dates, times, or datetimes to determine the duration between them. For example, suppose you create a couple of variables to store dates, perhaps one for New Year's Day, another for Memorial Day. Then you create a third variable named days_between and put in it the difference you get by subtracting the earlier date from the later date, as follows:

```
import datetime as dt
new_years_day = dt.date(2019, 1, 1)
memorial_day = dt.date(2019, 5, 27)
days_between = memorial_day - new_years_day
```
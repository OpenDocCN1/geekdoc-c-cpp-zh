# # TABLE 1-9 Sample Datetime Format Strings

| Format String | Example |
| :--- | :--- |
| %A, %B %d at %I:%M%p | Tuesday, December 31 at 11:59PM |
| %m/%d/%y at %H:%M%p | 12/31/24 at 23:59PM |
| %I:%M %p on %b %d | 11:59 PM on Dec 31 |
| %x | 12/31/24 |
| %c | Tue Dec 31 23:59:00 2024 |
| %m/%d/%y %y at %I:%M %p | 12/31/24 at 11:59 PM |
| %I:%M %p on %m/%d/%y | 1:59 PM on 12/31/2024 |

A timedelta object is created automatically whenever you subtract two dates, times, or datetimes to determine the duration between them. For example, suppose you create a couple of variables to store dates, perhaps one for New Year’s Day and another for Memorial Day. Then you create a third variable named days_between and put in it the difference you get by subtracting the earlier date from the later date, as follows:

```
import datetime as dt
new_years_day = dt.date(2024, 1, 1)
memorial_day = dt.date(2024, 5, 27)
days_between = memorial_day - new_years_day
print(days_between)
print(type(days_between))
```

So what exactly is days_between in terms of a data type? If you print its value, you get 147 days, 0:00:00. In other words, there are 147 days between those dates; the 0:00:00 is time, but because we didn’t specify a time of day in either date, the time digits are all just set to 0. If you use the Python type() function to determine the data type of days_between, you see that it’s a timedelta object from the datetime class, as follows:

```
147 days, 0:00:00
<class 'datetime.timedelta'>
```

The timedelta calculation happens automatically when you subtract one date from another to get the time between. You can also define any timedelta (duration) using this syntax:

```
datetime.timedelta(days, seconds, microseconds, milliseconds, minutes,
hours, weeks)
```
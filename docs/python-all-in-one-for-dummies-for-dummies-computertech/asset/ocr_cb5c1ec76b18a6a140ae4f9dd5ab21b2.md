So what exactly is days_between in terms of a data type? If you print its value, you get 146 days, 0:00:00. In other words, there is 146 days between those dates; the 0:00:00 is time but because we didn't specify a time of day in either date, these are all just set to zero. If you use the Python type() function to determine the data type of days_between, you see it's a timedelta object from the datetime class, as follows:

```
<146 days, 0:00:00>
<class 'datetime.timedelta'>
```

The timedelta happens automatically when you subtract one date from another to get the time between. You can also define any timedelta (duration) using this syntax:

```
datetime.timedelta(days=, seconds=, microseconds=, milliseconds=, minutes=, hours=, weeks=)
```

If you provide an argument, you must include a number after the = sign. If you omit an argument, its value is set to zero.

To get an understanding of how this works, try out the following code. After importing the datetime module, create a date using date(). Then create a timedelta using timedelta(). If you add the date and timedelta, you get a new date — in this case, a date that's 146 days after 1/1/2019.

```
import datetime as dt
new_years_day = dt.date(2019, 1, 1)
duration = dt.timedelta(days=146)
print(new_years_day + duration)
```

2019-05-27

Of course, you can subtract too. For example, if you start off with a date of 5/27/2019 and subtract 146 days, you get 1/1/2019, as shown here:

```
import datetime as dt
memorial_day = dt.date(2019, 5, 27)
duration = dt.timedelta(days=146)
print(memorial_day - duration)
```

2019-01-01
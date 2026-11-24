If you provide an argument name, you must include a number after the = sign. If you omit an argument, its value is set to 0.

To get an understanding of how the time difference is calculated, s, try the following code. After importing the datetime module, create a date using date(). Then create a timedelta object using timedelta. If you add a date and a timedelta, you get a new date — in this case, a date that's 147 days after 1/1/2024:

```
import datetime as dt
new_years_day = dt.date(2024, 1, 1)
duration = dt.timedelta(days=147)
print(new_years_day + duration)
2024-05-27
```

Of course, you can subtract, too. For example, if you start with a date of 5/27/2024 and subtract 147 days, you get 1/1/2024, as shown here:

```
import datetime as dt
memorial_day = dt.date(2024, 5, 27)
duration = dt.timedelta(days=147)
print(memorial_day - duration)
2024-01-01
```

Calculating the timespan (time difference) works with datetimes, too. If you're looking for a duration that's less than a day, just give both datetimes the same date. For example, consider the following code that subtracts the results of the subtraction:

```
import datetime as dt
start_time = dt.datetime(2024, 3, 31, 8, 0, 0)
finish_time = dt.datetime(2024, 3, 31, 14, 34, 45)
time_between = finish_time - start_time
print(time_between)
print(type(time_between))
```

```
6:34:45
<class 'datetime.timedelta'>
```

We know that 6:34:45 is a time duration of 6 hours, 34 minutes, and 45 seconds for two reasons. One, it's the result of subtracting one moment of time from another. Two, printing the type() of that data type tells us it's a timedelta object (a duration), not an o'clock time.

Here is another example using datetimes with different dates: One is the current datetime, and the other is a date of birth with the time down to the minute
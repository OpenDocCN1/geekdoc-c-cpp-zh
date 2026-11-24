
As you saw on the first printout in Figure 1-17, the default date display is yyyy-mm-dd, but you can format dates and times however you want. Use f-strings, which we discuss earlier in this chapter, along with the directives shown in Table 1-6, which includes the format for dates as well as for times, as we discuss later in this chapter. For directives that show local dates and time, the exact format will depend on your location. For example, using %x to display the date December 18, 2023 in the U.S. would show 12/18/2023 but 18/12/2023 in countries where it’s more common to show the day first, rather than the month.

### TABLE 1-6 Formatting Strings for Dates and Times

| Directive | Description | Example |
| :--- | :--- | :--- |
| %a | Weekday, abbreviated | Sun |
| %A | Weekday, full | Sunday |
| %w | Weekday number 0-6, where 0 is Sunday | 0 |
| %d | Number day of the month 01-31 | 31 |
| %b | Month name abbreviated | Jan |
| %B | Month name full | January |
| %m | Month number 01-12 | 01 |
| %y | Year without century | 19 |
| %Y | Year with century | 2024 |
| %H | Hour 00-23 | 23 |
| %I | Hour 00-12 | 11 |
| %p | AM/PM | PM |
| %M | Minute 00-59 | 01 |
| %S | Second 00-59 | 01 |
| %f | Microsecond 000000-999999 | 495846 |
| %z | UTC offset | -0500 |
| %Z | Time zone | EST |
| %j | Day number of year 001-366 | 300 |
| %U | Week number of year, Sunday as the first day of week, 00-53 | 50 |
| %W | Week number of year, Monday as the first day of week, 00-53 | 50 |
| %c | Local version of date and time | Tue Dec 31 23:59:59 2024 |
| %x | Local version of date | 12/31/24 |
| %X | Local version of time | 23:59:59 |
| %% | A % character | % |

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_114_0.png)

Some tutorials tell you to format dates and times by using `strftime` rather than f-strings, and that's certainly a valid method. We're sticking with the newer f-strings here, however, because we think they'll be preferred over `strftime` in the future.

When using format strings, make sure you put spaces, slashes, and anything else you want between directives where you want those to appear in the output. For example, this line:

```
print(f"{last_of_teens:%A, %B %d, %Y}")
```

when executed, displays this:

```
Tuesday, December 31, 2019
```

To show the date in the mm/dd/yyyy format, use %m/%d/%Y, like this:

```
todays_date = f"{today:%m/%d/%Y}"
```

The output will be the current date for you when you try it, with a format like the following:

```
11/19/2024
```

### TABLE 1-7 Sample Date Format Strings

| Format String | Example |
|---|---|
| %A, %b %d %Y | Sat, Jun 01 2024 |
| %x | 06/01/24 |
| %m-%d-%y | 06-01-24 |
| This %A %B %d | This Saturday June 01 |
| %A %B %d is day number %j of %Y | Saturday June 01 is day number 152 of 2024 |

## Working with times

If you want to work strictly with time data, use the datetime.time class. The basic syntax for defining a time object using the time class is

```
variable = datetime.time([hour[, minute[, second[, microsecond]]]])
```

Notice how all the arguments are optional. For example, you can use no arguments:

```
midnight = dt.time()
print(midnight)
```

This code stores the time as 00:00:00, which is midnight. To verify that it's really a time, entering print(type(midnight)) displays the following:

```
<class 'datetime.time'>
```

This tells you that midnight, or 00:00:00, is a time object from the datetime class.

The fourth optional value you can pass to time() is microseconds (millionths of a second). For example, the following code puts a time that's a millionth of a second before midnight in a variable named almost_midnight and then displays that time onscreen with a print() function:

```
almost_midnight = dt.time(23, 59, 59, 999999)
print(almost_midnight)
23:59:59.999999
```

You can use format strings with the time directives from Table 1-6 to control the format of the time. Table 1-8 shows some examples using 23:59:59.999999 as the sample time.

### TABLE 1-8 Sample Date Format Strings

| Format String | Example |
|---|---|
| %I:%M %p | 11:59 PM |
| %H:%M:%S and %f microseconds | 23:59:59 and 999999 microseconds |
| %X | 23:59:59 |

Sometimes you want to work only with dates, and sometimes you want to work only with times. Often you want to pinpoint a moment in time using both date and time. For that, use the datetime class of the datetime module. This class supports a now() method that can grab the current date and time from the computer clock, as follows:

```
import datetime as dt
right_now = dt.datetime.now()
print(right_now)
```

What you see on the screen from the print() function depends on when you execute this code. But the format of the datetime value will be like this:

```
2024-11-19 14:03:07.525975
```

This means November 19, 2024, at 2:03 PM (with 7,525975 seconds tacked on).

You can also define a datetime using any of the following parameters. The month, day, and year are required. The rest are optional and set to 0 in the time if you omit them.

```
datetime(year, month, day, hour[, minute, second[, microsecond]])
```

Here is an example using 11:59 PM on December 31 2024:

```
import datetime as dt
new_years_eve = dt.datetime(2024, 12, 31, 23, 59)
print(new_years_eve)
```

Here is the output of that print() statement with no formatting:

```
2024-12-31 23:59:00
```

Table 1-9 shows examples of formatting the datetime using directives shown previously in Table 1-6.

## Calculating timespans

Sometimes just knowing the date or time isn't enough. You need to know the duration, or timespan, as it's typically called in the computer world. In other words, not the date, not the o'clock, but the "how long" in terms of years, months, weeks, days, hours, minutes, or whatever. For timespans, the Python datetime module includes the datetime.timedelta class.

### TABLE 1-9 Sample Datetime Format Strings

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

If you provide an argument name, you must include a number after the = sign. If you omit an argument, its value is set to 0.

To get an understanding of how the time difference is calculated, try the following code. After importing the datetime module, create a date using date(). Then create a timedelta object using timedelta. If you add a date and a timedelta, you get a new date — in this case, a date that's 147 days after 1/1/2024:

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

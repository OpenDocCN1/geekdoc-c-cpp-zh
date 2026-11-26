As an example, the following statement sets the year of a Date object called holiday to 2010:

```
holiday.setFullYear(2010);
```

# Reading Date Values

You can use the get methods to get values from a Date object. This is the only way to obtain these values because they are not available as properties. Here are the available get methods for dates:

+   - getDate() gets the day of the month.
+   - getMonth() gets the month.
+   - getFullYear() gets the year.
+   - getTime() gets the time (and the date) as the number of milliseconds since January 1, 1970.
+   - getHours(), getMinutes(), getSeconds(), and getMilliseconds() get the components of the time.

> **NOTE**
> Along with setFullYear and getFullYear, which require four-digit years, JavaScript includes setYear and getYear methods, which use two-digit year values. You should always use the four-digit version to avoid Year 2000 issues.

# Working with Time Zones

Finally, a few functions are available to help your Date objects work with local time values and time zones:

+   - getTimezoneOffset() function gives you the local time zone's offset from UTC (Coordinated Universal Time, based on the old Greenwich Mean Time standard). In this case, local refers to the location of the browser. (Of course, this only works if the user has set his system clock accurately.)
+   - toUTCString() function converts the date object's time value to text, using UTC. This method was introduced in JavaScript 1.2 to replace the toGMTString() method, which still works but should be avoided.
+   - toLocalString() function converts the date object's time value to text, using local time.

Along with these basic functions, JavaScript 1.2 and later include UTC versions of several of the functions described previously. These are identical to the regular commands, but work with UTC instead of local time:

+   - getUTCDate() function gets the day of the month in UTC time.
+   - getUTCDay() function gets the day of the week in UTC time.
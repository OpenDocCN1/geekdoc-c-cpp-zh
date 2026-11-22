```
In [46]: days = mdates.DayLocator()

In [47]: date_fmt = mdates.DateFormatter('%Y-%m')

In [48]: fig, ax = plt.subplots()
    ...: plt.plot(dates, obs)
    ...: ax.xaxis.set_major_locator(months)
    ...: ax.xaxis.set_major_formatter(date_fmt)
    ...: ax.xaxis.set_minor_locator(days)
```

This produces the results in Figure 21-2.

![](bbox=[0.25, 0.25, 0.67, 0.48])

Figure 21-2: A properly formatted plot of dates

The date labels are now readable and, if your eyesight is good enough, you'll be able to count the proper number of tick marks for each day of the month. Locator functions are also available for other units such as hours, minutes, seconds, and weekdays. To learn more, visit the module documentation at https://matplotlib.org/stable/api/dates_api.html.

# Creating Naive vs. Aware Objects

Python datetime objects may be categorized as either naive or aware depending on whether they include time zone information. A naive object does not contain time zone information and can't locate itself relative to other datetime objects. With knowledge of metadata such as time zone and DST information, an aware object represents a specific and unambiguous moment in time that can be located with respect to other aware objects.

To generate an aware object, datetime and time objects have an optional time zone attribute, tzinfo, that is used to capture information about the offset from the coordinated universal time (UTC), the time zone name, and whether DST is in effect.

UTC is the successor to Greenwich Mean Time (GMT) and represents the primary time standard by which the world regulates clocks and time. Precision is usually in milliseconds, but submicrosecond precision is possible when using satellite signals. UTC does not change with the seasons, nor is it affected by DST. By working in UTC, you can confidently share your work and remove the need for fiddly time zone and similar corrections.
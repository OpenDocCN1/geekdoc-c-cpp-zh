When we ran that code, the current time was 1:02PM and the UTC time was 6:02PM. The difference is 5:00:00, which means five hours (no minutes or seconds). Our time is earlier, so our time zone is really UTC – 5 hours.

Not that if you subtract the earlier time from the later time you get a negative number, which can be misleading, as follows:

```
time_difference = (here_now - utc_now)
Difference: -1 day, 19:00:00
```

That's still five hours, really, because if you subtract 1 day and 19 hours from 24 hours (one day), you still get 5 hours. Tricky business. But keep in mind the left side of the time zone map is east, and the sun rises in the east in each time zone. So when it's rising in your time zone, it's already risen in time zones to the right, and hasn't yet risen in time zones to your left.

If you want to work directly with time zone names, you'll need to import some dateutils. In particular, you need gettz (short for get timezone) from the tz class of dateutil. So in your code, right after the line where you import datetime, use from dateutil.tz import gettz like this:

```
# import datetime and dateutil tz
import datetime as dt
from dateutil.tz import gettz
```

Afterwards, you can use gettz('name') to get time zone information for any time zone. Replace name with the name of the time zone from the Olson database. For example, America/New_York for USA Eastern Time, or Etc/UTC for UTC Time.

Figure 1-21 shows an example where we get the current date and time using datetime.now() with five different time zones — UTC and four USA time zones.

All the USA times are standard time because nobody in the USA is on daylight savings time (DST) in November. Let's see if it's smart enough to figure out daylight savings time if we schedule an event for some time in July, when the USA is on back on daylight savings time.

In this code (see Figure 1-22), we import datetime and gettz from dateutil, as we did in the previous example. But we're not concerned about the current time. We're concerned about an event scheduled for date and time of July 4, 2020 at 7:00 PM in our local time zone. So we define that using the following:

```
event = dt.datetime(2020, 7, 4, 19, 0, 0)
```
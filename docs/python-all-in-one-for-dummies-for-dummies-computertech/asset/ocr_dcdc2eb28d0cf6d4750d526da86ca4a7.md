```
```python
# Import datetime, give it an alias
import datetime as dt
# Import timezones from dateutil
from dateutil import tz

# UTC time right now
utc_now = dt.datetime.now(tz.tzutc())
print("UTC time right now: {0}".format(
utc_now))

# Convert to NY time
east = utc_now.astimezone(tz.gettz("America/New_York"))
print("Eastern: {0}".format(east))

# Convert to Chicago time
central = utc_now.astimezone(tz.gettz("America/Chicago"))
print("Central: {0}".format(central))

# UTC mountain time
mountain = utc_now.astimezone(tz.gettz("America/Denver"))
print("Mountain: {0}".format(mountain))

# Pacific time
pacific = utc_now.astimezone(tz.gettz("America/Los_Angeles"))
print("Pacific: {0}".format(pacific))
Friday 11/27/20 16:07 PM UTC
Friday 11/27/20 11:07 PM EST
Friday 11/27/20 11:07 PM CST
Friday 11/27/20 11:17 PM MST
Friday 11/27/20 10:07 PM PST
```
```

# FIGURE 1-21: The current date and time for five different time zones.

We didn't say anything about time zone in that date time, so it will automatically be for our time zone. That datetime is stored in a variable named event.

```
```python
# Import datetime and dateutil tz
import datetime as dt
from dateutil import tz

# July 4 event, 7:00pm time (no specific time zone).
event = dt.datetime(2020, 7, 4, 19, 0, 0)
event = event.replace(tzinfo=tz.tzlocal())
print("Event: {0}".format(event))

event_eastern = event.astimezone(tz.gettz("America/New_York"))
event_central = event.astimezone(tz.gettz("America/Chicago"))
print("Event Central: {0}".format(event_central))

event_mountain = event.astimezone(tz.gettz("America/Denver"))
event_pacific = event.astimezone(tz.gettz("America/Los_Angeles"))
event_utc = event.astimezone(tz.gettz("Etc/UTC"))
Local: 07/04/20 07:00 PM PDT
07/04/20 07:00 PM EDT
07/04/20 05:00 PM MDT
07/04/20 04:00 PM PDT
07/04/20 11:00 PM UTC
```
```

# FIGURE 1-22: Date and time for a scheduled event in multiple time zones.
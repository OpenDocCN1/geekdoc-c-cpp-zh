# Plotting with datetime Objects

Plotting dates can be messy due to the tendency of long date labels to overlap. In addition, standard plotting defaults don't consider proper time intervals when displaying ticks. To see an example using Matplotlib, in the console, enter the following:

```
In [40]: import datetime as dt
    import numpy as np
    ...: import matplotlib.pyplot as plt

In [41]: dates = [dt.date(2022, 1, 31),
    ...:     dt.date(2022, 2, 28),
    ...:     dt.date(2022, 3, 31),
    ...:     dt.date(2022, 4, 30)]

In [42]: obs = [5, 12, 25, 42]

In [43]: plt.plot(dates, obs);
```

This produces the unreadable results in Figure 21-1.

![](bbox=[0.23, 0.41, 0.66, 0.62])

Figure 21-1: Overlapping date labels on the x-axis

To handle dates when plotting, you must inform Matplotlib that it's dealing with datetime objects by importing the matplotlib.dates module. This specialized module is built on the datetime and third-party dateutil modules. Among its sophisticated plotting capabilities, it helps you define time scales using locator methods, which find and comprehend the types of dates you're using, such as months and years.

Let's rebuild the previous plot using matplotlib.dates. Remember to use CTRL-ENTER to prevent early execution when entering the code in line

```
In [48]: import matplotlib.dates as mdates

In [45]: months = mdates.MonthLocator()
```
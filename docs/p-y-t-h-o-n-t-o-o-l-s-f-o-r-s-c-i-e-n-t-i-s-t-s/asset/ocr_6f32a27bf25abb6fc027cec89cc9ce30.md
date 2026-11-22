# Shifting Dates with Offsets

In addition to working with frequencies, you can import offsets and use them to shift Timestamp and DatetimeIndex objects. Here's an example in which we import the Day class and use it to shift a famous date:

```
In [105]: from pandas.tseries.offsets import Day

In [106]: apollo_11_moon_landing = pd.to_datetime('1969, 7, 20')

In [107]: apollo_11_splashdown = apollo_11_moon_landing + 4 * Day()
In [108]: print(f"{apollo_11_splashdown.month}/{apollo_11_splashdown.day}")
7/24
```

You can also import DateOffset class and then pass it the time span as an argument:

```
In [109]: from pandas.tseries.offsets import DateOffset

In [110]: ts = pd.Timestamp('2021-02-23 09:10:11')

In [111]: ts + DateOffset(months=4)
Out[111]: Timestamp('2021-06-23 09:10:11')
```

A nice thing about DateOffset objects is that they honor DST transitions. You just need to import the appropriate class from pandas.tseries.offsets. Here's an example of shifting one hour across the vernal DST transition in the US Central time zone:

```
In [112]: from pandas.tseries.offsets import Hour

In [113]: pre_dst_date = pd.Timestamp('2022-03-13 1:00:00', tz='US/Central')

In [114]: pre_dst_date
Out[114]: Timestamp('2022-03-13 01:00:00-0600', tz='US/Central')

In [115]: post_dst_date = pre_dst_date + Hour()

In [116]: post_dst_date
Out[116]: Timestamp('2022-03-13 03:00:00-0500', tz='US/Central')
```

Note that the final datetime (03:00:00) is two hours later than the starting datetime (01:00:00), even though you shifted it one hour. This is due to crossing the DST transition.

Along these lines, you can combine two time series even if they are in different time zones. The result will be in UTC, as pandas automatically keeps track of the equivalent UTC timestamps for each time series.

To see the long list of available offsets, visit https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.tseries.offsets.DateOffset.html.
Finally, if you look at the previous printout of the csv_df DataFrame, you’ll see that the index values range from 0 to 2. This is by default, but there’s no reason why you can’t use datetime values as the index instead. In fact, datetime indexes can be helpful when doing things like plotting. So, let’s make the Date_UTC column the index for the DataFrame. In the console, enter the following:

```
In [80]: csv_df = csv_df.set_index('Date_UTC')
Out[80]:
                    Date  Obs
Date_UTC
2022-03-31 03:43:00+00:00  2022-03-31 03:43:00  deer
2022-09-31 05:05:00+00:00  2022-09-31 05:05:00  fox
2022-04-03 06:54:00+00:00  2022-04-01 06:54:00  cougar
```

To read more about the to_datetime() method, visit https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.html. You can find the documentation for dt.tz_localize() and dt.tz_convert() at https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_localize.html and https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_convert.html, respectively.

# Creating Date Ranges

Time series with a fixed frequency occur often in science for jobs as diverse as sampling waveforms in signal processing, observing target behaviors in psychology, recording stock market movements in economics, and logging traffic flow in transportation engineering. Not surprisingly, pandas ships with many standardized frequencies and tools that generate them, resample them, and infer them.

The pandas date_range() method returns a DatetimeIndex object with a fixed frequency. To generate an index composed of days, pass it a start and end date, as follows:

```
In [81]: day_index = pd.date_range(start='2/23/21', end='3/1/21')
Out[81]: day_index
DatetimeIndex(['2021-02-23', '2021-02-24', '2021-02-25', '2021-02-26',
               '2021-02-27', '2021-02-28', '2021-03-01'],
              dtype='datetime64[ns]', freq='D')
```

You can also pass it either a start date or an end date, along with the number of periods to generate (such as a number of days). In the following example, we start with a timestamp for a certain observation and ask for six periods:

```
In [83]: day_index = pd.date_range(start='2/23/21 12:59:59', periods=6)
In [84]: day_index
Out[84]:
```
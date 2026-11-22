Here's an example of making monthly periods:

```
In [99]: month_index = pd.period_range('2022-01-01', '2022-12-31', freq='M')
```

```
In [100]: month_index
Out[100]:
PeriodIndex(['2022-01', '2022-02', '2022-03', '2022-04', '2022-05', '2022-06',
               '2022-07', '2022-08', '2022-09', '2022-10', '2022-11', '2022-12'],
              dtype='period[M]')
```

With the asfreq() method, you can convert an existing period to another frequency. Here's an example in which we convert the month_index variable's period to hours, anchored on the first hour of each month.

```
In [101]: hour_index = month_index.asfreq('H', how='start')
```

```
In [102]: hour_index
Out[102]:
PeriodIndex(['2022-01-01 00:00', '2022-02-01 00:00', '2022-03-01 00:00',
               '2022-04-01 00:00', '2022-05-01 00:00', '2022-06-01 00:00',
               '2022-07-01 00:00', '2022-08-01 00:00', '2022-09-01 00:00',
               '2022-10-01 00:00', '2022-11-01 00:00', '2022-12-01 00:00'],
              dtype='period[H]')
```

To read more about the pandas Period class and the asfreq() method, visit https://pandas.pydata.org/docs/reference/api/pandas.Period.html and https://pandas.pydata.org/docs/reference/api/pandas.Period.asfreq.html, respectively.

# Creating Time Deltas

The timedelta_range() method creates TimedeltaIndex objects. It behaves similarly to date_range() and period_range():

```
In [103]: pd.timedelta_range(start='1 day', periods = 5)
Out[103]: TimedeltaIndex(['1 days', '2 days', '3 days', '4 days', '5 days'],
             dtype='timedelta64[ns]', freq='D')
```

In the television drama Lost, a character had to enter a code and push a button every 108 minutes to avert some unknown catastrophe. With the timedelta_range() method and a frequency argument, he could schedule his day around this requirement. Assuming he last pushed the button at midnight, he won't be getting much uninterrupted sleep:

```
In [104]: pd.timedelta_range(start="1 day", end="2 day", freq="108min")
Out[104]:
TimedeltaIndex(['1 days 01:48:00', '1 days 03:36:00',
                '1 days 05:24:00', '1 days 07:12:00', '1 days 09:00:00',
                '1 days 10:48:00', '1 days 12:36:00', '1 days 14:24:00',
                '1 days 16:12:00', '1 days 18:00:00', '1 days 19:48:00',
                '1 days 21:36:00', '1 days 23:24:00'],
               dtype='timedelta64[ns]', freq='108T')
```
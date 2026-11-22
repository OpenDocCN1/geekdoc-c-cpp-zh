In the sections that follow, we'll look at these various concepts and the methods used to create them. For more detail, you can visit the official documentation at https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html.

# Parsing Time Series Information

To create a timestamp representing the time for a particular event, use the Timestamp class:

```
In [59]: import pandas as pd

In [60]: ts = pd.Timestamp('2021, 2, 23 00:00:00')

In [61]: ts
Out[61]: Timestamp('2021-02-23 00:00:00')
```

Likewise, to create a DateTimeIndex object, use the DateTimeIndex class:

```
In [62]: dti = pd.DatetimeIndex(['2022-03-31 14:39:00',
                                   '2022-04-01 00:00:00'])

In [63]: dti
Out[63]: DatetimeIndex(['2022-03-31 14:39:00', '2022-04-01 00:00:00'],
                       dtype='datetime64[ns]', freq=None)
```

For existing data, the pandas.to_datetime() method converts scalar, array-like, dictionary-like, and pandas series or DataFrame objects to pandas datetime64[ns] objects. This lets you easily parse time series information from various sources and formats.

To see what I'm talking about, in the console, enter the following:

```
In [64]: import numpy as np
         ...: from datetime import datetime
         ...: import pandas as pd

In [65]: dti = pd.to_datetime(['2/23/2021',
                               ...: np.datetime64('2021-02-23'),
                               ...: datetime(2022, 2, 23)])

In [66]: dti
Out[66]: DatetimeIndex(['2021-02-23', '2022-02-23', '2022-02-23'],
                       dtype='datetime64[ns]', freq=None)
```

In this example, we passed a list of dates in three different formats to the to_datetime() method. These included a string, a NumPy datetime64 object, and a Python datetime object. The method returned a pandas DatetimeIndex object that consistently stores the dates as datetime64[ns] objects in ISO 8601 format (year-month-day).
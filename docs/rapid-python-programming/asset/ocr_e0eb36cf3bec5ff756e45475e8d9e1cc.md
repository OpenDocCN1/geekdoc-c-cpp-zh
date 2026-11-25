20161010,116.0500,116.7500,114.7200,115.0200,36236000

The type of 'URL' you choose will determine the type of data received. '1y' equals a year average. '10d' equals '5' min average.

1483112641,116.1700,116.2700,116.1600,116.2000,177700
1483112940,116.0800,116.1700,116.0500,116.1602,276500
1483113240,116.0600,116.1400,116.0400,116.0850,226500
1483113540,116.2094,116.2300,116.0600,116.0700,222600
1483113841,116.2400,116.2500,116.1700,116.2000,180900
1483114140,116.2299,116.2500,116.1835,116.2403,119900
1483114440,116.1800,116.2600,116.1700,116.2250,166200
1483114740,116.2850,116.3000,116.1899,116.1899,152600

You can extract time and date as follows:

```
>>> import calendar
>>> time.gmtime(1483131600)
time.struct_time(tm_year=2016, tm_mon=12, tm_mday=30, tm_hour=21, tm_min=0,
tm_sec=0, tm_wday=4, tm_yday=365, tm_isdst=0)
>>>
```

+   1. Graphics You can use Matplotlib to graph your results if you save it to file. You will need to convert intradata epoch time to standard date format.

Get stock data:

```
#chart.py
import time
import datetime
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.ticker as mticker
import matplotlib.dates as mdates
mystock='AAPL'
def GData(stock):
    stockFile=stock+".txt"
    date,closep,highp,lowp,openp,volume= np.loadtxt
    (stockFile,delimiter=',',unpack=True,
    converters={0: mdates.strpdate2num('%Y%m%d')})
    fig=plt.figure()
    ax1=plt.subplot(1,1,1) # how much by how much by
    ax1.plot(date,openp)
    ax1.plot(date,highp)
```
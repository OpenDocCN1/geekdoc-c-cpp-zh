The method can accommodate times as well as dates:

```
In [67]: dates = [ '2022-3-31 14:39:00',
...:           '2022-4-1 00:00:00',
...:           '2022-4-2 00:00:20',
...:           ']
```

```
In [68]: dti = pd.to_datetime(dates)
```

```
In [69]: dti
Out[69]:
DatetimeIndex([('2022-03-31 14:39:00', '2022-04-01 00:00:00',
'2022-04-02 00:00:20', 'NaT'],
dtype='datetime64[ns]', freq=None)
```

In this example, we passed a list of both dates and times, which were all correctly converted. Note that we included an empty item ('') at the end of the list. The to_datetime() method converted this entry into a NaT (Not a Time) value, which is the timestamp equivalent of the pandas NaN (Not a Number) value that you learned about in the previous chapter.

The to_datetime() method also works with pandas DataFrames. Let's look at an example in which you have recorded (in Microsoft Excel) the date and time a trail camera captured an image of an animal. You've exported the spreadsheet as a .csv file that you now want to load and parse using pandas.

To create the .csv file, in a text editor such as Notepad or TextEdit, enter the following and then save it as camera_1.csv:

```
Date,Obs
3/30/22 11:43 PM,deer
3/31/22 1:05 AM,fox
4/1/22 2:54 AM,cougar
```

Back in the console, enter the following to read the file in as a DataFrame (substitute your path to the .csv file):

```
In [70]: csv_df = pd.read_csv('C:/Users/hanna/camera_1.csv')
```

```
In [71]: csv_df
Out[71]:
        Date        Obs
0 3/30/22 11:43 PM  deer
1  3/31/22 1:05 AM   fox
2  4/1/22 2:54 AM  cougar
```

To convert the Date column to ISO 8601 format, enter the following:

```
In [72]: csv_df['Date'] = pd.to_datetime(csv_df['Date'])
```

```
In [73]: csv_df
Out[73]:
```
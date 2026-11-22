```
```python
In [25]: now.strftime('%x')
Out[25]: '10/30/22'

In [26]: now.strftime('%X, %b %d, %Y')
Out[26]: 'Sunday, October 30, 2022'

In [27]: now.strftime('%c')
Out[27]: 'Sun Oct 30 09:14:00 2022'
```
```

You can find more formatting directives at https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Period.strftime.html.

# # Converting Strings to Dates and Times

Sometimes, you might need to import date and time information from a file rather than creating it yourself. If the input data is in string format, you'll need to convert the strings into dates. This is basically the opposite of the operation we performed in the previous section, and you can do this using either the datetime.strptime.parse() method or the datetime.strptime() method. The third-party dateutil date utility package extends the datetime module and is automatically installed with pandas.

For console datetime formats, use the parse() method for convenience.

```
```python
In [28]: from dateutil.parser import parse
```
```

The parse() method can handle most date representations. If you enter the month before the day, as in the US, it will honor this convention in the datetime object:

```
```python
In [29]: parse('Oct 31, 2022, 11:59 PM')
Out[29]: datetime.datetime(2022, 10, 31, 23, 59)
```
```

For locales where the day comes before the month, set the dayfirst argument to True:

```
```python
In [30]: parse('2/10/2022', dayfirst=True)
Out[30]: datetime.datetime(2022, 10, 2, 0, 0)
```
```

Let's look at a real-world example. Suppose that you've recorded, by date, the type of animal captured in a trail camera. You've loaded the data as a list and want to replace the dates in string format with datetime objects:

```
```python
In [31]: data = ['2022/10/31', 'bobcat',
'2022/11/1', 'fox',
'2022/11/2', ['bobcat', 'opossum']]
```
```

```
```python
In [32]: data_dt = data.copy()
```
```
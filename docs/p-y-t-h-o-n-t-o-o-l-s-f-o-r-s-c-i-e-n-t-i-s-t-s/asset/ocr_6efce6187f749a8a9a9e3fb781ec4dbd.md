# Table 21-1: Data Types in the Python datetime Module

| Datatype | Description |
| :--- | :--- |
| date | Gregorian calendar date in year, month, day format |
| datetime | Combined date and time types |
| time | Twenty-four hour (military) time in hours, minutes, seconds, and microseconds |
| timedelta | Difference between two datetime objects in days, seconds, and microseconds |
| tzinfo | Time zone information |

To access date and time data in the now object, or any other timestamp, use its datetime attributes, called with dot notation:

```
```python
In [5]: now.day
Out[5]: 27
```
```

```
```python
In [6]: now.hour
Out[6]: 17
```
```

```
```python
In [7]: now.minute
Out[7]: 51
```
```

```
```python
In [8]: now.microsecond
Out[8]: 382489
```
```

To extract the date and time objects, call datetime methods with the same name:

```
```python
In [9]: now.date()
Out[9]: datetime.date(2022, 10, 27)
```
```

```
```python
In [10]: now.time()
Out[10]: datetime.time(17, 51, 26, 382489)
```
```

# Assigning Timestamps and Calculating Time Delta

To assign a timestamp to a variable, pass datetime() the date and time in the year-month-day-hour-minute-second-microsecond format:

```
```python
In [11]: ts = datetime(1976, 7, 4, 0, 0, 1, 1)
```
```

To view it as a string, pass the variable to Python's built-in str() function:

```
```python
In [12]: str(ts)
Out[12]: '1976-07-04 00:00:01.000001'
```
```
The process of converting from one data type to another is known as type casting. This can occur implicitly, as in the previous example, or explicitly, in which you use predefined functions. Explicit type casting is commonly used on user input, to ensure that the input values are the proper type for subsequent operations.

With Python, you can convert integers to floats in several ways. One is to combine them in the same mathematical operation. Notice that adding a float value to an integer turns that integer into a float:

```
```python
In [36]: x = 5
```
```

```
```python
In [37]: type(x)
Out[37]: int
```
```

```
```python
In [38]: x += 0.0
```
```

```
```python
In [39]: type(x)
Out[39]: float
```
```

You can also explicit type casting with the float() built-in function:

```
```python
In [40]: x = float(5)
```
```

If x is an integer, the following would work as well:

```
```python
In [41]: x = float(x)
```
```

To convert a float into an integer, use the int() built-in function:

```
```python
In [42]: y = 5.8
```
```

```
```python
In [43]: y = int(y)
```
```

```
```python
In [44]: y
Out[44]: 5
```
```

Note that int() simply drops the decimal part and keeps the whole number to the left of the decimal point. If you want to account for any fractional remainder, you'll need to use rounding:

# Rounding

To round a floating-point number up or down to the nearest integer rather than just remove the decimal part, you'll want to use the built-in round() function. In the following example, we use round() to convert the float 5.89 to the nearest integer, 6:

```
```python
In [45]: y = 5.89
```
```

```
```python
In [46]: y = round(5.89)
```
```

```
```python
In [47]: y
Out[47]: 6
```
```
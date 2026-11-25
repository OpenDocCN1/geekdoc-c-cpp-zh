to a float like this:

```
x = 3
y = float(x) # y is now a float with the value 3.0
```

You can also convert a float to an int by using the int() function, but keep in mind that this will truncate the decimal part of the float. For example,

```
x = 3.7
y = int(x) # y is now an int with the value 3
```

You can convert a number to a complex type by using the complex() function. You can pass in two arguments to the function, the real part, and the imaginary part, separated by a + or - sign. For example

```
x = 3
y = 4
z = complex(x, y) # z is now a complex number with the value 3+4j
```

It's also possible to convert a string representation of a number to a number type using the int(), float(), and complex() functions. For example

```
x = "-3.14"
y = float(x) # y is now a float with the value 3.14
```

# 5.1.2 Python Mathematical Functions

There are many built-in mathematical functions in Python that are included in the math module. Here is a table of some of the most commonly used ones:

Table 5.1: mathematical functions

| Function | Description |
|---|---|
| math.ceil(x) | Returns the smallest integer greater than or equal to x |
| math.floor(x) | Returns the largest integer less than or equal to x |
| math.exp(x) | Returns e raised to the power of x |
| math.log(x, base) | Returns the logarithm of x to the specified base (default is e) |
| math.log2(x) | Returns the base-2 logarithm of x |
| math.log10(x) | Returns the base-10 logarithm of x |
| math.pow(x, y) | Returns x raised to the power of y |
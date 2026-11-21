```
>> [n, d] = numden(ans)
n =
5
d =
6
```

```
>> [n, d] = numden((x^3 + x^2)/x)
n =
x^2 * (x + 1)
d =
x
```

# 15.3.3 Displaying expressions

The pretty function will display these expressions using exponents. For example:

```
>> b = sym('1/x^2')
b =
x^2
```

```
>> pretty(b)
  2
  x
```

There are several plot functions in MATLAB with names beginning with “ez” that perform the necessary conversions from symbolic expressions to numbers and plot them. For example, the function ezplot will draw a two-dimensional plot in the x-range from –2 pi to 2 pi, with the expression as the title. The expression

```
>> ezplot('(x^3 + 3 * x^2 - 2')
```

![](bbox=[0.1, 0.58, 0.55, 0.88])

produces the figure that is shown in Figure 15.7. The domain for the ezplot function can also be specified; for example, to change the x-axis to the range 0 to pi, it is specified as a vector. The result is shown in Figure 15.8.

```
>> ezplot('cos (x)', [0 pi])
```

# 15.3.4 Solving equations

We’ve seen already several methods for solving simultaneous linear equations, using a matrix representation. MATLAB can also solve sets of equations using symbolic math.

FIGURE 15.7 Plot produced using ezplot
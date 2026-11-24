character positions. For example, the value 4.85 requires four output positions, not three.
If x contains the value 4.85, the statement

```
cout << setw(4) << x << endl
     << setw(6) << x << endl
     << setw(3) << x << endl;
```

produces the following output:

```
4.85
4.85
4.85
```

In the third line, a fieldwidth of 3 isn't sufficient, so the field automatically expands to ac-
commodate the number.

Several other issues arise when we are working with the output of floating-point numbers.

First, large floating-point values are printed in scientific (E) notation. The value 123456789.5
may print on some systems as

```
1.23457e+08
```

You can use the manipulator named fixed to force all subsequent floating-point output to
appear in decimal form rather than scientific notation:

```
cout << fixed << 3.8 * x;
```

Second, if the number is a whole number, C++ doesn't print a decimal point. Thus the
value 95.0 is output as

```
95
```

To force decimal points to be displayed in subsequent floating-point output, even for whole
numbers, you can use the manipulator showpoint:

```
cout << showpoint << floatVar;
```

Third, you often would like to control the number of decimal places (digits to the right
of the decimal point) that are displayed. If your program is supposed to print the 5% sales
tax on a certain amount, for example, the statement

```
cout << "Tax is $" << price * 0.05;
```

may produce the following output:

```
Tax is $17.7435
```

Obviously, you would prefer to display the result to two decimal places. To do so, use the
setprecision manipulator as follows:

```
cout << fixed << setprecision(2) << "Tax is $" << price + 0.05;
```
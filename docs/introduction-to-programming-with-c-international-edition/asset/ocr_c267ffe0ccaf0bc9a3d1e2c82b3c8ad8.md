# 4.10.2 fixed Manipulator

Sometimes, the computer automatically displays a large floating-point number in scientific notation. On the Windows machine, for example, the statement

```
cout << 232123434.357;
```

displays

```
2.32123e+08
```

You can use the fixed manipulator to force the number to be displayed in nonscientific notation with a fixed number of digits after the decimal point. For example,

```
cout << fixed << 232123434.357;
```

displays

```
232123434.357000
```

By default, the fixed number of digits after the decimal point is 6. You can change it using the fixed manipulator along with the setprecision manipulator. When it is used after the fixed manipulator, the setprecision manipulator specifies the number of digits after the decimal point. For example,

```
double monthlyPayment = 345.4567;
double totalPayment = 78676.887234;
cout << fixed << setprecision(2)
<< monthlyPayment << endl
<< totalPayment << endl;
```

displays

```
345.46
78676.89
```

# 4.10.3 showpoint Manipulator

By default, floating-point numbers that do not have a fractional part are not displayed with a decimal point. You can use the fixed manipulator to force the floating-point numbers to be displayed with a decimal point and a fixed number of digits after the decimal point. Alternatively, you can use the showpoint manipulator together with the setprecision manipulator.

For example,

```
cout << setprecision(6);
cout << 1.23 << endl;
cout << showpoint << 1.23 << endl;
cout << showpoint << 123.0 << endl;
```

displays

```
1.23
1.23000
123.000
```

The setprecision(6) function sets the precision to 6. So, the first number 1.23 is displayed as 1.23. Because the showpoint manipulator forces the floating-point number to be
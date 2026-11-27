digits to be displayed and is printed right justified in a field width of eight characters. However, the result is clearly not what is desired. In just a moment, we'll look at another manipulator that provides additional control over the format of the output.

# The fixed Manipulator

If a number is too large to print using the number of digits specified with setprecision, many systems print it in scientific notation. For example, here is the output of Program 2-18 with larger numbers being input:

```
Enter the sales for day 1: 145798.90[Enter]
Enter the sales for day 2: 208644.45[Enter]
Enter the sales for day 3: 199464.31[Enter]

Sales Figures
-------------
Day 1: 1.45799e+05
Day 2: 2.08644e+05
Day 3: 1.99464e+05
```

To prevent this, you can use another stream manipulator, fixed, which indicates that floating-point output should be printed in fixed-point, or decimal, notation.

```
cout << fixed;
```

What is perhaps most important about the fixed manipulator, however, is that when the setprecision manipulator is used in conjunction with fixed, it behaves in a new way. It specifies the number of digits to be displayed after the decimal point of a floating-point number rather than the total number of digits to be displayed. This is usually what we want. For example, if we rewrite line 25 of Program 2-18 as

```
cout << fixed << setprecision(2);
```
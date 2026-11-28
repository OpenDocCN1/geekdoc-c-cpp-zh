# Program 3-17 (continued)

```
15
16    return 0;
17 }
```

# Program Output

```
6
6.00000
6.0
6.00
```

When x is printed the first time, in line 11, none of the manipulators have been set yet. Therefore, since the value being displayed requires no decimal digits, only the number 6 is displayed. When x is printed the second time, in line 12, the showpoint manipulator has been set, so a decimal point followed by zeroes is displayed. However, since the setprecision manipulator has not yet been set, we have no control over how many zeroes are to be printed, and 6.00000 is displayed. When x is printed the third time, in line 13, the setprecision manipulator has been set. However, because the fixed manipulator has not yet been set, setprecision(2) indicates that two significant digits should be shown, and 6.0 is displayed. Finally, when x is printed the final time, in line 14, the fixed and setprecision manipulators have both been set, specifying that exactly two decimal digits are to be printed, so 6.00 is displayed.

Actually, when the fixed and setprecision manipulators are both used, it is not necessary to use the showpoint manipulator. For example,

```
cout << fixed << setprecision(2);
```

will automatically display a decimal point before the two decimal digits. However, many programmers prefer to use it anyway as shown here:

```
cout << fixed << showpoint << setprecision(2);
```

# The left and right Manipulators

Normally, as you have seen, output is right-justified. This means if the field it prints in is larger than the value being displayed, it is printed on the far right of the field, with leading blanks. There are times when you may wish to force a value to print on the left side of its field, padded by blanks on the right. To do this you can use the left manipulator. It remains in effect until you use a right manipulator to set it back. These manipulators can be used with any type of value, even a string.
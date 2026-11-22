Using the setf() function, you can also combine format flags using the bitwise OR operator (|). The following statements, when placed together, produce output that is signed, in base 10 format, and with six significant digits—the output appears as +4.00000.

```
cout.setf(ios::showpos | ios::dec | ios::showpoint);
cout << 4.0;
```

# USING THE width() FUNCTION

You can change the output field width with the iostream member width() function. This function defines the size of the output field in which the next output will be displayed. By default, the argument will be right-aligned in this field. Of course, you can use the ios::left format flag to change the default alignment. For example, the following pair of statements produces three blanks followed by 13, for a total output of five characters.

```
cout.width(5);
cout << 13;
```

The width() function applies only to the first subsequent field to be output. As a result, you must call it each time you want a width specification to take effect. For example, the program in Figure 13-12 produces the output shown in Figure 13-13. The width is set to 10 before an output loop begins, then the constant value 22 displays in a loop. The width setting applies only to the first instance of 22; the remaining 22s are not assigned a field width. In the second loop in the program in Figure 13-12, the width() function appears within the loop, so it is called again each time before 33 is displayed, and the 33 is right-aligned in a 10-space field each time it appears.

![](bbox=[0.19, 0.57, 0.54, 0.88])

Figure 13-12 Program that demonstrates the width() function
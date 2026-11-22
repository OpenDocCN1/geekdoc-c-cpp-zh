# Formatting Values of Type int

Specifying the format of an integer value displayed by a C program is fairly easy. You simply add a number between the $ and the d of the %d placeholder in the printf format string. This number specifies the field width—the number of columns to use for the display of the value. The statement

```
printf("Results: %3d meters = %4d ft. %2d in.\n",
 meters, feet, inches);
```

indicates that 3 columns will be used to display the value of meters, 4 columns will be used for feet, and 2 columns will be used for inches (a number between 6 and 11). If meters is 21, feet is 68, and inches is 11, the program output will be

```
Results: 21 meters = 68 ft. 11 in.
```

In this line, notice that there is an extra space before the value of meters (21) and two extra spaces before the value of feet (68). The reason is that the placeholder for meters (%3d) allows space for 3 digits to be printed. Because the value of meters is between 10 and 99, its two digits are displayed right-justified, preceded by one blank space. Because its placeholder for feet (%4d) allows room for 4 digits, printing its two-digit value right-justified leaves two extra blank spaces. We can use the placeholder %2d to display any integer value between –9 and 99. The placeholder %4d works for values in the range –999 to 9999. For negative numbers, the minus sign is included in the count of digits displayed.

Table 2.14 shows how two integer values are displayed using different format string placeholders. The character * represents a blank character. The last line shows that C expands the field width if it is too small for the integer value displayed.

# Formatting Values of Type double

To describe the format specification for a type double value, we must indicate both the total field width needed and the number of decimal places desired. The total field width should be large enough to accommodate all digits before and after the decimal point. There will be at least one digit before the decimal point because a

| Value | Format | Displayed Output | Value | Format | Displayed Output |
|---|---|---|---|---|---|
| 234 | %4d | 234 | -234 | %4d | -234 |
| 234 | %5d | 234 | -234 | %5d | -234 |
| 234 | %6d | 234 | -234 | %6d | -234 |
| 234 | %1d | 234 | -234 | %2d | -234 |

field width the number of columns used to display a value
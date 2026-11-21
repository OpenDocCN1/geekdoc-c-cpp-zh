Number formats also include the decimal point separator (.), the thousands separator (,), and the fraction separator (/). You can use the thousands separator to separate a number in groups of 1,000 or to scale a number by a multiple of 1,000. The fraction separator displays decimal values as fractions. The general syntax is

```
placeholder/placeholder
```

where _placeholder_ is one or more of the custom format placeholders. Excel displays the fraction that best approximates the decimal value. You can also specify the denominator for the fraction to convert the decimals to halves, quarters, and so forth. Figure A-13 provides examples of the thousands and fraction separators.

# Figure A-13 Examples of thousands and fraction separators

| Value | Custom Format | Appearance |
| :--- | :--- | :--- |
| 12000 | #,### | 12,000 |
| 12000 | #, | 12 |
| 12200000 | 0.0,, | 12.2 |
| 5.4 | # ##/## | 5 2/5 |

You can combine all of the numeric format codes in a single custom format. If you don't specify a numeric code for data values, Excel uses the General format code, which hides all insignificant zeros.

Shirley wants utensils rental displayed as a number with two decimal positions followed by the letter “p” to indicate paid. You’ll create a custom format for the utensils rental costs.

+   **To create a custom format for the utensils rental cost:**
+   
+   1. Select the range G2:G45.
+   2. On the Home tab, in the Number group, click the Dialog Box Launcher. The Format Cells dialog box opens with the Number tab displayed.
+   3. In the Category box, click Custom. You will enter a custom format to display the numbers to the nearest thousand.
+   4. In the Type box, select the text General, and then type .00?p as the custom format code. See Figure A-14.
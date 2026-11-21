# Using the LEN and LEFT Functions

The Zip column in the Members worksheet includes zip codes in both five-digit and 10-digit formats. Shirley wants only the five-digit component of the zip code. You can use the LEN and LEFT functions nested in an IF function to convert all of the zip codes to the shorter form. The IF function uses the LEN function to test whether the zip code has 10 digits. If true (the zip code has 10 digits), the LEFT function displays the first five digits in the cell. If false (the code does not have 10 digits), all the digits in the cell are displayed.

The LEN function returns the number of characters (length) of the specified string. Cell C6 stores the text “Laurel, mt” so the formula

```
=LEN(C6)
```

returns 10, which is the number of characters, including spaces, in “Laurel, mt.” You will use the LEN function to determine how many characters are in each cell of the Zip column.

The LEFT function returns a specified number of characters from the beginning of the string. To extract the five-digit zip code from the zip code 59006-0999 stored in cell D5, you use the following formula to return 59006:

```
=LEFT(D5, 5)
```

The following formula shows the LEN and LEFT functions nested in an IF function to display a five-digit zip code:

```
=IF(LEN([Zip])=10,LEFT([Zip],5),[Zip])
```

Before you enter the IF function to extract the five-digit zip code, you need to prepare the worksheet. First, you need to insert a new column to the left of the Phone # column. Then, you will copy the zip code data into the new column, pasting the data as values so you can use the data in a formula. The results of the formula will appear in the new column as well.

+   **To extract the five-digit zip code from the Zip column:**
+   
+   1. Select cell E2. You’ll insert the table column to the left of this column.
+   
+   2. On the ribbon, click the Home tab.
+   
+   3. In the Cells group, click the Insert button arrow, and then click Insert Table Columns to the Left. A new column named Column1 is inserted with the Text number format, which is the same format as the Zip column (column D). The columns in the worksheet automatically adjust as you add new columns. For example, the phone number in cell F2 changed to 4.063E+09. You will adjust column widths later, so you don’t need to be concerned about these automatic adjustments.
+   
+   4. Select the range E2:E45. Because the range is formatted as Text, you cannot enter a formula in a cell. You need to change the formatting of the selected range.
+   
+   5. On the Home tab, in the Number group, click the Dialog Box Launcher. The Format Cells dialog box opens with the Number tab displayed.
+   
+   6. In the Category box, click General, if necessary and then click the OK button. Now, you can enter the formula in cell E2.
+   
+   7. Select cell E2, and then click the Insert Function button fx next to the formula bar. The Insert Function dialog box opens.
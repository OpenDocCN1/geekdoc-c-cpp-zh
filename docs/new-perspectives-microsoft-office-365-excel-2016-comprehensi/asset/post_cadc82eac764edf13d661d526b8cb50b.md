
second column. Finally, range_lookup is an optional argument that specifies whether the lookup should be done as an exact match or an approximate match. For an exact match, you set the range_lookup value to FALSE. For approximate match lookups, you set the range_lookup value to TRUE. The default is to assume an approximate match. For example, the following formula performs an exact match lookup using the text "CS6478" as the compare value and the data in the range N20:Q27 (shown in Figure 3-32) as the lookup table:

**TIP**
If the VLOOKUP function cannot find the lookup value in the lookup table, it returns the #N/A error value.

=VLOOKUP ("CS6478", N20:Q27, 4, FALSE)

The function looks through the compare values in the first column of the table to locate the "CS6478" entry. When the exact entry is found, the function returns the corresponding value in the fourth column of the table, which in this case is 2795.

Jane wants you to retrieve information about the CS6478 hybrid she uses at Wingait Farm and then display that information in the range B16:B18 on the Growth worksheet. You’ll use a VLOOKUP function to retrieve yield information about the hybrid.

### To use the VLOOKUP function to find yield information for hybrid CS6478:

- 1. In cell B15, enter the hybrid CS6478.
- 2. Click cell B16, and then click the Insert Function button to the left of the formula bar. The Insert Function dialog box opens.
- 3. Click the Or select a category box, and then click Lookup & Reference in the list of function categories.
- 4. Scroll down the Select a function box, and then double-click VLOOKUP. The Function Arguments dialog box for the VLOOKUP function opens.
- 5. In the Lookup_value box, type $B$15 as the absolute reference to the hybrid name, and then press the Tab key. The insertion point moves to the Table_array box.
- 6. In the Growth worksheet, select the range N20:Q27 as the Table_array value, press the F4 key to change the range reference to the absolute reference $N$20:$Q$27.
- 7. Press the Tab key. The insertion point moves to the Col_index_num box. Yield information is stored in the second column of the lookup table.
- 8. Type 2 in the Col_index_num box to return information from the second column of the lookup table, and then press the Tab key. The insertion point moves to the Range_lookup box.
- 9. Type FALSE in the Range_lookup box to perform an exact match lookup. See Figure 3-33.

**TIP**
Exact matches are not case sensitive, so the lookup values False, false, and FALSE are considered the same.

### Figure 3-33 Function Arguments dialog box for the VLOOKUP function

![](img/bfb362756a85d7209eea121a5a434438_207_0.png)

- 10. Click the OK button. The dialog box closes and the formula =VLOOKUP($B$15, $N$20:$Q$27, 2, FALSE) is entered in cell B16. "Very Good," which is the yield associated with the CS6478 hybrid, is displayed in the cell. See Figure 3-34.

### Figure 3-34 VLOOKUP function results

![](img/bfb362756a85d7209eea121a5a434438_207_1.png)

Jane wants to see the stalk height and the GDD information about the hybrid CS6478. You will use AutoFill to copy the VLOOKUP function into the other cells in the Hybrid Summary table.

### To display other information about the hybrid CS6478:

- 1. Click cell B16 to select it, and then drag the fill handle over the range B16:B18 to copy the VLOOKUP formula into cells B17 and B18. The text "Very Good" appears in cells B17 and B18, because the formula is set up to retrieve text from the second column of the lookup table.

You need to edit the formulas in cells B17 and B18 to retrieve information from the third and fourth columns of the lookup table, respectively.

- 2. Double-click cell B17 to enter into Edit mode, change the third argument from 2 to 3, and then press the Enter key. The value Medium for the hybrid's stalk height appears in cell B17.

- 3. Double-click cell B18 to enter into Edit mode, change the third argument from 2 to 4, and then press the Enter key. The value 2795 for the hybrid's GDD appears in cell B18. See Figure 3-35.

### Figure 3-35 VLOOKUP function results for other columns

![](img/bfb362756a85d7209eea121a5a434438_208_0.png)

stalk height for the CS6478 hybrid when the hybrid reaches maturity

Based on the values in the lookup table, the CS6478 hybrid will reach maturity and be ready for harvesting after 2795 Growing Degree Days. Jane wants you to add a column of values to the growth table that indicates for each date, whether the corn crop has reached maturity and is ready for harvesting. To create this column, you will need to use a logical function.

## Working with Logical Functions

A logical function is a function that returns a different value depending on whether the given condition is true or false. That condition is entered as an expression, such as A5=3. If cell A5 is equal to 3, this expression and condition are true; if cell A5 is not equal to 3, this expression and condition are false. The most commonly used logical function is the IF function. The syntax of the IF function is

```
IF(condition, value_if_true, value_if_false)
```

where condition is an expression that is either true or false, value_if_true is the value returned by the function if the expression is true, and value_if_false is the value returned if the expression is false.

The value returned by the IF function can be a number, text, a date, a cell reference, or a formula. For example, the following formula tests whether the value in cell A1 is equal to the value in cell B1, returning 100 if those two cells are equal and 50 if they're not.

```
=IF(A1=B1,100,50)
```

**TIP**
To apply multiple logical conditions, you can nest one IF function within another.

In many cases, you will use cell references instead of values in the IF function. The following formula, for example, uses cell references, returning the value of cell C1 if A1 equals B1; otherwise, it returns the value of cell C2:

```
=IF(A1=B1,C1,C2)
```

The = symbol in these formulas is a comparison operator that indicates the relationship between two parts of the logical function's condition. Figure 3-36 describes other comparison operators that can be used within logical functions.

### Figure 3-36 Logical comparison operators

| Operator | Expression | Tests |
| :--- | :--- | :--- |
| = | A1 = B1 | If the value in cell A1 is equal to the value in cell B1 |
| > | A1 > B1 | If the value in cell A1 is greater than the value in cell B1 |
| < | A1 < B1 | If the value in cell A1 is less than the value in cell B1 |
| >= | A1 >= B1 | If the value in cell A1 is greater than or equal to the value in cell B1 |
| <= | A1 <= B1 | If the value in cell A1 is less than or equal to the value in cell B1 |
| <> | A1 <> B1 | If the value in cell A1 is not equal to the value in cell B1 |

The IF function also works with text. For example, the following formula tests whether the value of cell A1 is equal to "yes":

```
=IF(A1="yes","done","restart")
```

If the condition is true (the value of cell A1 is equal to "yes"), then the formula returns the text "done"; otherwise, it returns the text "restart".

For each day in the growth record of the corn crop, Jane wants to know whether the cumulative GDD value is greater than or equal to the GDD value on which the hybrid reaches maturity and is ready for harvesting. If the crop is ready for harvesting, she wants the cell to display the text "Yes"; otherwise, it should display the text "No". You’ll use the IF function to do this.

- **To enter the IF function to specify whether the corn is ready for harvesting:**
- 1. Click cell K5 to select it. You’ll enter the IF function in this cell.
- 2. On the Formulas tab, in the Function Library group, click the Logical button to display the list of logical functions, and then click IF. The Function Arguments dialog box for the IF function opens.
- 3. In the Logical_test box, enter expression J5>=$B$18 to test whether the cumulative GDD value is greater than the maturity value in cell B18.
- 4. Press Tab key to move the insertion point to the Value_if_true box, and then type "Yes" as the value if the logical test is true.
- 5. Press Tab key to move the insertion point to the Value_if_false box, and then type "No" as the value if the logical test is false. See Figure 3-37.

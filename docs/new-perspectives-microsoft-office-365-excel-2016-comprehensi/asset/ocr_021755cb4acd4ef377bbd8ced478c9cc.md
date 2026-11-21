# Counting Text

Excel has another important function for counting cells—the COUNTA function. This function counts the number of cells that contain any entries, including numbers, dates, or text. The syntax of the COUNTA function is

```
COUNTA(value1 [, value2 , ... ])
```

where value1 is the first item or cell reference containing the entries you want to count. The remaining optional value arguments are used primarily when you want to count entries in nonadjacent ranges. The COUNTA function should be used for text data or for data in which you need to include blanks as part of the total.

You'll use the COUNT function to tally how many years of data are included in the corn yield history.

# To count the number of years in the corn yield history:

+   1. Go to the Yield History worksheet, and then click cell B5. You'll enter the COUNT function in this cell.
+   
+   2. Type =COUNT( to begin entering the COUNT function. The first argument, which is the only required argument, is the cell or range reference for the cells to be counted.
+   
+   The yield values are stored in the range E5:E27. Instead of referencing this range, you will use column E as the argument for the COUNT function because Jane plans to add data to this column each year as she continues to track the farm's annual corn yield.
+   
+   3. Click the E column heading to select the entire column. The column reference E:E is inserted into the function as the first argument.
+   
+   4. Type ) to end the function, and then press the Enter key. The formula =COUNT(E:E) is entered in cell B5 and returns 22, which is the number of years for which Jane has corn yield data.

# Nesting the ROUND and AVERAGE Functions

One function can be placed inside, or nested, within another function. When a formula contains more than one function, Excel first evaluates the innermost function and then moves outward to evaluate the next function. The inner function acts as an argument value for the outer function. For example, the following expression nests the AVERAGE function within the ROUND function.

```
ROUND (AVERAGE (A1:A100) , 0)
```

Excel first uses the AVERAGE function to calculate the average of the values in the range A1:A100 and then uses the ROUND function to round that average to the nearest integer (where the number of digits to the right of the decimal point is 0.)

One challenge of nested functions is being sure to include all of the parentheses. You can check this by counting the number of opening parentheses and making sure that number matches the number of closing parentheses. Excel also displays each level of nested parentheses in different colors to make it easier for you to match the opening and closing parentheses. If the number of parentheses doesn't match, Excel will not

> **TIP**
> The ROUND function changes the value stored in the cell, not the number of decimal places displayed in the cell.
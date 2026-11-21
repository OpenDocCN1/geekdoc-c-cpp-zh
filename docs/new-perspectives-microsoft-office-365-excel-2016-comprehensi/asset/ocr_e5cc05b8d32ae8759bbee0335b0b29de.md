+   2. Double-click cell B17 to enter into Edit mode, change the third argument from 2 to 3, and then press the Enter key. The value Medium for the hybrid's stalk height appears in cell B17.

+   3. Double-click cell B18 to enter into Edit mode, change the third argument from 2 to 4, and then press the Enter key. The value 2795 for the hybrid's GDD appears in cell B18. See Figure 3-35.

# Figure 3-35 VLOOKUP function results for other columns

![](bbox=[0.245, 0.25, 0.88, 0.49])

stalk height for the CS6478 hybrid

when the hybrid reaches maturity

Based on the values in the lookup table, the CS6478 hybrid will reach maturity and be ready for harvesting after 2795 Growing Degree Days. Jane wants you to add a column of values to the growth table that indicates for each date, whether the corn crop has reached maturity and is ready for harvesting. To create this column, you will need to use a logical function.

# Working with Logical Functions

A logical function is a function that returns a different value depending on whether the given condition is true or false. That condition is entered as an expression, such as A5=3. if cell A5 is equal to 3, this expression and condition are true; if cell A5 is not equal to 3, this expression and condition are false. The most commonly used logical function is the IF function. The syntax of the IF function is

```
IF(condition, value_if_true, value_if_false)
```

where condition is an expression that is either true or false, value_if_true is the value returned by the function if the expression is true, and value_if_false is the value returned if the expression is false.

The value returned by the IF function can be a number, text, a date, a cell reference, or a formula. For example, the following formula tests whether the value in cell A1 is equal to the value in cell B1, returning 100 if those two cells are equal and 50 if they're not.

```
=IF(A1=B1,100,50)
```
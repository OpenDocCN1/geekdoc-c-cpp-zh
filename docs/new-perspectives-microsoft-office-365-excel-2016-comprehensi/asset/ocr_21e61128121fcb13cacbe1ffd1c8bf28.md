# # Figure 3-6 Common Math, Trig, and Statistical functions

| Function | Description |
| :--- | :--- |
| AVERAGE(number1[,number2,...]) | Calculates the average of a collection of numbers, where number1, number2, and so forth are numbers or cell references |
| COUNT(value1[,value2,...]) | Counts how many cells in a range contain numbers, where value1, value2, and so forth are either numbers or cell references |
| COUNTA(value1[,value2,...]) | Counts how many cells are not empty in ranges value1, value2, and so forth including both numbers and text entries |
| INT(number) | Displays the integer portion of number |
| MAX(number1[,number2,...]) | Calculates the maximum value of a collection of numbers, where number1, number2, and so forth are either numbers or cell references |
| MEDIAN(number1[,number2,...]) | Calculates the median, or middle, value of a collection of numbers, where number1, number2, and so forth are either numbers or cell references |
| MIN(number1[,number2,...]) | Calculates the minimum value of a collection of numbers, where number1, number2, and so forth are either numbers or cell references |
| RAND() | Returns a random number between 0 and 1 |
| ROUND(number,num_digits) | Rounds numbers to the number of digits specified by num_digits |
| SUM(number1[,number2,...]) | Adds a collection of numbers, where number1, number2, and so forth are either numbers or cell references |

# ## Entering the COUNT function

The following COUNT function is used by Excel to count how many cells in a range contain numbers. The COUNT function syntax is

```
COUNT(value1[, value2, ...])
```

where value1 is either a cell reference, range reference, or a number, and value2 and so on are optional arguments that provide additional cell references, range references, or numbers. There are no default values for the optional arguments.

The COUNT function does not include blank cells or cells that contain text in its total. For example, the following function shows how many cells in the range A1:A10, the range C1:C5, and cell E5 contain numbers or dates:

```
COUNT(A1:A10, C1:C5, E5)
```

The COUNT function is especially helpful when data in the ranges are regularly updated.
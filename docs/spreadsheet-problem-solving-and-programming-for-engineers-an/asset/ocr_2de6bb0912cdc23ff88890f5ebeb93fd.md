| h | T |
|---|---|
| 500 | =Atm |
| 5000 | |

FIGURE 10.5 Tooltip completion of function name entry.

# 10.2 USER-DEFINED FUNCTIONS WITH CELL RANGE ARGUMENTS

We use many built-in functions in Excel that operate on arguments that are blocks or ranges of cells. Figure 10.6 illustrates several sample statistical formulas applied to a data set. In these cases, cell addresses are used as the arguments, although names representing these may have been employed.

A dilemma arises when we would like to use a function that operates on a range of cells, and Excel does not provide it. A good resolution to that predicament is to develop a user-defined function to accomplish the calculation. We will illustrate this with two examples. The first example is simple, but it illustrates an important feature of VBA.

A common statistic used to characterize small sets of data is the range, that is, the algebraic difference between the maximum and minimum values. This, of course, can be obtained by entering a cell formula using the MAX and MIN built-in functions. However, we will consider here implementing a user-defined function, RNG that accomplishes the calculation. Note: We do not use the name RANGE for the function, as this is a reserved word in VBA.

Inserting a module in the project associated with the spreadsheet shown in Figure 10.6, we enter the simple code for the user-defined function, RNG.

```
Function RNG(data_array)
maxval = Application.WorksheetFunction.Max(data_array)
minval = Application.WorksheetFunction.Min(data_array)
RNG = maxval - minval
End Function
```

What is new here are the statements that “borrow” the MAX and MIN functions from the spreadsheet environment. In entering those statements, after typing Application., VBA presents a tooltip that allows you to select worksheetFunction and enter it with the Tab key. It is also possible to enter the

![](bbox=[0.12, 0.77, 0.88, 0.91])

FIGURE 10.6 Built-in functions with cell range arguments.
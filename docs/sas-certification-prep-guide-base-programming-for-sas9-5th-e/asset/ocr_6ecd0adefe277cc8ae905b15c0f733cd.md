| Task | Example Code |
| :--- | :--- |
| Subset data | if resthr>70 then delete; if tolerance='D'; |
| Drop unwanted variables | drop timemin timesec; |
| Create or modify a variable | TotalTime=(timemin*60)+timesec; |
| Initialize and retain a variable | retain SumSec 5400; |
| Accumulate totals | sumsec+totaltime; |
| Specify a variable's length | length TestLength $ 6; |
| Execute statements conditionally | if totaltime>800 then TestLength='Long'; else if 750<=totaltime<=800 then TestLength='Normal'; else if totaltime<750 then TestLength='Short'; |

The following topics discuss these tasks.

# Accumulating Totals

To add the result of an expression to an accumulator variable, you can use a sum statement in your DATA step.

```
Syntax, sum statement:
variable+expression;
```

+   * variable specifies the name of the accumulator variable. This variable must be numeric. The variable is automatically set to 0 before the first observation is read. The variable's value is retained from one DATA step execution to the next.
+   * expression is any valid SAS expression.

> Note: If the expression produces a missing value, the sum statement ignores it.

The sum statement is one of the few SAS statements that do not begin with a keyword. The sum statement adds the result of the expression that is on the right side of the plus sign (+) to the numeric variable that is on the left side of the plus sign. The value of the accumulator variable is initialized to 0 instead of missing before the first iteration of the DATA step. Subsequently, the variable's value is retained from one iteration to the next.

# Example: Accumulating Totals

To find the total number of elapsed seconds in treadmill stress tests, you need the variable SumSec, whose value begins at 0 and increases by the amount of the total
![](bbox=[0.12, 0.09, 0.88, 0.18])

# FIGURE 10.2 Validating the CylTankVol user-defined function with the on-sheet formula.

Based on our discussion in Chapter 9, we have explicitly put spaces around the ^ operator. When we enter the code, the VBE will automatically add additional spaces. Also, you see that we can use the variable name R because the spreadsheet-based naming conventions do not apply to VBA code.

To validate our function, we can compare it with the cell-based formula for a given set of specifications. This is shown in Figure 10.2. The two results are the same.

You see from the code for the function that, instead of starting the procedure off with the Sub statement and terminating it with End Sub, we use Function and End Function. In the Function statement, we sequence the arguments in the desired order, which must be followed when the function is invoked from the spreadsheet. We do not have to use the same variable names for the arguments that we used for the cell names on the spreadsheet. In fact, we can use cell addresses on the spreadsheet or even literal numbers (that is, constants) to call the function. For the Function’s VBA code to return a result, we must assign a value, here the result of the formula, to the name of the function; otherwise, zero will appear in the cell. It is also good practice for longer formulas to break them up into several statements. This provides for more readable code and ease of debugging. A modification of the CylTankVol function to accomplish this is shown below.

```
Function CylTankVol(R, h, L)
Term1 = R ^ 2 * Cos((R - h) / R)
Term2 = (R - h) * Sqr(2 * R * h - h ^ 2)
CylTankVol = (Term1 - Term2) * L
End Function
```

When any changes are made to a function, there will be no change on the spreadsheet until the function is made to recalculate. This can be done in two ways. First, if the value of any input argument is changed, the function will automatically recalculate. Second, by editing the cell where the function is located and pressing the Enter key, a recalculation is caused. A quick way to accomplish the latter is to select the cell, press the Edit key (F2), and press Enter.

At this juncture, it is useful to describe the technique used to debug a function in the VBA Editor. With a Sub, we could initiate execution in the Editor with the Run (F5) or Single Step Code (F8) commands. A way that works is to place a breakpoint on the Function statement and initiate execution as described in the previous paragraph. In that case, execution will stall on the Function statement,
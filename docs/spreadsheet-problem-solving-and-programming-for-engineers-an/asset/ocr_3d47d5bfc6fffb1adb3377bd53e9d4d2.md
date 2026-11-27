![](bbox=[0.13, 0.1, 0.85, 0.45])

# FIGURE 9.30 Recording a macro to select a column of filled cells.

This statement can be saved for future use or copied into another VBA program. It is not a statement we would have thought of, but now we know. The first part of the statement identifies an object that is the entire filled column, and the second part uses the Select method to accomplish the selection. In object-oriented code, an alternate format is

object.method

Where a method is an action taken on the object. As we have seen, the other format is where a property of the object is referenced.

As we know from Chapter 7, Goal Seek and the Solver produce fixed (not “live”) results. If any values on the spreadsheet change that would affect those results, the application needs to be run again. That brings up the question how we would run, for example, Goal Seek from VBA. We can investigate this with the Macro Recorder.

If we consider the example equation from Problem 7.1,

```
sin(x + 2)cosh(x) + 2 = 0
```

and finding a root in the interval 1 ≤ x ≤ 3. We can formulate the solution of this on a spreadsheet using Goal Seek. This is illustrated in Figure 9.31. The solution is found to be approximately 1.82289 with the equation error, the difference to zero, being about –2 × 10–5.
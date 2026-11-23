# Example: Using the #BYLINE Variable Value

There is also a #BYLINE variable value that mimics the appearance of the global BYLINE option. You can use #BYLINE to restore a BY line if the original output was run when OPTIONS NOBYLINE was set.

To print out only the parameters for males, and include the traditional SAS BY line, execute the following inside the PROC DOCUMENT block being used so far.

```
Program 7.15: Using #BYLINE in a Title
ods listing;
options byline;
proc document name=mylib.chap7;
dir example\reg;
obitile parameterestimates#2 "Plot of Weight vs. height";
obitile2 parameterestimates#2 "#BYline";
replay parameterestimates#2;
run;
quit;
```

This produces Output 7.13.

Output 7.13: Restoring a BY line

Plot of Weight vs. height          Sex=M          11:37 Sunday, April 22, 2012

             Parameter Estimates

Variable     DF    Parameter Estimate    Standard Error    t Value    Pr > |t|
Intercept    1     -141.10102            54.91776          -2.57      0.0332
Height       1     3.91255               0.85700           4.57       0.0018
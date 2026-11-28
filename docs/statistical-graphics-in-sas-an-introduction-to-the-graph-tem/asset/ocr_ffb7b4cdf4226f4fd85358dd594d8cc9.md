The following step stores the R square in a macro variable, R2, and the mean in a macro variable, Mean:

```
data _null_;
 set fs;
 if n_ = 1 then call symputx('R2', put(value2, 4.2), 'G');
 if n_ = 2 then call symputx('mean', put(value1, best6.), 'G');
 run;
```

The R square value is stored with a format of 4.2, and the mean is stored with the BEST6. format. Both are stored in the global macro symbol table. These values are inserted into plots as inset text entries in the next steps.

The following steps create a plot with the R square and the mean in the top left corner:

```
proc template;
 define statgraph classreg1;
  mvar r2 mean;
  begingraph;
   entrytitle 'Cubic Fit Function';
   layout overlay;
    entry halign=left 'R' {sup '2'} ' = ' r2
          ", Mean = " mean / valign=top;
    scatterplot y=weight x=height /
         regressionplot y=weight x=height / degree=3;
   endlayout;
  endgraph;
 end;
run;

proc sgrender data=sashelp.class template=classreg1;
run;
```

The MVAR statement specifies the two macro variables, R2 and Mean, so that they can be used in other parts of the template. The ENTRY statement in this example adds a single line of text to the top left of the plot consisting of an “R2”, an equal sign, the formatted R square value, a comma and spaces, “Mean =”, and the mean value. The inset text entry is created from a series of values on the ENTRY statement including constant text, special characters, and values retrieved from macro variables. The syntax ‘R’ {sup ‘2’} shows the syntax for superscripts. (Similarly, the syntax for subscripts is as follows: ‘x’ {sub ‘i’}.) Notice that the macro variables are specified without ampersands. Therefore, their values are not retrieved just before PROC TEMPLATE compiles the template; rather, the values are retrieved at the time that PROC SGRENDER is run. This approach enables you to create the template once and use it repeatedly for different analyses with different values for the two statistics. Also notice that the specification {sup ‘2’} does not appear in quotes. If it had appeared in quotes, then “{sup ‘2’}” would appear in the graph and not “2”. The results are displayed in Figure 1.32.
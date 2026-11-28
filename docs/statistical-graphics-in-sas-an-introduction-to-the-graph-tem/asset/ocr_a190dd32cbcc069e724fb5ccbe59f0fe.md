dynamic variables, or macro variables. The option EXTEND=TRUE draws the line to the axes, ignoring any offset area. The LINEATTRS= option specifies the GraphReference style element so that the line has the same style as the default reference line drawn by the REFERENCELINE statement. Notice that the line is drawn after the scatter plot, since its statement comes last. If the statements had been in the reverse order, most or all of the line would have been obscured with large analyses.

The following statements display another of the simpler template definitions—the definition of the scatter plot available in PROC KDE:

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      dynamic _VARINAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
      BeginGraph;
         EntryTitle "Distribution of " _VARINAME " by " _VAR2NAME;
         layout Overlay / xaxisopts=(offsetmin=0.05 offsetmax=0.05)
            yaxisopts=(offsetmin=0.05 offsetmax=0.05) ;
            ScatterPlot x=x y=y / markerattrs=GRAPHDATAFDEFAULT;
         EndLayout;
      EndGraph;
   end;
run;
```

The PROC TEMPLATE and RUN statements have been added to show how you would compile the template if you wanted to modify it.

The DYNAMIC statement specifies four dynamic variables. The dynamic variables _Var1Name and _Var2Name contain the names of the X and Y variables, respectively. The dynamic variables _Var1Label and _Var2Label contain the labels. The names are used in the title. The labels are not used anywhere, but you could modify the template to use them.

There are two ways that you might modify a template. Both are illustrated next. First, you might want to modify the template to use with the procedure for which it is written, PROC KDE. You do so by modifying and compiling the template, and then running the procedure to use the modified template. Alternatively, you might want to use the template outside of the procedure with PROC SGRENDER.

The following steps use PROC KDE and a modified template that uses variable labels instead of the variable names:

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
      dynamic _VARINAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
      BeginGraph;
         EntryTitle "Distribution of " _VAR1Label " by " _VAR2label;
         layout Overlay / xaxisopts=(offsetmin=0.05 offsetmax=0.05)
            yaxisopts=(offsetmin=0.05 offsetmax=0.05) ;
            ScatterPlot x=x y=y / markerattrs=GRAPHDATAFDEFAULT;
         EndLayout;
      EndGraph;
   end;
run;
```
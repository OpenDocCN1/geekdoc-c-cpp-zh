![](bbox=[0.07, 0.1, 0.45, 0.42])

![](bbox=[0.48, 0.1, 0.86, 0.42])

# ## 4.2 Changing Titles and Axis Labels

This example shows how to change titles and axis labels in the context of a very simple template. The following step runs PROC FACTOR and produces the eigenvalue (or scree) plot displayed in Figure 4.5:

```
proc factor data=sashelp.cars plots(unpack)=scree;
run;
```

The plots(unpack)=scree option produces the scree plot by itself—“unpacked” from its usual location as part of a two-graph panel with the variance-explained plot.

The ODS trace output for the scree plot is as follows:

```
Name:    ScreePlot
Label:   Scree Plot
Template: Stat.Factor.Graphics.ScreePlot1
Path:    Factor.InitialSolution.ScreeAndVarExp.ScreePlot
```

The following statements display the graph template for the scree plot:

```
proc template;
source Stat.Factor.Graphics.ScreePlot1;
run;
```
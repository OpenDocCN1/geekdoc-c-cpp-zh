![](bbox=[0.065, 0.105, 0.455, 0.345])

![](bbox=[0.485, 0.105, 0.865, 0.345])

The results are displayed in Figure 4.2. The ODS OUTPUT statement in PROC KDE outputs to a SAS data set the data object that PROC KDE creates and uses to make the plot. Then that data set is input to PROC SGRENDER along with the modified template. The original template could have just as easily been used. This usage of PROC SGRENDER differs from the uses seen previously since this template had dynamic variables. A DYNAMIC statement must be provided with PROC SGRENDER to set the values of the dynamic variables. Note that all of the dynamic variables that are mentioned in the template do not need to be set. Just set the ones that you need. In this case, it is the two variable names. The values of these two dynamic variables appear in the title. The values that are specified on the DYNAMIC statement are not valid SAS variable names, but does not matter since the dynamic variables are only used to provide title text. You could modify the template for use outside of PROC KDE but with the original Class data set as follows:

```
proc template;
   define statgraph Stat.KDE.Graphics.ScatterPlot;
   dynamic _VAR1NAME _VAR1LABEL _VAR2NAME _VAR2LABEL;
   BeginGraph;
      EntryTitle _VAR1NAME " by " _VAR2NAME;
      layout Overlay / xaxisopts=(offsetmin=0.05 offsetmax=0.05)
                       yaxisopts=(offsetmin=0.05 offsetmax=0.05);
      ScatterPlot x=height y=weight / markerattrs=GRAPHDATADEFAULT;
      EndLayout;
   EndGraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=Stat.KDE.Graphics.ScatterPlot;
   dynamic _VAR1NAME='Student Height' _var2name='Student Weight';
run;
```
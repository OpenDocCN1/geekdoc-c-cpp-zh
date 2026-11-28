![](bbox=[0.133, 0.106, 0.497, 0.339])

![](bbox=[0.532, 0.106, 0.913, 0.339])

The following steps create a scatter plot while changing the default axes and other options:

```
proc template;
  define statgraph classscatter;
    begingraph;
      entrytitle 'Weight By Height';
      layout overlay /
        xaxisopts=(offsetmin=0.05 offsetmax=0.05 label='Class Height')
        yaxisopts=(offsetmin=0.05 offsetmax=0.05 label='Class Weight'
        linearopts=(tickvaluesequence=(start=50
        end=150 increment=25) viewmin=50));
      scatterplot y=class height x=class height / datalabel=name
        markerattrs=(symbol=circlefilled
        color=black size=3px);
    endlayout;
  endgraph;
end;
run;
```

```
proc sgplot data=sashelp.class;
  title 'Weight By Height';
  scatterplot y=weight x=height / datalabel=name
    markerattrs=(symbol=circlefilled
    color=black size=3px);
  xaxis offsetmin=0.05 offsetmax=0.05 label='Class Height';
  yaxis offsetmin=0.05 offsetmax=0.05 label='Class Weight'
    values=(50 to 150 by 25);
run;
```

Axis options are specified in the LAYOUT OVERLAY statement in the GTL and in the XAXIS and YAXIS statement in PROC SGPLOT. In both plots and on both axes, offsets are specified so that the first 5% (OFFSETMIN=0.05) and the last 5% (OFFSETMAX=0.05) of each axis is left blank. Aesthetically, it is often nice to have a small amount of separation be-
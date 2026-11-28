
![](img/73fc1b1d55e23d32ddfff31af7aa2858_67_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_67_1.png)

## 1.7 Series Plot

A series plot is a graphical display of two quantitative variables where the points are connected by straight line segments and are otherwise typically not displayed. When the points are close together, the results can appear to be a smooth curve. Series plots are used to show regression fit functions and trends over time. The following steps produce a series plot for each of three stocks:

```
proc template;
   define statgraph seriesplot;
   begingraph;
      entrytitle 'Stock Trends';
      layout overlay;
         seriesplot x=date y=close / group=stock name='stocks';
         discretelegend 'stocks' / title='Stock';
      endlayout;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.stocks template=seriesplot;
run;
```

```
proc sgplot data=sashelp.stocks;
   title 'Stock Trends';
   series x=date y=close / group=stock;
run;
```

The SERIESPLOT statement in the GTL and the SERIES Statement in PROC SGPLOT connect the data points for X=Date variable on the X axis and Y=Close variable on the Y axis for each value in the categorical GROUP=Stock variable. The SERIESPLOT statement is named so that a legend, entitled 'Stock', is produced. In PROC SGPLOT, the legend is automatically produced. The results are displayed in Figure 1.66 and Figure 1.67.

![](img/73fc1b1d55e23d32ddfff31af7aa2858_68_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_68_1.png)

## 1.8 Dot Plot

A dot plot displays summary statistics computed from a quantitative variable for each level of a classification or group variable. The following steps show two ways to produce dot plots:

```
proc means data=sashelp.class noprint nway;
   var height;
   class age;
   output out=class mean=height lclm=lower uclm=upper;
   label height = 'Height (Mean)';
run;

proc template;
   define statgraph dotplot;
      begingraph;
         entrytitle 'Average Height By Age';
         layout overlay / yaxisopts=(type=discrete griddisplay=on
            reverse=true);
         scatterplot y=age x=height / errorlower=lower xerrorupper=upper
            markerattrs=(symbol=circlefilled) name='dot';
         legendlabel='Height (Mean), 95% Confidence Limits';
         discretelegend 'dot';
         endlayout;
      endgraph;
   end;
run;
```

```
proc sgrender data=class template=dotplot;
run;
```

```
proc sgplot data=sashelp.class;
   title 'Average Height By Age';
   dot age / response=height stat=mean limits=both;
run;
```

In PROC SGPLOT, the DOT statement is used to make a dot plot for the RESPONSE=Height variable for the levels of the variable Age, which is specified before the slash. The mean height is shown for each age along with confidence limits in both directions. The results are displayed in Figure 1.69.

The GTL does not have a dot plot statement; however, the SCATTERPLOT statement has all of the needed options once the data have been processed with PROC MEANS. PROC MEANS is used to create an output data set that contains for each age group the mean height and two other variables. The variable Lower contains the lower end of the confidence interval, and the variable Upper contains the upper end of the confidence interval. Additionally, a label is provided for the mean height, and that statement option that PROC SGPLOT automatically generates. The LAYOUT OVERLAY statement option YAXISOPTS=(TYPE=DISCRETE) specifies that the X axis is discrete (whereas, the default axis is linear). The YAXISOPTS=(REVERSE=TRUE) option reverses the Y axis so that the values decrease as you move vertically up the Y axis instead of increasing.

The SCATTERPLOT statement is used to display the X=Height response variable for the levels of the Y=Age categorical variable. Error bars are drawn in the range from the values in the XERRLOWER=Lower variable to the values in the XERRUPPER=Upper variable. The means are displayed as solid filled circles due to the option MARKERATTRS=(SYMBOL=CIRCLEFILLED). The statement is named so that a legend can be produced. A legend label is provided that matches the legend label that PROC SGPLOT automatically displays. The results are displayed in Figure 1.68.

![](img/73fc1b1d55e23d32ddfff31af7aa2858_70_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_70_1.png)

## 1.9 Ellipses

When the data have a bivariate normal distribution, a confidence ellipse for the population mean or a prediction ellipse for a new observation can be computed and displayed. A region ellipse is a region for predicting a new observation in the population. It also approximates a region containing a specified percentage of the population. The ellipse indicates the correlation between the two standardized variables. The following steps produce a scatter plot with a 95% prediction ellipse:

```
proc template;
   define statgraph ellipse;
   begingraph;
      entrytitle 'Prediction Ellipse';
      layout overlay;
         scatterplot x=height y=weight;
         ellipse x=height y=weight / type=predicted
            legendlabel='95% Prediction Ellipse' name='ellipse';
         discretelegend 'ellipse' / location=inside
            halign=right valign=bottom;
      endlayout;
   endgraph;
end;
run;

proc sgrender data=sashelp.class template=ellipse;
run;

proc sgplot data=sashelp.class;
   title 'Prediction Ellipse';
   scatter x=height y=weight;
   ellipse x=height y=weight;
   keylegend / location=inside position=bottomright;
run;
```

In the GTL, the SCATTERPLOT statement is used to display the X=Height response variable for the levels of the Y=Weight categorical variable. The ELLIPSE statement is used to display a 95% prediction ellipse. The ELLIPSE statement is named so that it can appear in the legend, and a legend label is provided. The DISCRETELEGEND statement places the legend inside the plot horizontally placed on the right and vertically placed on the bottom of the plot.

In PROC SGPLOT, the SCATTER statement is used to display the X=Height response variable for the levels of the Y=Weight categorical variable. The ELLIPSE statement is used to display a 95% prediction ellipse. The KEYLEGEND statement is used to place the legend in the inside of the plot in the bottom right. The results are displayed in Figure 1.70 and Figure 1.71.

The two plots differ in that PROC SGPLOT by default places information about both the scatter plot and the ellipse in the legend. However, the graph template only placed the ellipse information in the plot. The following step produces exactly the same plot as is produced using the GTL.

```
proc sgplot data=sashelp.class;
 title 'Prediction Ellipse';
 scatter x=height y=weight;
 ellipse x=height y=weight / name='e';
 keylegend 'e' / location=inside position=bottomright;
 run;
```

Since only one statement name is specified in the KEYLEGEND statement, only the legend for the ellipse appears in the plot. The results of this step are not shown.

The preceding ellipse examples provide ODS Graphics with raw data, and ODS Graphics does the computations and produces the results. The remainder of this section uses only PROC TEMPLATE and PROC SGRENDER with the ELLIPSEPARM statement. The ELLIPSEPARM statement requires you to provide all of the parameters for drawing each ellipse.

![](img/73fc1b1d55e23d32ddfff31af7aa2858_72_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_72_1.png)

The following steps use the ELLIPSEPARM statement to produce some ellipses just to illustrate how ellipses are defined and how this statement works:

```
data x;
   major = 0.5;
   minor = 0.25;
   input slope x y;
   l = slope;
datalines;
-1.00  -1  -1
-0.75  -1  0
-0.50  -1  1
-0.25   0  1
 0.00   1  1
 0.25   1  0
 0.50   1 -1
 0.75   0 -1
 1.00   0  0
;
proc template;
   define statgraph ellipse;
      begingraph;
         layout overlayequated / equatetype=square;
            scatterplot x=x y=y / markercharacter=l;
            ellipseparm semimajor=major semiminor=minor slope=slope
               xorigin=x yorigin=y;
         endlayout;
      endgraph;
   end;
run;
proc sgrender data=x template=ellipse;
run;
```

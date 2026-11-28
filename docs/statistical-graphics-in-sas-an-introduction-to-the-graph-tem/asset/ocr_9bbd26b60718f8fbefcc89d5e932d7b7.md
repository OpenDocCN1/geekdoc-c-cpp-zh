![](bbox=[0.126, 0.103, 0.502, 0.345])

![](bbox=[0.535, 0.103, 0.92, 0.345])

# 1.9 Ellipses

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
         discretelelegend 'ellipse' / location=inside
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
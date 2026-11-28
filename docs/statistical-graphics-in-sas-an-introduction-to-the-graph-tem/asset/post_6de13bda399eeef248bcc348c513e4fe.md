
constant by adding a constant to 0 times one of the variables. The MARKERCHARACTER= option specifies a label that is displayed in place of a symbol. This value or expression can be character or numeric, so you could just specify: MarkerCharacter=Eval(ProbNorm(x)). However, that would produce more decimal places than you need. The PUT function is used to format the probability or area under the curve to a 4.3 format.

Figure 1.56 has no labels on the axes. This is accomplished by the statement label x='00'x y='00'x specified in the PROC SGRENDER step. This sets the label for the two variables to null specified as a hexadecimal constant. Alternatively, you could specify the options xaxisOpts=(Display=(Line Ticks TickValues)) yaxisOpts=(Display=(Line Ticks TickValues)) in the LAYOUT OVERLAY statement.

There are other things that you can do to this graph. Notice that neither Figure 1.55 nor Figure 1.56 display precisely the correct geometry. That is, both have a Y axis where y = 0 does not correspond to the X axis. You could specify yAxisOpts=(OffsetMin=0) in the LAYOUT OVERLAY statement to correct this. While this fixes the geometry problem it makes the drop lines at -3 and 3 difficult to see.

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_1.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_62_3.png)

## 1.6 Box Plot

A box plot displays the distribution of groups of data through their five-number summaries (the minimum, twenty-fifth percentile, median, seventy-fifth percentile, and maximum). Optionally, means and outliers can be displayed as well. The following steps produce vertical box plots of weight by sex:

```
proc template;
   define statgraph classbox;
   begingraph;
      entrytitle 'Distribution of Weight By Sex';
      layout overlay;
         boxplot y=weight x=sex;
      endlayout;
   endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classbox;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
title 'Distribution of Weight By Sex';
vbox weight / category=sex;
run;
```

```
proc sgrender data=sashelp.class template=classbox;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
title 'Distribution of Weight By Sex';
vbox weight / category=sex;
run;
```

In the GTL, the BOXPLOT statement requests a vertical box plot with the X= option naming the categorical variable and the Y= option naming the quantitative variable. In PROC SGPLOT, the VBOX statement requests a vertical box plot with the quantitative variable specified before the slash and the categorical variable specified in the CATEGORY= option. The results are displayed in Figure 1.57 and Figure 1.58. The results are identical except for the order of the categories. In the GTL, the categories appear in the same order as they do in the input data set. In PROC SGPLOT, the categories appear in sorted order.

The following steps produce horizontal box plots of weight by sex:

```
proc template;
define statgraph classbox;
begingraph;
entrytitle 'Distribution of Weight By Sex';
layout overlay;
boxplot y=weight x=sex / orient=horizontal;
endlayout;
endgraph;
end;
run;
```

```
proc sgrender data=sashelp.class template=classbox;
run;
```

```
proc sgplot data=sashelp.class noautolegend;
title 'Distribution of Weight By Sex';
hbox weight / category=sex;
run;
```

The options here are an obvious variation on the options in the previous steps. The results are displayed in Figure 1.59 and Figure 1.60.

You can also use PROC BOXPLOT to produce box plots. The following steps produce vertical and horizontal box plots:

```
ods graphics on;
proc sort data=sashelp.class out=class;
by sex;
run;
proc boxplot data=class;
plot weight*sex;
run;
```

### Figure 1.61 Vertical Box Plot with PROC BOXPLOT

![](img/73fc1b1d55e23d32ddfff31af7aa2858_64_0.png)

### Figure 1.62 Horizontal Box Plot with PROC BOXPLOT

![](img/73fc1b1d55e23d32ddfff31af7aa2858_64_1.png)

```
proc boxplot data=class;
   plot weight*sex / horizontal;
run;
```

The results are displayed in Figure 1.61 and Figure 1.62. For more information about PROC BOXPLOT, see “The BOXPLOT Procedure” (SAS/STAT User’s Guide).

The preceding box plot examples provide ODS Graphics or PROC BOXPLOT with raw data and with multiple observations in each group. ODS Graphics or PROC BOXPLOT does the computations to get the statistics and produce the results. The remainder of this section uses only PROC TEMPLATE and PROC SGRENDER with the BOXPLOTPARM statement. This statement requires summarized data, not raw data. You provide a data set with one observation per statistic per group and the information that needs to be displayed. The advantage of using the BOXPLOTPARM statement is you can have precise control over the calculations. You can create this data set from the raw data using a procedure such as PROC UNIVARIATE.

The following steps create the input data set that the BOXPLOTPARM statement requires:

```
proc univariate data=sashelp.class;
   var weight;
   class sex;
   ods output quantiles=q;
run;

data q2;
   set q;
   quantile = scan(quantile, 2, ' ');
   if quantile ne ' ' ;
run;

proc print;
run;
```

![](img/73fc1b1d55e23d32ddfff31af7aa2858_65_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_65_1.png)

PROC UNIVARIATE is run to get the quantiles (minimum, twenty-fifth percentile, median, seventy-fifth percentile, and maximum) for the variable Weight for each level of the classification variable Sex. The ODS OUTPUT statement is used to create an output data set containing the quantile information. This data set is not in the form that the BOXPLOTPARM statement expects, so a DATA step is used to get the data into the proper form. In the PROC UNIVARIATE table and ODS output data set, there is a variable Estimate with the quantiles and a variable Quantile with the quantile labels, which are as follows: 100% Max, 99%, 95%, 90%, 75% Q3, 50% Median, 25% Q1, 10%, 5%, 1%, 0% Min. Only the Max, Q3, Median, Q1, and Min statistics are needed for a basic box plot, and only those labels are expected (that is without the “n%” part). The DATA step statement quantile = scan(quantile, 2, ' ') extracts just the second value where values are delimited by blanks. This creates the labels that the BOXPLOTPARM statement expects. Upper, lower, and mixed case values work equally well. The statement if quantile ne ' ' discards observations with blank labels leaving the values labeled by: Max, Q3, Median, Q1, and Min. These values are displayed in Figure 1.65. Additional statistics could include: MEAN (data mean), OUTLIER (observation outside the lower and upper fences), FAROUTLIER (observation outside the lower and upper far fences), and STD (standard deviation).

### Figure 1.65 Input for a Parameterized Box Plot

Distribution of Weight By Sex

| Obs | Var Name | Sex | Quantile | Estimate |
|---|---|---|---|---|
| 1 | Weight | F | Max | 112.50 |
| 2 | Weight | F | Q3 | 102.50 |
| 3 | Weight | F | Median | 90.00 |
| 4 | Weight | F | Q1 | 84.00 |
| 5 | Weight | F | Min | 50.50 |
| 6 | Weight | M | Max | 150.00 |
| 7 | Weight | M | Q3 | 128.00 |
| 8 | Weight | M | Median | 107.25 |
| 9 | Weight | M | Q1 | 85.00 |
| 10 | Weight | M | Min | 83.00 |

The following steps produce the box plot of weight by sex that is displayed in Figure 1.63:

```
proc template;
   define statgraph boxplotparm1;
      begingraph;
         entrytitle "Class Data Set Weights";
         layout overlay;
            boxplotparm y=estimate x=sex stat=quantile;
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=q2 template=boxplotparm1;
run;
```

The BOXPLOTPARM statement specifies the quantile and other statistics in the Y= option, the groups in the X= option, and the labels for the statistics in the STAT= option. The following steps create a horizontal box plot without fill and produce Figure 1.64:

```
proc template;
   define statgraph boxplotparm2;
      begingraph;
         entrytitle "Class Data Set Weights";
         layout overlay;
            boxplotparm y=estimate x=sex stat=quantile /
               orient=horizontal display=(median);
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=q2 template=boxplotparm2;
run;
```

The option ORIENT=HORIZONTAL creates the horizontal box plot. The default value for the DISPLAY= option is DISPLAY=STANDARD which is the same as DISPLAY=(CAPS FILL MEAN MEDIAN OUTLIERS). The option DISPLAY=(MEDIAN) displays the median in the box, without filling the boxes and without the caps on the lines, or the means or outliers (if they had been provided).

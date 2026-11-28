
## Figure 2.21 Data Panel with PROC SGPANEL

![](img/73fc1b1d55e23d32ddfff31af7aa2858_125_0.png)

requested, so each step produces two panels, one with the first six graphs, and one with the remaining four graphs. Each graph has the same axes with the same ticks as every other graph both within and across panels. Within a panel, plots in the same row share a common Y axis and plots in the same column share a common X axis. The levels of the classification variable appear as headers over each graph.

In the GTL, the data panel is specified with a LAYOUT DATAPANEL statement, one or more classification variables specified in the CLASSVARS= option, and the number of rows and columns specified in the ROWS= and COLUMNS= options. You must specify a single LAYOUT PROTOTYPE block within the LAYOUT DATAPANEL block. One or more plotting statements (in this case the SCATTERPLOT statement) is specified inside the LAYOUT PROTOTYPE block. These statements define the common graph elements to be placed inside of each cell of the panel. Each graph is constructed in the same way, but for a different level of the classification variable.

In contrast, a LAYOUT LATTICE statement with two rows and columns was used in the section “Residual Panel” on page 95. With the lattice layout, four plot specifications are required since the template produces a panel with four graphs. Also, with the data panel layout, one Y axis variable and one X axis variable are plotted for different levels of a classification variable. By contrast, in the lattice layout, a different variable can potentially appear on each axis of each plot, there is no classification variable, and each graph in the panel can be of a different type from every other graph.

PROC SGPANEL is the SG procedure that is used to make the data panels. The PANELBY statement specifies the classification variable Make, and the number of rows and columns. The SCATTER statement produces the scatter plot.

In Figure 2.20, which was created by using the GTL and PROC SGRENDER, the graphs appear in alphabetical order, sorted by the levels of the classification variable Make. This is because that is the order in which the levels appeared in the data set. In Figure 2.21, which was created by using PROC SGPANEL, the graphs appear in alphabetical or sorted order, because that is what PROC SGPANEL does. If you want any order other than the sorted order, you must use the GTL and PROC SGRENDER and put the data in the order that you want. You do not have to sort the entire data set in that order; you just need the first few observations to be in the right order. One way to control the order is to create new observations in the front of the data set with missing values in all of the variables except the classification variable. Create one observation for each level and insert them in the order that you want the graphs to appear. For example, you could do the following to sort by descending size:

```
data cars;
if _n_ = 1 then do;
type = 'Truck '; output;
type = 'SUV '; output;
type = 'Wagon '; output;
type = 'Sedan '; output;
type = 'Sports '; output;
type = 'Hybrid '; output;
end;
set sashelp.cars;
output;
run;
```

The next three examples use the same data set and two classification variables. The first example uses PROC SGPANEL in a way analogous to before and produces Figure 2.22. The second example uses LAYOUT DATAPANEL statement in a way analogous to before and produces Figure 2.23. An alternative layout for data such as these is the LAYOUT DATALATTICE statement. The third example uses a LAYOUT DATALATTICE statement and produces Figure 2.24.

Before beginning the next example, here are some examples of the LAYOUT DATAPANEL and LAYOUT DATALATTICE statements:

```
layout datapanel classvars=(cylinders type) / rows=2 columns=3;
layout datalattice columnvar=type rowvar=cylinders / rows=2 columns=3;
```

They differ in that the LAYOUT DATAPANEL statement does not assign specific row or column roles to the classification variables. By contrast, in the LAYOUT DATALATTICE statement, the variable Type is specified on the COLUMNVAR= option and the variable Cylinders is specified on the ROWVAR= option. The plots in Figure 2.23 and Figure 2.24 illustrate the graphical displays that the two different layouts produce.

The following step creates a data panel display, again by using PROC SGPANEL, and creates Figure 2.22:

```
proc sgpanel data=sashelp.cars(where=(cylinders in (4, 6)));
title 'Cars by Cylinders and Type';
panelby cylinders type / rows=2 columns=3 sparse;
scatter x=mpg_city y=mpg_highway;
run;
```

## Figure 2.22 Data Panel with PROC SGPANEL

![](img/73fc1b1d55e23d32ddfff31af7aa2858_127_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_127_1.png)

The following steps use the LAYOUT DATAPANEL statement and PROC SGRENDER and create Figure 2.23:

```
proc template;
   define statgraph panel;
      begingraph;
         layout datapanel classvars=(cylinders type) /
            rows=2 columns=3 sparse=true;
         layout prototype;
            scatterplot x=mpg_city y=mpg_highway;
         endlayout;
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.cars(where=(cylinders in (4, 6)))
   template=panel;
run;
```

The syntax for the preceding SGPANEL and LAYOUT DATAPANEL statement examples is very similar to the previous data panel examples. Now, however, there are two classification variables in each list instead of one. The only other difference is the addition of the SPARSE=TRUE option to the LAYOUT DATAPANEL statement in the template and the SPARSE option to the PANELBY statement of PROC SGPANEL. These options enable the procedures to create empty cells for crossings of the classification variables that are not present in the input data set. By default, empty cells are not created. The effect of the SPARSE options is shown by the “Cylinders=6 Type=Hybrid” empty plot.

## Figure 2.23 Data Panel with LAYOUT DATAPANEL

![](img/73fc1b1d55e23d32ddfff31af7aa2858_128_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_128_1.png)

## Figure 2.24 Data Panel with LAYOUT DATALATTICE

![](img/73fc1b1d55e23d32ddfff31af7aa2858_128_2.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_128_3.png)

The following steps create plots for the combinations of the same two class variables, but this time using the LAYOUT DATALATTICE statement in the GTL:

```
proc template;
   define statgraph lattice;
      begingraph;
         layout datalattice columnvar=type rowvar=cylinders /
            rows=2 columns=3;
            layout prototype;
               scatterplot x=mpg_city y=mpg_highway;
            endlayout;
         endlayout;
      endgraph;
   end;
run;

proc sgrender data=sashelp.cars(where=(cylinders in (4, 6)))
   template=lattice;
run;
```

The results are displayed in Figure 2.24. Figure 2.23 displays results using the LAYOUT DATAPANEL statement, and Figure 2.24 displays results using the LAYOUT DATALATTICE statement. In Figure 2.23, each graph has a header that displays the names and levels of the two classification variables. Recall that the LAYOUT DATAPANEL statement syntax for specifying the classification variables is: ClassVars=(cylinders type). In Figure 2.24, each graph has a header that displays the name of just the variable type and its level, and a row header that displays the name of the variable Cylinders and its level. Recall that the LAYOUT DATALATTICE statement syntax for specifying the classification variables is: ColumnVar=type RowVar=cylinders. All of the graphs have the same axes.

When you have one classification variable and you want one row of panels in your graphical display, you can use the LAYOUT DATALATTICE statement. When you have one classification variable and you want more than one row of panels in your graphical display (such as in Figure 2.20), you cannot use the LAYOUT DATALATTICE statement and must use PROC SGPANEL or the LAYOUT DATAPANEL statement instead. When you have two classification variables, and you want the row and column header effect that is displayed in Figure 2.24, use the LAYOUT DATALATTICE statement. For most other uses you will want to use PROC SGPANEL or the LAYOUT DATAPANEL statement instead.

You can use PROC SGPANEL to get the same row and column headers as you get with the LAYOUT DATALATTICE statement by using the LAYOUT=LATTICE option in the PANELBY statement as follows:

```
proc sgpanel data=sashelp.cars(where=(cylinders in (4, 6)));
   title 'Cars by Type and Cylinders';
   panelby type cylinders / rows=2 columns=3 sparse layout=lattice;
   scatter x=mpg_city y=mpg_highway;
run;
```

The results of this step are not shown.

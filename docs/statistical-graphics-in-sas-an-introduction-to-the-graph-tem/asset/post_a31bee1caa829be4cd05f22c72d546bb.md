
![](img/73fc1b1d55e23d32ddfff31af7aa2858_188_0.png)

![](img/73fc1b1d55e23d32ddfff31af7aa2858_188_1.png)

## 4.5 Legends

This section creates a plot with a legend. The following step runs the GLM procedure and produces a residual histogram:

```
proc glm plots=diagnostics(unpack) data=sashelp.class;
   model weight = height;
   ods output residualhistogram=hr;
run;
```

```
proc contents p;
   ods select position;
run;
```

This type of graph (shown in Figure 4.14) is used in many procedures.

The trace output for the residual histogram is as follows:

Name: ResidualHistogram
Label: Residual Histogram
Template: Stat.GLM.Graphics.ResidualPlots.ResidualHistogram
Path: GLM.ANOVA.Weight.DiagnosticPlots.ResidualHistogram

The following statements display the graph template for the residual histogram:

```
proc template;
   source Stat.GLM.Graphics.ResidualHistogram;
run;
```

The template source statements are as follows:

```
define statgraph Stat.GLM.Graphics.ResidualHistogram;
   notes "Residual Histogram with Overlayed Normal and Kernel";
   dynamic Residual _DEPNAME;
   BeginGraph;
      entrytitle "Distribution of Residuals" " for " _DEPNAME;
      layout overlay / xaxisopts=(label="Residual")
         yaxisopts=(label="Percent");
         histogram RESIDUAL / primary=true;
         densityplot RESIDUAL / name="Normal" legendlabel="Normal"
            lineattrs=GRAPHFIT;
         densityplot RESIDUAL / kernel() name="Kernel" legendlabel="Kernel"
            lineattrs=GRAPHFIT2;
         discretelegend "Normal" "Kernel" / across=1 location=inside
            autoalign=(topright topleft top);
      endlayout;
   EndGraph;
end;
```

This graph template creates a histogram of residuals. On top of the histogram is a normal density plot, and on top of both is a kernel density plot. Additionally, a legend is positioned inside the graph. The preferred position is in the top right, but ODS Graphics automatically repositions the legend in the top left or top center if there are conflicts between the legend and the histogram or functions in the top right.

The ENTRYTITLE statement specifies the title, which consists of literal text and a dynamic variable that contains the dependent variable name. The LAYOUT OVERLAY statement specifies the labels for both axes. Since the labels never vary in this template, they are specified directly in the template. The HISTOGRAM statement creates a histogram from the data object column named Residual. It is the primary statement in the overlay. The data columns from the primary statement determine the default axis types and default axis labels. By default, the first graph statement is the primary statement. Hence, in this case the PRIMARY= option is not needed. You must specify PRIMARY=TRUE when you want a statement other than the first to control the axes. The color, width, and line style for the normal density plot comes from the GraphFit style element (blue and solid in this style), and for the kernel density plot comes from the GraphFit2 style element (red and dashed in this style). All graphs are based on the same data object column, Residual, and the kernel density plot uses default options for finding the kernel density.

The contents of the data object are displayed in Figure 4.16. From the original input variable Residual, six other variables are created by the HISTOGRAM and the two DENSITYPLOT statements. The X and Y axis variables for the density plot are BIN_RESIDUAL__X and BIN_RESIDUAL__Y; for the normal density plot they are NORMAL_RESIDUAL__X and NORMAL_RESIDUAL__Y; and for the kernel density plot they are KERNEL_RESIDUAL__X and KERNEL_RESIDUAL__Y. If you display the output data set created from this data object, you will see that the variables do not have the same number of nonmissing values. Some, such as the histogram values, have many fewer than the others. In this case, the computed density values have many more values than the raw residuals. Data objects are often constructed from pieces of very different sizes.

### Figure 4.16 Contents of the Residual Histogram Data Object

| # | Variable | Type | Len | Label |
|---|---|---|---|---|
| 1 | Dependent | Char | 8 | |
| 2 | BIN_RESIDUAL_X | Num | 8 | Residual |
| 3 | BIN_RESIDUAL_Y | Num | 8 | Percent |
| 4 | NORMAL_RESIDUAL_X | Num | 8 | Residual |
| 5 | NORMAL_RESIDUAL_Y | Num | 8 | Percent |
| 6 | KERNEL_RESIDUAL_X | Num | 8 | Residual |
| 7 | KERNEL_RESIDUAL_Y | Num | 8 | Percent |
| 8 | Residual | Num | 8 | |

All of the remaining options concern the legend. The discrete legend is produced by the DISCRETELEGEND statement. In contrast, a continuous legend is used to produce a color "thermometer" legend when point or surface colors vary continuously as a function of a third variable (see the section "Continuous Legend" on page 72). The legend is constructed from the statements named "Normal" and "Kernel" by the NAME= option in each of the two DENSITYPLOT statements. The labels for these two legend components come from the LEGENDLABEL= options. The legend has only one component in each row due to the ACROSS=1 option.

The following steps modify the graph by moving the legend outside the graph and by removing the ACROSS= option, which for this graph produces a legend with one row and two entries:

```
proc template;
   define statgraph Stat.GLM.Graphics.ResidualHistogram;
      notes "Residual Histogram with Overlaid Normal and Kernel";
      dynamic Residual _DEPNAME;
      BeginGraph;
         entrytitle "Distribution of Residuals " " for " _DEPNAME;
         layout overlay / xaxisopts=(label="Residual")
            yaxisopts=(label="Percent");
         histogram RESIDUAL / primary=true;
         densityplot RESIDUAL / name="Normal"
            legendlabel="Normal" lineattrs=GRAPHFIT;
         densityplot RESIDUAL / kernel()
            name="Kernel" legendlabel="Kernel" lineattrs=GRAPHFIT2;
         discretelegend "Normal" "Kernel";
      endGraph;
   end;
run;
```

```
proc glm plots=diagnostics (unpack) data=sashelp.class;
   model weight = height;
run;
```

The results are displayed in Figure 4.15.

## 4.6 Lattice Layout and Panels

The templates that SAS provides have so far been simple in that they produce a graph with one panel. Those templates consist of a single LAYOUT OVERLAY block with one or more plotting statements inside. However, many graphs consist of two or more panels within a single display. For example, the scree plot displayed in Figure 4.5 is, by default, part of a two-panel display. It is produced when you run PROC FACTOR without the UNPACK option as follows:

```
proc factor data=sashelp.cars plots=scree;
run;
```

The graph is displayed in Figure 4.17.

The trace output (not shown) shows that the template is called Stat.Factor.Graphics.ScreePlot2. A slight simplification of the template source statements is as follows:

```
define statgraph Stat.Factor.Graphics.ScreePlot2;
notes "Scree and Proportion Variance Explained Plots";
BeginGraph / DesignHeight=360px;
layout lattice / rows=1 columns=2 columngutter=30;
layout overlay / yaxisopts=(label="Eigenvalue") gridDisplay=auto_on
xaxisopts=(label="Factor") linearopts=(include=true));
entry "Scree Plot" / textattrs=GRAPHLABELTEXT location=outside;
seriesplot y=EIGENVALUE x=NUMBER / display=ALL;
endlayout;
layout overlay / yaxisopts=(label="Proportion") gridDisplay=auto_on
xaxisopts=(label="Factor") linearopts=(integer=true));
entry "Variance Explained" / textattrs=GRAPHLABELTEXT
location=outside;
seriesplot y=PROPORTION x=NUMBER / display=ALL legendlabel=
"Proportion" name="Proportion";
seriesplot y=CUMULATIVE x=NUMBER / lineattrs=GRAPHDATADEFAULT (
pattern=dot) display=ALL Legendlabel="Cumulative" name=
"Cumulative" primary=true;
discretelegend "Cumulative" "Proportion" / across=1 border=1;
endlayout;
endlayout;
EndGraph;
end;
```

The template begins with a BEGINGRAPH statement. Most templates do not contain a specific numerical size for the overall graph area. This template does, so that the two resulting plots are approximately square. At the default size, the plots are tall and thin. Note that size is a “design height” rather than a hardcoded size. The graph is designed at a height of 360 pixels, but it can be stretched or shrunk to other sizes while preserving the aspect ratio.

The next layer is a LAYOUT LATTICE block that creates a display with one row and two columns. Row and column gutters are frequently specified in lattice layouts. The COLUMNGUTTER=30 option ensures that there are 30 pixels between the two columns of graphs. (By default, the plots are closer than that.) Inside of the lattice layout are two LAYOUT OVERLAY blocks, one for each

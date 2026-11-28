are often constructed from pieces of very different sizes.

# Figure 4.16 Contents of the Residual Histogram Data Object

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
   define statgraph Stat.GIM.Graphics.ResidualHistogram;
      notes "Residual Histogram with Overlaid Normal and Kernel";
      dynamic Residual _DEPNAME;
      BeginGraph;
         entrytitle "Distribution of Residuals " " for " _DEPNAME;
         layout overlay / xaxisopts=(label="Residual")
            yaxisopts=(label="Percent");
         histogram RESIDUAL / primary=true;
         densityplot RESIDUAL / name="Normal"
            legendlabel="Normal" lineattrs=GRAPHFIT;
         densityplot RESIDUAL / kernel="Normal"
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
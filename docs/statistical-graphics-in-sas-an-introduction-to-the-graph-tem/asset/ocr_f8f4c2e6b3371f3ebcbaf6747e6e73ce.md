# Figure 3 Fit Plot Created by PROC SGPLOT

![](bbox=[0.3, 0.11, 0.77, 0.39])

ODS Graphics is available in procedures in SAS/STAT, Base SAS, SAS/ETS, SAS/QC, SAS/GRAPH, and other products. SAS/GRAPH software is required for ODS Graphics functionality. The following step creates the regression fit plot displayed in Figure 1 along with the ANOVA table and fit statistics in Figure 2:

```
ods graphics on;

proc glm data=sashelp.class;
   model weight = height;
run;
```

Basic ODS Graphics functionality is discussed in many places including in “A Primer on ODS Statistical Graphics” (SAS/STAT User’s Guide). The documentation chapter for each SAS/STAT, SAS/QC, Base SAS, and SAS/ETS procedure that uses ODS Graphics provides examples, information about which graphs are produced by each procedure, and information about what syntax (if any) is required to make each plot.

ODS Graphics provides more than just a way to automatically produce graphs from analytical procedures. It also provides two powerful ways to produce custom graphs. First, there are the SG procedures. These procedures are PROC SGPLOT, PROC SGSCATTER, and PROC SGPANEL.² They provide a high level syntax for producing scatter plots, histograms, bar charts, box plots, scatter plot matrices, and many other types of statistical graphs. You can use these procedures instead of PROC GPLOT, PROC GCHART, and other legacy SAS/GRAPH procedures. The SG procedures are designed specifically for statistical work, and have statistical computation facilities directly built in to them. For example, the following step produces a scatter plot with a linear regression line, confidence limits, and prediction limits that is very similar to the plot that PROC GLM produces:

2 ODS Graphics does not need to be enabled with the ODS GRAPHICS statement to use the SG procedures or PROC SGRENDER.
The following steps create Figure 1.28:

```
proc template;
   define statgraph classfit1;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            modelband "cliband" / display=(outline);
            modelband "clmband";
            scatterplot y=y x=x;
            regressionplot y=y x=x / degree=3
               clm="clmband" cli="cliband";
         endlayout;
      endgraph;
   end;
run;

proc sgender data=sashelp.class template=classfit1;
run;
```

The REGRESSIONPLOT statement with the CLM="clmband" option displays the confidence limits according to the options specified on the MODELBAND statement named "clmband". This MODELBAND statement has no options so a default band plot is produced, which consists of a filled band with no outline. Similarly, the CLM="cliband" option displays the prediction limits according to the options specified on the MODELBAND statement named "cliband". This MODELBAND statement specifies that an outline of the band is to be displayed, but the band is not filled. Statements are executed in the order that they are specified in the template. The prediction limits are drawn first, then the confidence limits, then the scatter plot, then the fit function. Plot elements that are placed later can obscure previously placed plot elements. Hence, you do not want to draw the band plots last, since you will not be able to see the fit function and many of the points.

The following steps create Figure 1.29:

```
proc template;
   define statgraph classfit2;
      begingraph;
         entrytitle 'Cubic Fit';
         layout overlay;
            modelband "cliband" / fillattrs=GraphConfidence;
            modelband "clmband" / fillattrs=GraphConfidence2;
            scatterplot y=y x=x;
            regressionplot y=y x=x / degree=3
               clm="clmband" cli="cliband";
         endlayout;
      endgraph;
   end;
run;

proc sgender data=sashelp.class template=classfit2;
run;
```

In this example, the FillAttrs=GraphConfidence option uses the GraphConfidence style element to control the appearance of the prediction limits and the FillAttrs=GraphConfidence2 option uses the GraphConfidence2 style element to control the appearance of the confidence limits.
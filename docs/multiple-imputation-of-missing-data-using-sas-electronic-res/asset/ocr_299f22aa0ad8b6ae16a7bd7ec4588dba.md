![](bbox=[0.163, 0.088, 0.542, 0.313])

# Figure 3.2: Histogram of Price

![](bbox=[0.163, 0.363, 0.542, 0.59])

Figures 3.1 and 3.2 present histograms with superimposed normal curves. They provide an informal check of the normality assumption for the two continuous variables used in the imputation: SQFEET and PRICE. Although the small sample size for this example data set limits the ability to graphically analyze the properties of the data distributions, each variable appears to be relatively symmetrically, if not normally, distributed.

For the number of bedrooms in the home, BEDRM, we again use PROC SGPLOT to produce a horizontal bar graph.

```
proc sgplot data=houseprice3;
hbar bedrm;
run;
```
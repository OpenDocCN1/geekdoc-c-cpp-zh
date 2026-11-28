![](bbox=[0.13, 0.1, 0.5, 0.34])

![](bbox=[0.53, 0.1, 0.91, 0.34])

You can use PROC TRANSREG to create these plots when you want more explicit control of the results and when you are interested in a detailed statistical analysis of your data rather than simply a graph with a fit function.

The following data set contains measurements of monthly averaged atmospheric pressure differences between Easter Island and Darwin, Australia, for a period of 168 months (National Institute of Standards and Technology 1998):

```
data ENSO;
   input Pressure @@;
   Month=_N_;
   format Pressure 4.1;
   format Month 3.0;
   datalines;
12.9 11.3 10.6 11.2 10.9 7.5 7.7 11.7

   ... more lines ...
   ;
```

You can compute a penalized B-spline fit in two different ways for these data by using the following statements:

```
ods graphics on;

proc transreg data=enso;
   model identity(pressure) = pbspline(month) ;
   run;

proc transreg data=enso;
   model identity(pressure) = pbspline(month / sbc lambda=2 10000 range) ;
   run;
```

The results of these steps are displayed in Figure 1.18 and Figure 1.19. The plot in Figure 1.18 represents the global optimum, and the plot in Figure 1.19 represents a local optimum. For more information about penalized B-splines and this example see “The TRANSREG Procedure” (SAS/STAT User’s Guide).
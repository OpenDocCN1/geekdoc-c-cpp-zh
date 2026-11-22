# Figure 8.7 Monthly data UK unemployment for four years

![](bbox=[0.15, 0.11, 0.88, 0.54])

Program 8.4 uses PROC X12 to obtain a seasonal adjustment through the original X11 method using the default multiplicative version.

# Program 8.4 Seasonal adjustment of the monthly UK Unemployment series

```
PROC X12 data=sasas.UK_unemployment date=date;
var unemployment;
x11;
output out=out al c17 d10 d11 d12 d13;
run;
```

The most important series are stored in an output data set for later use by the OUTPUT statement. The seasonal factor is plotted in Figure 8.8. The seasonal behavior of the unemployment series has changed over the years. In the 1950s, the effect of seasonality was very pronounced, with about a 20% higher level in the winter months and 20% lower values in the summer months compared with the estimated adjusted level of the unemployment. But the seasonal fluctuations are reduced to approximately +/- 5% from around 1980.
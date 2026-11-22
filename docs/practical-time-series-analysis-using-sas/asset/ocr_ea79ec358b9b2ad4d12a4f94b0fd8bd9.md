```
cycle period=182.62 rho=1 variance=0 noest=(rho period variance) ;
cycle period=91.31 rho=1 variance=0 noest=(rho period variance);
estimate;
run;
ods graphics off;
```

The total fit is best displayed by the smoothed level plot, Figure 13.13. The model has a time-varying slope because this parameter is not restricted to a constant by fixing its variance at 0. This is successful for this aggregation level because the number of observations is larger than for the previous yearly or monthly data series. The slope coefficient becomes increasingly negative, as seen in Figure 13.14, as the downward trend accelerates at Figure 13.13. The autocorrelation plots show that some autocorrelation is present in the residual series, but if an additional lag is introduced by letting p=2, the estimation algorithm becomes unstable.

# Figure 13.13 The level component extracted from a series of every-second-day observations

![](bbox=[0.15, 0.29, 0.84, 0.69])
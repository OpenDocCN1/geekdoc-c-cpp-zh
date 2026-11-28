As Output 3.22 shows, the resulting hazard function is much choppier.

# Output 3.22 Smoothed Hazard Function Estimate with Smaller Bandwidth

![](bbox=[0.175, 0.195, 0.78, 0.54])

If you want confidence limits around the hazard function, you can get them using the CL option:

```
PROC LIFETEST DATA=recid PLOTS=H(CL) ;
```

However, as we see in Output 3.23, the hazard curve is greatly compressed because the confidence limits are so wide at the earliest and latest times.
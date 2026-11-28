# Output 3.2 Plot of the Survivor Function for Myelomatosis Data

![](bbox=[0.18, 0.18, 0.78, 0.53])

Notice that the graph contains plus signs (that look like tick marks) wherever there are censored observations. These marks can be very distracting when the data set is large with lots of censored observations. They can be suppressed by using the NOCENSOR option. Another useful option is ATRISK, which adds the number of individuals still at risk (not yet dead or censored) to the graph. To get a graph with 95% confidence limits around the survivor function, use the CL option. All three options can be specified with the statement

```
PROC LIFETEST DATA=myel PLOTS=S(NOCENSOR ATRISK CL); ;
```

which produces the graph shown in Output 3.3.
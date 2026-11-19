```
NSolve[0==24.97 - 0.00089x, x]
```

```
{(x -> 28056.2)}
```

It is also easy to put this new best-fit line on the previous graph with the model values and a few of the data points:

```
Table[ {m_catalyst[t h][[1]], h_diff[t h][[1]]} ,
{t, 0, 0.1, 31}];
```

```
Show[
ListPlot[%, Joined -> True,
AxesLabel -> {"mass,lbs", "h_diff,ft"}] ,
Graphics[{Point[{100, 24.9}], Point[{4100, 21.3}],
Point[{9100, 16.9}]}],
Plot[24.97 - 0.00089x, {x, 0, 30000},
PlotStyle -> Red]
]
```

![](bbox=[0.15, 0.58, 0.8, 0.9])
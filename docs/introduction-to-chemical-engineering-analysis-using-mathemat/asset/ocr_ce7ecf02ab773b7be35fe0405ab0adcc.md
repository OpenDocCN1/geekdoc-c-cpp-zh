```
Table[f[x], {x, 0, 10}]
Plot[f[x], {x, -10, 10}]
(0.5, 0.622459, 0.731059, 0.817574, 0.880797, 0.924142, 0.952574, 0.970688, 0.982014,
0.989013, 0.993307)
```

![](bbox=[0.23, 0.22, 0.8, 0.52])

When we plot the whole function at this value of k, we see that the transfer function is a beautiful sweeping s-shaped or sigmoidal curve. This version of the curve has been used for many other purposes including as mathematical metaphors for such widely varying phenomena as learning and for the lifecycle of a business. But, that wonderful shape happens just for a range of values of k. It is very important to learn how a change in the value of k, changes the function. By increasing the value of k, that is by increasing the gain, the function becomes steeper, looking more like a step than a sigmoid. At a value of k equals zero, the function is single valued at y and becomes a straight line parallel to the x-axis.

```
Table[Plot[f[x], {x, -10, 10}, PlotLabel -> {k="k"}],
{k, 0, 15, 5}]
```
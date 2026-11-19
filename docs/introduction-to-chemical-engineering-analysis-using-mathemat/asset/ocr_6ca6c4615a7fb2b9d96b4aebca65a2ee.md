To see how this works we can run a case as follows:

```
cstrttd[2, 1, 100, 2]
```

![](bbox=[0.26, 0.18, 0.71, 0.42])

```
{1., 100., 0.416277, 0.583723, 58.3723}}
```

There are a few things in this code that are worthy of explanation. We let θmin be expressed as a fraction of the mean value 0.001θm. We did this to avoid having zero in the calculation. Secondly, we set the range of ordinate values with this expression in PlotRange:

```
PlotRange -> {(0,2θm},{0,Max[Table[N[distfun[θm,δθ,θ]],[θ,θmin,θm,δθ]]]}}
```

This computes the maximum value of the distribution function and that becomes the upper value of the range of the ordinate.

The graph is the distribution of residence times about the mean. The bottom line of output gives us the integral of the PDF, the mean normalized residence time, the concentration of A and B and, finally, the conversion of A. We see from this graph that with the mean residence time of 100 and variance of 2, this appears to be a sharp distribution. What would happen if the r.t.d. were broader--say 30?

```
cstrttd[2, 1, 100, 30]
```
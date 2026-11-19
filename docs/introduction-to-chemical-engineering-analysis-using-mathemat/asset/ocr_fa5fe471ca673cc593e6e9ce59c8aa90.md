![](bbox=[0.28, 0.09, 0.74, 0.33])

To round out this section, let's compare Sin[x]/x with Sin[RandomReal[x]]/RandomReal[x]. First we will use Plot, then we will use ListPlot to see the difference and we will take the Fourier transform of each data set, and replot the Absolute Value squared to see what we can learn about regularity and behavior:

```
Plot[Sin[x]/x, {x, 0.1, 1000}]
Table[{x, Sin[x]/x}, {x, 0.1, 1000, .25}];
ListPlot[%]
ListPlot[%, Joined -> True]
Fourier[%], FourierParameters -> {1, 1}];
Abs[%]^2;
ListPlot[Abs[%]^2, Joined -> True]
```

```
Plot[Sin[RandomReal[x]]/RandomReal[x], {x, 0.1, 1000}]
Table[{x, Sin[RandomReal[x]]/RandomReal[x]}, {x, 0.1, 1000, 0.25}];
ListPlot[%]
ListPlot[%, Joined -> True]
Fourier[%], FourierParameters -> {1, 1}];
Abs[%]^2;
```
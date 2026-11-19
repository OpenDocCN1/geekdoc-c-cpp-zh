![](bbox=[0.135, 0.085, 0.475, 0.275])

![](bbox=[0.525, 0.085, 0.875, 0.275])

![](bbox=[0.135, 0.295, 0.475, 0.485])

![](bbox=[0.525, 0.295, 0.875, 0.485])

Lastly, we can take one more step and use the power of Mathematica even more explicitly. We can redo the code and let it be a function of just ka. This is useful if we want to focus on the effect of this one parameter. We can also choose to use only the graph of the pressure of the adsorbate in the exit stream. This is most useful because this is what we measure. Then we can use this new function ads3 inside the Manipulate function. We set ka as the variable and Mathematica generates a “slider” for us from the plot. Using a wide range of ka values (0.001 to 10) and very small steps (0.0001), we compute each of these curves and we can see how the behavior changes. This cannot be seen in the print version of the book, but, hopefully, it is obvious how it works.

```
ads3[Ka_]:=
Module[{{tmax = 500000, kd = 1/10^5, Cstot = 1/10^9,
qf = 1500, q = 1500, Mw = 16, Pi = 1.1, R = 82.05,
T = 300, ε = 0.4, V = 2 * 10^6, ρs = 2., As = 1.2 * 10^7,
b, ρgo, ρfi, ρfi, pi, ρpi, pi, ρpj, cj, ccj, res},
```
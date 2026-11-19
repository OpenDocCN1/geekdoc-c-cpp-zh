![](bbox=[0.18, 0.08, 0.75, 0.38])

This is a very nice visual comparison. We see that the conical tank reaches the maximum level in about half the time with the same input flow rate. Next we can also plot and compare the volume as a function of time for the two systems. But we don't need the plot to know the answer. In both cases the input flow rate was constant and equal. Therefore the change in volume in both tanks is equal at each and every time.

```
Clear[h, q, H, R, L]
(* Clear all values *)
vcn[t_] := \frac{\pi R^2}{3H^2} hcn[t]^3
(* Volume as a function of time for the conical tank *)
R = 10;
qf = 10;
(* Parameter values *)
H = 10;
\frac{\pi R^2}{3} \frac{Ht^3}{N}
(* The maximum volume *)
plvcn = Plot[vcn[t], {t, 0, 100}, PlotStyle -> Hue[0.8], AxesLabel -> {t, "V [ t ] / tn^3"}]
Show[plvvt, plvcn, Graphics[Line[{(0, 1000), (200, 1000)}]]]
```
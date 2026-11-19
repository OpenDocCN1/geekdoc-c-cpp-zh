```
h [r]^3 = \frac{3 q_f H^2}{\pi R^2} t

h [t] = \sqrt[3]{\frac{3 q_f H^2}{\pi R^2} t}
```

With the conical tank the change in level with respect to time is even faster than for the triangular trough.

```
Clear[h, q, H, R, L]
(* Clear previous settings *)
hcn[t_] := \frac{3 q_f H^2}{\pi R^2} t (* Define the function *)
(* Set the parameter values *)
R = 10;
qf = 10;
H = 10;
\frac{\pi R^2}{3} H^3 // N
(* Compute the total volume *)
plhcn = Plot[hcn[r], {r, 0, 104}, PlotStyle -> Hue[0.6], AxesLabel -> {t, "h [t] / ft"}];
(* Plot the level function in blue, but suppress it with ";", *)
Show[plht, plhcn,
Graphics[{Dashed, Line[{{0, 0}, {200, 10}}]],
Graphics[{Dashed, Line[{{0, 0}, {200, 10}}]]]]
(* Show allows us to put the graphs of the level in the conical tank (blue),
the triangular trough (orange), a linear process (dashed) and the maximum
level (horizontal) all at once. *)
1047.2 ft^3
```
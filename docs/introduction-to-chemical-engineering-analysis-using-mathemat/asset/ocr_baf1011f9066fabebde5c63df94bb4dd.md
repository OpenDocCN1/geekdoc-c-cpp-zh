![](bbox=[0.21, 0.08, 0.74, 0.57])

```
x=.
(* This does all that we need to do to get the surface in the xz plane *)
Point/@
Table[
Table[{x, 0, z}, {z, 0, 2 - 0.5*x^2, 0.05}],
{x, 0, 2, 0.05}];
sidexyz = Graphics3D[%, Axes -> True,
AxesLabel -> {x, y, z}];
surf2 = Show[%]
```
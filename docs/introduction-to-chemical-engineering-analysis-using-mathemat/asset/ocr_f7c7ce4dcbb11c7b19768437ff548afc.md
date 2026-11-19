same. We will call this rightGate because it replies with True when the first value of each pair is equal to 1.

```
rightGate[x_, y_] := Module[{f}, {x, y, z = Join[x, y]};
z1 = Partition[z, 4];
z2 = Transpose[z1];
f = 1/(1 + Exp[-20(x * 1 + y * 0 - .5))]/Round[)]
rightGate[input1, input2];
TableForm[%//Transpose,
TableHeadings ->
{{"RIGHTTruth"}, {"in1", "in2", "in1 AND in2"}}]
```

| RIGHT Truth | in1 | in2 | in1 AND in2 |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 |

Show[

```
Plot[(-x + 1.333), {x, 0, 1.333}, PlotStyle -> {Red},
PlotLabel -> {(Red, "AND"), (Blue, "OR"),
(Purple, "UP"), (Green, "RIGHT")]}.
Plot[(-y + 1), {y, 0, 1},
PlotStyle -> {Blue, Dashed}],
Graphics[
(PointSize[Large], Red, Point[{1, 1}])]
].
```
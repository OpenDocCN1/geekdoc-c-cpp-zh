This shows us the line as a continuous function, but, it does not show us individual values of the function on the graph, i.e., we may want to see specific points. To do this we again use the Table function, but this time instead of reporting on just the y values, we will report the x value associated with each y value, that is to say Table will report out { x, y } as dyads that can then be examined and graphed with ListPlot:

```
Table[{x, y}, {x, -10, 10}]
```

(* In this statement Table is computing all the values of y at the given x values and it is associating each y with an x value. *)

```
{(-10, -47), (-9, -42), {-8, -37}, {-7, -32}, {-6, -27}, {-5, -22}, {-4, -17}, {-3, -12}, {-2, -7}, {-1, -2}, {0, 3}, {1, 8}, {2, 13}, {3, 18}, {4, 23}, {5, 28}, {6, 33}, {7, 38}, {8, 43}, {9, 48}, {10, 53}}
```

```
ListPlot[%]
```

(* % means the latest output. Here we take the latest or last output, the list of dyads of x and yand we plot just those points using ListPlot. *)

![](bbox=[0.25, 0.46, 0.78, 0.72])

Alternatively, the Plot and the ListPlot can be shown together as one graph by combining them with Show:

```
Show[ListPlot[Table[{x, y}, {x, -10, 10}]], Plot[y, {x, -10, 10}]]
```

(* The Show command literally shows both the output of the ListPlot and of the Plot commands in one graph. *)
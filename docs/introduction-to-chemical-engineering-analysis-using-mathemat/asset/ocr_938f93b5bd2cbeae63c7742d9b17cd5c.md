```
dataset//MatrixForm
```

```
( 0 10 )
2 8.2
4 6.7
6 5.5
8 4.5
10 3.7
12 3.
14 2.5
16 2.
20 1.4
24 0.9
28 0.6
32 0.4
36 0.3
40 0.2
44 0.1
50 0.1 )
```

Although we did each step interactively, we can do it all at once as follows:

```
dataset = Transpose[Partition[Join[tim1, dat1], Length[dat1]]]
```

```
{{0, 10}, {2, 8.2}, {4, 6.7}, {6, 5.5}, {8, 4.5}, {10, 3.7}, {12, 3.}, {14, 2.5}, {16, 2.},
{20, 1.4}, {24, 0.9}, {28, 0.6}, {32, 0.4}, {36, 0.3}, {40, 0.2}, {44, 0.1}, {50, 0.1}}
```

We can now use ListPlot to display this data:

```
ListPlot[dataset]
```
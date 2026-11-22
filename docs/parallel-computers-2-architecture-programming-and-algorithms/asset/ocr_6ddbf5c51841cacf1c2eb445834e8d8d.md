![](bbox=[0.19, 0.1, 0.81, 0.38])

FIGURE 5.1 The routing for the sequential sum method for forming all the partial sums of eight numbers, \(x_i = \sum_{k=1}^i d_j, j = 1, ..., 8\). The vertical axis is time, the horizontal axis is storage location or processing element number. Routing of data across the store is indicated by an arrow.

this algorithm in figure 5.1 for the case \(n = 8\). The sequence of evaluations takes place from the bottom moving upwards; operations that can be evaluated in parallel are shown on the same horizontal level. It is clear that at each time level only one operation can be performed (parallelism = 1), and we say that the sequential sum algorithm has

```
\(n - 1 \text{ additions with parallelism 1.}\) (5.12b)
```

and the operations' counts are

```
\(s = n - 1 \quad q = n - 1 \quad \bar{n} = 1.\) (5.12c)
```

In order to quantify the routing, we suppose that the horizontal axis in figure 5.1 indicates the relative location of the data in the memory of a serial or pipelined computer, or in the case of a processor array the processing element number. Variables in the same horizontal position do not necessarily overwrite each other. If overwriting is not required, such variables may be stored in different locations in the same re of a processor array, or in a different sequence of locations in a serial or pipelined computer.

A unit parallel routing operation is defined as a shift of all elements of an array in parallel to a set of neighbouring PEs. In the simplest case of
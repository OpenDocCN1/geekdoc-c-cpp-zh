![](bbox=[0.18, 0.1, 0.8, 0.25])

FIGURE 3.10 Two-step connections.

# 3.2.2 Applications to Graph Theory II

In Section 1.1.2 on page 25 we showed that a graph such as the one shown on the left in Figure 3.10 could be represented by a matrix. Specifically, if the vertices are \(V_1, V_2, \dots, V_n\), then the graph is represented by the matrix \(M\), where \(m_{ij}\) is the number of arrows from \(V_i\) to \(V_j\).
Hence, from the table on page 25, the graph on the left in Figure 3.10 is represented by the matrix

```
[ 0 1 0 1 ]
[ 1 0 0 1 ]
[ 0 1 0 1 ]
[ 1 0 2 0 ]
```

We say that two points \(A\) and \(B\) of a directed graph are 2-step connected if there is a point \(C\) such that \(A \rightarrow C \rightarrow B\).

In Section 1.1, we interpreted the graph on the left in Figure 3.10 as representing daily flights between cities, in which case the graph on the right shows the 2-step connections between the cities. (We allow overnight stays so that, e.g., one could go out on one flight and return on an earlier flight.) Circles represent a trip starting and ending at the same city. In Exercise 1.47 on page 27, you discovered that the matrix of this graph is

```
[ 2 0 2 1 ]
[ 1 1 2 1 ]
[ 2 0 2 1 ]
[ 0 3 0 3 ]
```

There is a remarkably easy way to produce \(N\); it is just \(M^2\)! Similarly, \(M^2\) represents the graph of 3-step connections in the graph. The reason this works is explained in the proof of the following theorem.

> **Theorem 3.7** _Let_ \(M\) _be the matrix of a directed graph G. Then for all_ \(k\) _the matrix_ \(M^k\) _is the matrix of the graph of k-step connections in G._
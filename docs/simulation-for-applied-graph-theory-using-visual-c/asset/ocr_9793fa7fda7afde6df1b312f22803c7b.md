![](bbox=[0.28, 0.11, 0.71, 0.52])

FIGURE 5.11 Minimum spanning tree (MST) for the minimum energy tree of broadcasting in the network.

The transmission nodes are nodes v2, v1, v4, v7, v6, v5 and v8. The order in which the edges are added in this example is

$e_{3,10} \rightarrow e_{3,5} \rightarrow e_{4,10} \rightarrow e_{5,7} \rightarrow e_{8,9} \rightarrow e_{6,10} \rightarrow e_{6,9} \rightarrow e_{2,10} \rightarrow e_{1,8}$.

The energy cost for each selected edge in the minimum spanning tree can be seen in Table 5.4.

The cost or the overall transmitter power for the minimum energy tree of broadcasting in the network using Equation 5.4 is computed as follows:

```
P = Q_{3,10.5} + P_{1,10} + P_{5,7} + P_{8,9} + Q_{6,10.9} + P_{2,10} + P_{1,8}
= max(P_{3,10} P_{3,5}) + P_{4,10} + P_{5,7} + P_{8,9} + max(P_{6,10} P_{6,9}) + P_{2,10} + P_{1,8}
= 2 + 2 + 2 + 2 + 5 + 6 + 7
= 26.
```

# 5.4.1 Code5C: Broadcasting Problem

Code5C is a simple broadcasting problem in the ad hoc wireless communication network using Kruskal's algorithm. The output of Code5C is shown in Figure 5.12, which consists of
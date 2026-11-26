```
SetItemText (k, 1, s); s.Format (L"%lf", error[k]); table.
}
if (k==m+1)
{
s.Format (L"Final Solution Lambda=% .6lf",
Eigen [k] .lambda ;
}
dc.TextOutW(600, 525, s);
}
for (i=1;i<=n;i++)
{
s.Format (L"%lf", Eigen [k] .v[i]) ; table.
SetItemText (k, i+2, s) ;
}
}
}
```

# 3.3 Greedy Algorithm

Coloring the nodes of a graph is an NP-hard problem. Fundamentally, a greedy algorithm can be designed by taking one node v_i of the graph G(V, E) at a time. This node's color is compared with the colors of the rest of the nodes in the graph. Let c_i = k be the color assigned to v_i. The idea starts with the first node v_1. As initial values, assign the first color k = 1 to this node and k = 0 to all other nodes; that is, c_1 = 1 and c_i = 0. Next, select the second node v_2. Check for the adjacency between (v_1, v_2). If v_1 and v_2 are not adjacent, then v_2 will share the same color k = 1 as v_1. Otherwise, if v_2 is adjacent to v_1, then v_2 cannot be assigned with c_2 = 1. This node will definitely get the next color, or c_2 = 2.

Continuing with the next node v_3, again let k = 1. A check is made on the adjacencies of the pairs (v_3, v_1) and (v_3, v_2). If (v_3, v_1) is adjacent then k increases by one to make c_3 = 2; otherwise, c_3 = 1. Similarly, if (v_3, v_2) is adjacent, then k increases by one again; otherwise, this value will not change. With that, the assignment becomes c_3 = 1, c_3 = 2, or c_3 = 3, depending on the adjacency status on (v_p, v_q) and (v_3, v_2).

This iterative process is repeated with i = 4,5,...,n. The color k starts with one at each i iteration, and increases by one for every adjacency in the pairs (v_i, v_j) for j = 1,2,...,n. The last value of k at the end of the iterations becomes the final color for v_i.

The whole idea of the greedy algorithm can be summarized as follows:

+   //Greedy algorithm for node coloring
+   Input:
+   n = number of nodes,
+   Coordinates of v_i for i = 1,2,...,n,
+   Adjacency range R.
+   Initialize: let the node colors c_1 = 1, c_i = 0, for k = 2,3,...,n.
+   Determine the adjacency of (v_p, v_q) for i, j = 1,2,...,n.
+   Process:
+   For i = 1 to n
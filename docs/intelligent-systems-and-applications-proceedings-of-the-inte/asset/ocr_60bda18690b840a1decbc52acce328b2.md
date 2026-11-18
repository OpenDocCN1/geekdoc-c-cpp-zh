minimum integer that can represent different vertex colors, one integer one color. The corresponding optimization problem is to find the minimum number of colors for all the vertices in the conflict graph.

# Algorithm 2. Color interfering checking theorem

```
VERTEX_COLOR(G(V,E)){
for(i= 1 to |V|){
c=1;
while( ∃ a vertex adjacent to v_i, with color c) do {
c=c+1;
}
Label v_i with color c;
}
}
```

![](bbox=[0.105, 0.355, 0.895, 0.675])

# Fig. 2. Chip interfering check example

Fig. 2(a) shows a state of chip arrangement. To form an interference graph as shown in Fig. 2(c) and (f), both a horizontal and vertical scans from the boundary of each chip are issued. The interference with any other chips are recorded and forms a connection with the originating chip. The resulted conflict graph is shown in Fig. 2(b) and (c) for horizontal and vertical scan respectively. Finally, a full scale conflict graph is formed in Fig. 2(d) combining Fig. 2(b) and (c).

As Algorithm 2, in the process of coloring the vertex of the undirected graph G(V, E), the initial state of all the points of the color c (c represents the color to a positive integer) are the same (c = 0) as shown in Fig. 2(c), and sequentially scanning
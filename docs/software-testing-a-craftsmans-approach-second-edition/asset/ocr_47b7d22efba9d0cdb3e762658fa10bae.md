![](bbox=[0.22, 0.06, 0.78, 0.42])

Figure 13.7 Neighborhood integration.

# 13.3.2 Neighborhood Integration

We can let the mathematics carry us still further by borrowing the notion of a neighborhood from topology. (This is not too much of a stretch — graph theory is a branch of topology.) The neighborhood of a node in a graph is the set of nodes that are one edge away from the given node. In a directed graph, this includes all the immediate predecessor nodes and all the immediate successor nodes (notice that these correspond to the set of stubs and drivers of the node). The neighborhoods for nodes 16 and 26 are shown in Figure 13.7. The 11 neighborhoods for the SATM example (based on the call graph in Figure 13.2) are listed in Table 13.3.

We can always compute the number of neighborhoods for a given call graph. Each interior node will have one neighborhood, plus one extra in case leaf nodes are connected directly to the root node. (An interior node has a nonzero indegree and a nonzero outdegree.) We have:

```
Interior nodes = nodes – (source nodes + sink nodes)
Neighborhoods = interior nodes + source nodes
which combine to:
Neighborhoods = nodes – sink nodes
```

Neighborhood integration yields a drastic reduction in the number of integration test sessions (down to 11 from 40), and it avoids stub and driver
deg(v) = Indeg (v) + outdeg (v)

In the above graph
deg(V4)=3, indeg(V4)=2 and outdeg(V4)=l

A **Cycle** is a path that starts and ends at the same vertex and include at least one vertex.

An edge is a **Self-Loop** if two if its two endpoints coincide. This is a form of a cycle.

A vertex v is **Reachable** from vertex u or “u reaches v” if there is a path from
u to v. In an undirected graph if v is reachable from u then u is reachable
from v. However, in a directed graph it is possible that u reaches v but there
is no path from v to u.

A graph is **Connected** if for any two vertices there is a path between them.

A **Forest** is a graph without cycles.

A **Sub-Graph** of a graph G is a graph whose vertices and edges are a subset
of the vertices and edges of G.

A **Spanning Sub-Graph** of G is a graph that connects all the vertices of G.

A **Tree** is a acyclic connected graph.

A **Spanning tree** of a graph is a spanning sub-graph, which is also a tree that
means, a connected graph, which connects all the vertices of graph and that,
does not have a cycle.
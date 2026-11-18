moves but f(p) stays constant (the edges in E correspond to links where distances are preserved) and expanding about the constant value in a Taylor series while ignoring higher-order terms (for a formation undergoing smooth motion), the following relation is obtained:

```
J_f(p)\delta p = 0 \Rightarrow J_f(p)\dot{p} = 0 (2.25)
```

where \delta p is an infinitesimal perturbation of the formation and the rigidity matrix J_f is the Jacobian of f.

When the formation is rigid, the only permissible smooth motions are translation and rotation of the whole formation. In the plane, this accounts for three linearly independent vectors, and so the kernel of J_f has a dimension of three.

**Theorem 54** A formation F(G, p) is **rigid** if and only if rank |J_f| = 2|V| - 3, which is the maximum rank J_f can have.

For generic configurations, information about formation rigidity is contained in the graph, which allows for a purely combinatorial characterization of rigidity.

**Theorem 55** A graph G(V, E) in the plane is a **rigid graph** if and only if there exists a sub-set E'' of edges that the induced sub-graph G'(V', E'') satisfies the following:

+   1. |E''| = 2|V| - 3;
+   2. Any sub-graph G''(V'', E'') of G' with at least two vertices satisfies |E''| \le 2|V''| - 3.

**Definition 56** A graph is called **minimally rigid** if it is rigid and there exists no rigid graph with the same number of vertices and a smaller number of edges.

A graph is minimally rigid if removing any edge results in a loss of rigidity. The minimum number of required edges is linear in the number of UAVs. In contrast, in an all-to-all information architecture, i.e., every inter-UAV distance is actively maintained, the number of required edges is quadratic in the number.

**An asymmetric information architecture** is modeled by a directed graph in which a direction is assigned to every edge with an outward arrow from the UAV responsible for controlling the inter-UAV distance. Because only one UAV is responsible for controlling a particular inter-UAV distance, the overall information complexity is reduced by half. This structure minimizes the number of information links and may be necessary when there is limitation on sensor range. In this case, rigidity is necessary, but not sufficient, to preserve all inter-UAV distance in a formation with a directed graph.
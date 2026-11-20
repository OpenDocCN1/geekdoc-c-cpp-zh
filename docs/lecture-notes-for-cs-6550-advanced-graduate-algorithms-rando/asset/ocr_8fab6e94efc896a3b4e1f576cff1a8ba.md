![](bbox=[0.335, 0.105, 0.655, 0.285])

Figure 12.1: A Steiner tree. The terminals are squares, and the Steiner nodes are circles. The dashed ovals indicate the full components of the Steiner tree.

linear programming relaxation of this integer program is

```
minimize \sum_{e \in A} c_e y_e
subject to \sum_{e \in \delta^+(S)} y_e \ge 1, \quad \forall S \subseteq V - \{r\}, S \cap R \neq \emptyset,
y_e \ge 0, \quad \forall e \in A.
```

Although not the most direct proof, one consequence of Exercise 7.5 is that if we consider an input for which V = R, i.e., there are no Steiner nodes, and hence this is really a minimum spanning tree instance, then this LP relaxation of this bidirected cut formulation has integer extreme points, and hence the LP relaxation is the initial integer program.

We shall present algorithms for the Steiner tree problem that combine this idea with the notion of the full component decomposition. Again, we select one of the terminals as the root node r. Then, for any Steiner tree, we orient its edges towards the root, and decompose this tree into its full components. Each full component is now a directed graph (as shown in Figure 12.2). Furthermore, if we label each node in the graph with its distance (in terms of the number of edges in the (unique) path) to the root r, for each full component C, we shall call the node with minimum distance label the sink(C) - of course, this sink must be a terminal node, and the induced directed Steiner tree on C is directed toward sink(C), in much the same way that the entire Steiner tree is directed toward the root r. Such directed full components, with their specified sink nodes, will be the building blocks of our new integer programming formulation. Abusing notation slightly, let C now denote a directed full component with specified sink node; we let R(C) denote the terminals of C (which includes sink(C)). Let C denote the set of all such directed full components.

We introduce a 0-1 decision variable x_C for each such directed full component C \in C. Note that c(C) denotes the total cost of the edges in the directed full component C. To specify a Steiner tree, we merely list its directed full components. Of course, we need to formulate a set of constraints that enforces that a given set of directed full components is, in fact, a feasible Steiner tree. We can do this again by cut constraints: for each subset S \subseteq R - {r}, we require that there is a directed full component C included such that sink(C) \notin S, but there exists some other terminal node v \in R(C) - {sink(C)} such that v \in S. Extending the usual notation in
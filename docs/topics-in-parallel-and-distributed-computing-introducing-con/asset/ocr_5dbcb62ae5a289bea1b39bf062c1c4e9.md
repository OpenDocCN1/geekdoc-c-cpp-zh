adding two numbers are both $O(1)$ operations—the algorithm we developed is asymptotically optimal with $T_\infty = \Theta(\lg n)$ for an array of length $n$.

We need a more precise way of characterizing the execution of a parallel program so that we can describe and compute the work, $T_1$, and the span, $T_\infty$. We will describe a program execution as a DAG, where we have the following:

+   - Nodes are pieces of work of the program performs. Each node will be a constant—that is, $O(1)$—amount of work that is performed sequentially. So $T_1$ is asymptotically just the number of nodes in the DAG.
+   - Edges represent that the source node must finish before the target node begins—that is, there is a computational dependency along the edge. This idea lets us visualize $T_\infty$ with unlimited processors, we would immediately start every node as soon as its predecessors in the graph had finished. Therefore, $T_\infty$ is just the length of the longest path in the DAG.

Figure 7.6 shows an example DAG and the longest path, which determines $T_\infty$.

If you have studied combinational hardware circuits, this model is strikingly similar to the DAGs that arise in that setting. For circuits, work is typically called the size of the circuit, (i.e., the amount of hardware), and span is typically called the depth of the circuit, (i.e., the time, in units of "gate delay," to produce an answer).

With basic fork-join divide-and-conquer parallelism, the execution DAGs are quite simple: The $O(1)$ work to set up two smaller subproblems is one node in the DAG. This node has two outgoing edges to two new nodes that start doing the two subproblems. (The fact that one subproblem might be done by the same thread

![](bbox=[0.2, 0.56, 0.8, 0.74])

**FIGURE 7.6** An example DAG and the path (see the thicker arrows) that determines its span.

5 A directed acyclic graph (DAG: the word "graph" here is the name for a data structure and does not mean a chart for presenting data) is a set of nodes and edges between pairs of nodes where each edge has a direction (a source that it starts from and a target that it ends at). Furthermore, the graph is acyclic, which means you cannot start at any node, follow edges from the source to the target, and get back to the starting node.
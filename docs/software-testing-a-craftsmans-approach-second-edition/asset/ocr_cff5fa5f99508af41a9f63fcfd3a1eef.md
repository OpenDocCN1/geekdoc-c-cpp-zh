# Definition

Given a graph G = (V, E), its condensation graph is formed by replacing each component by a condensing node.

Developing the condensation graph of a given graph is an unambiguous (i.e., algorithmic) process. We use the adjacency matrix to identify path connectivity, and then use the equivalence relation to identify components. The absolute nature of this process is important: the condensation graph of a given graph is unique. This implies that the resulting simplification represents an important aspect of the original graph.

The components in our continuing example are S1 = {n1, n2, n3, n4, n5, n6} and S2 = {n7}.

No edges can be present in a condensation graph of an ordinary (undirected) graph. Two reasons are:

+   1. Edges have individual nodes as endpoints, not sets of nodes. (Here, we can finally use the distinction between n7 and {n7}.)
+   2. Even if we fudge the definition of edge to ignore this distinction, a possible edge would mean that nodes from two different components were connected, thus in a path, thus in the same (maximal!) component.

The implication for testing is that components are independent in an important way, thus they can be tested separately.

# 4.1.7 Cyclomatic Number

Another property of graphs has deep implications for testing: cyclomatic complexity.

# Definition

The cyclomatic number of a graph G is given by V(G) = e – n + p, where

+   e is the number of edges in G
+   n is the number of nodes in G
+   p is the number of components in G

V(G) is the number of distinct regions in a graph. Recall our discussion of vector spaces and the notion of a basis set. One formulation of structural testing postulates the notion of basis paths in a program and shows that the cyclomatic number of the program graph (see the end of this chapter) is the number of these basis elements.

The cyclomatic number of our example graph is V(G) = 5 – 7 + 2 = 0. When we use cyclomatic complexity in testing, we will (usually) have strongly connected graphs, which will generate graphs with larger cyclomatic complexity.
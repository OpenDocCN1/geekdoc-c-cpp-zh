![](bbox=[0.15, 0.1, 0.85, 0.23])

FIGURE 1.5 Examples of regular graphs. (a and c) Undirected graphs where each node has a degree of 2 and 3, respectively. (b) Directed graph with each node having in-degree and out-degree of 1 each.

a tree are leaves and their removal will still retain the status of the graph as a tree. Every internal node in a tree is an articulation point, and its removal will split the tree into a disconnected graph. Every edge of a tree is a bridge and its removal will also break the tree into a disconnected graph.

Figure 1.6a is a tree while Figure 1.6b is a directed tree. Both graphs have n = |V| = 8 and m = |E| = 7. A directed tree is a digraph that has its orientation originating from one or more nodes called a root. A root can be a leaf or internal node. The maximum distance from the root to a leaf in the tree is the number of levels of the tree. The level number starts with 1 at the root and increases toward the leaves. The total number of levels is the maximum distance from the root to the leaves plus one. The rooted directed tree in Figure 1.6b has v2 as its root. The tree has three levels with {v2} at level 0, {v6, v1, v3} at level 1, and {v8, v7, v4, v5} at level 2.

A binary tree is a tree where every node has a maximum degree of 2. A binary tree has a root whose degree is 1 or 2. A complete binary tree is one where the degrees of the root and leaf are 2 and 1, respectively, while the internal nodes have degrees of 3. It can be shown that a complete binary tree with r levels has \sum_{i=0}^{r-1} 2^i nodes where 2^{r-1} of them are leaves.

The tree in Figure 1.6a is a spanning tree of the graph in Figure 1.1. Spanning tree G' is a tree subgraph of the graph G that maintains the same nodes. G' is derived from G by

![](bbox=[0.15, 0.665, 0.85, 0.85])

FIGURE 1.6 (a) Undirected tree and (b) rooted directed tree.
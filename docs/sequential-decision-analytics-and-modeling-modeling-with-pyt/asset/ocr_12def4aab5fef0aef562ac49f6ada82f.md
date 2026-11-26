# Stochastic Shortest Path Problems - Static

Shortest path problems over graphs are both an important application area (arising in transportation, logistics, and communication), but are also a fundamental problem class that arises in many other settings. The most familiar shortest path problem is the classical deterministic problem illustrated in Figure 5.1, where we have to find the best path from node 1 to node 11, where the cost of traversing each arc is known in advance.

Shortest path problems build on a fundamental dynamic programming recursion. Let

+   - $\mathcal{N} = \text{the set of all nodes in the network (the nodes } 1, 2, \dots, 11),$
+   - $\mathcal{N}_i^+ = \text{the set of all nodes that can be reached directly from node } i,$
+   - $\mathcal{N}_j^- = \text{the set of all nodes that are connected to node } j,$
+   - $\mathcal{L} = \text{set of all links } (i, j) \text{ in the network},$
+   - $c_{ij} = \text{the cost of traversing link } (i, j) \text{, where } j \text{ is assumed to be in the set } \mathcal{N}_i^+.$
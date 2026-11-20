# Adjacency Lists

Let G be a graph with n vertices, in which n > 0. Let V(G) = {v1, v2, ..., vn}. In the adjacency list representation, corresponding to each vertex, vi, there is a linked list such that each node of the linked list contains the vertex, v, such that (v, v) ∈ E(G). Because there are n nodes, we use an array, A, of size n, such that A[i] is a reference variable pointing to the first node of the linked list containing the vertices to which vi is adjacent. Clearly, each node has two components, say vertex and link. The component vertex contains the index of the vertex adjacent to vertex i.

# EXAMPLE 20-4

Consider the directed graphs of Figure 20-4. Figure 20-5 shows the adjacency list of the directed graphs G1 and G2.

![](bbox=[0.2, 0.39, 0.9, 0.67])

FIGURE 20-5 Adjacency list of graphs of Figure 20-4

# Operations on Graphs

Now that you know how to represent graphs in computer memory, the next obvious step is to learn the basic operations on a graph. The operations commonly performed on a graph are as follows:

+   1. Create the graph. That is, store the graph in computer memory using a particular graph representation.
+   2. Clear the graph. This operation makes the graph empty.
+   3. Determine whether the graph is empty.
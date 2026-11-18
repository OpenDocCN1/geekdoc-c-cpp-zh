# 2 Preliminaries

Let G = (V, E) a finite, simple and undirected graph, where V and E \subseteq \{(u, v) | u, v \in V\} denote the vertex and edge sets of G, respectively.

A grid graph is a graph in which vertices lie only on integer coordinates and edges connect all vertices that are separated by a distance of one. A solid grid graph is a grid graph without holes. The rectangular grid graph R(m, n) is the subgraph of G^{inf} (infinite grid graph) induced by a set of vertices V(m, n) = \{(v_x, v_y) | 1 \le v_x \le m, 1 \le v_y \le n\}, where v_x and v_y are respectively x and y coordinates of v. A rectangular grid graph is also called a mesh. Please refer [7] for a formal definition.

To clarify following operations, we will color every vertex v black if v_x + v_y is odd or white otherwise. We consider a mesh R(m, n) odd-sized (even-sized) if and only if mn is odd (even). Figure 1 shows an example of a colored even-sized mesh R(4, 2). Note that for any edge e, there is one and only one black (white) vertex incident to e.

![](bbox=[0.425, 0.385, 0.585, 0.445])

Fig. 1. Example of colored even-sized mesh R(4,2).

A simple path P = (v_1, ..., v_k) in a graph G = (V, E) is a sequence of vertices from V satisfying both \forall 1 \le i, j \le k, i \neq j : v_i \neq v_j and \forall 1 \le i < k : (v_i, v_{i+1}) \in E. We denote the length of the path by |P| = k. Thus, to determine the longest path in G formally means to find P_{max} such that

|P_{max}| = \max_{P \text{ is a path in } G} |P| (1)

Clearly, P_{max} is a Hamiltonian path in R(m, n) if and only if |P_{max}| = mn.

A sequence of vertices C = (v_1, ..., v_k) is a cycle in R(m, n) if and only if \forall 1 \le i, j < k, i \neq j : v_i \neq v_j, \forall 1 \le i < k : (v_i, v_{i+1}) \in E and v_1 = v_k. Defining length of a cycle and the longest cycle is analogous with path. Also, C is a Hamiltonian cycle in R(m, n) if and only if |C| = mn + 1. Some more properties, attributes and definitions concerning meshes can be found in [8, 6].

In the following, we will focus on finding the longest end-to-end path. Therefore, we will use the notation P(R(m, n), s, t) to denote the problem of finding the longest path in mesh R(m, n) with s and t as distinct start and terminal vertices, respectively. Without loss of generality, we will assume m \ge n and s_x \le t_x.

Several studies have been published proving various attributes for P(R(m, n), s, t), such as existence of the Hamiltonian path/cycle or bounds for the longest path and cycle length [6, 8]. In [7, 8], an algorithm for P(R(m, n), s, t) with linear complexity was introduced and proved to be correct. The algorithm
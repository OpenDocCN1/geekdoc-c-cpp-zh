
the set of edges. So, we are not truly "wasting" memory. Moreover, in case the dense graph is also weighted, the adjacency matrix easily allows us to include this information on the weights: the matrix element $A_{ij}$ is set equal to the weight of the link $(i, j)$ or zero if such a link does not exist. In case of directed graphs, the adjacency matrix allows us to easily distinguish between the edges leaving the vertex $i$ (those on the $i$-th row) from those arriving at vertex $i$ (those on the $i$-th column). On the right side of Figure 17.3 we included an example of a weighted, directed graph, together with its adjacency matrix representation.

### 17.2.2 Adjacency lists

In order to obtain the adjacency list representing a graph, we build for each of its vertices a list with its neighbors. Each list has a length equal to the corresponding vertex degree. In general, the order in which the neighbors of a given vertex are included in the list is unimportant. So, for each of the $N$ lists we can use the easiest data structure, for example, the bucket described in Section 16.1. Figure 17.4 contains an example of a graph and its representation in terms of adjacency lists: `neigh[]` is an array of pointers (Section 6.5.1) with each element pointing to a list of neighbors. It is convenient to also keep an array `degree[]` with the degrees of the vertices, such that the element `degree[i]` indicates how many neighbors we can read starting from the memory location pointed by `neigh[i]`.

![](img/570d1241c963f2cc16893c13be889b10_535_0.png)

Fig. 17.4. The same undirected and unweighted graph of Figure 17.3 and its representation in terms of adjacency lists.

In total, this graph representation takes $2(N + M)$ memory locations. More precisely, a vector of length $N$ for the degrees, another of the same length for the pointers to the lists and $N$ vectors for the adjacency lists, occupying in total $2M$ memory locations, as for each edge we include two vertices in the adjacency lists. As we already mentioned, the adjacency matrix is typically less efficient to use compared to the adjacency lists.

This is why we generally advise to use the latter. In case of a weighted graph, the adjacency lists should also keep hold of the edge weights. To this purpose, we can simply transform each element of the adjacency lists into a struct containing both the vertex nearest neighbor as the corresponding edge weight.

### Hands on 17.1 - Adjacency lists

Write a program reading a graph from a file and creating the corresponding adjacency lists. The formatted file contains, on the first line, the number of vertices, and on the following lines, a couple of integer numbers per line corresponding to the vertices joined by an edge. Print the histogram of the vertices degrees.

![](img/570d1241c963f2cc16893c13be889b10_536_0.png)

### Hamiltonian cycles

In 1858, the Irish mathematician and physicist Sir William Rowan Hamilton (1805-1865) presented the following problem: given a dodecahedron, is it possible, starting from a given vertex and moving along its edges, to visit all vertices exactly once before returning to the starting vertex? In terms of the equivalent graph, the question is whether there exists a simple cycle passing through all vertices of the graph. In case of the dodecahedron the answer can be found by means of simply trying (a possible solution is included in the figure). For a generic graph it is much harder to answer this question. Only the first half of the seventies of the XX century, it was discovered that finding Hamiltonian cycles is an NP-complete problem, and thus, very difficult to solve in a worst case scenario.

![](img/570d1241c963f2cc16893c13be889b10_536_1.png)

![](img/570d1241c963f2cc16893c13be889b10_536_2.png)

## 17.3 Graph algorithms

Many interesting problems can be transformed into problems on graphs. For example, we already considered the traveling salesman problem, which consists in determining the minimum weight cycle passing through all the vertices of a weighted graph, and the Eulerian circuit problem, asking whether there exists a cycle containing all edges of a graph exactly once. Other examples are the so-called *Hamiltonian cycle* problem (see box) trying to find a simple cycle passing through all vertices, or the minimum-weight spanning tree, analyzed in Section 17.3.2.

The complexity of these problems is very different. The Eulerian circuit problem and the minimum-weight spanning tree problem belong to the P complexity class, while the traveling salesman problem and the Hamiltonian cycle problem belong to the NP-complete complexity class [Garey and Johnson (1979)]. In this chapter we prefer to deal with algorithms solving polynomial problems: this is why we discuss the minimum-weight spanning tree problem and the problem of listing the connected components of a graph.

For both problems we use the so-called *greedy solving strategy*. To solve a problem, an algorithm makes choices following a predefined strategy. Greedy search algorithms always choose the solution which at that moment seems the best one. The greedy algorithms are in general very fast and easy to program, as they use simple strategies. We strongly advise to use them in all the cases where it can be proven that these algorithms converge to the right solution, as is the case for the problems studied in Sections 17.3.1 and 17.3.2. Unfortunately, for more complex problems, the greedy strategies generally do not give good results. For example, solving the traveling salesman problem with a greedy strategy that moves the traveler to the nearest vertex which has not yet been visited, typically provides a path which is longer than the optimal one.

### 17.3.1 Searching a graph

To answer questions like «Does the graph contain any cycles?», «Is the graph connected?», or «How many connected components does the graph contain?» we need to be able to visit the graph without leaving any vertex or edge. We present two algorithms for this purpose. Starting from any vertex $v$, these algorithms visit the connected component to which $v$ belongs to in an exhaustive way. In case the number of visited vertices is less than the total number of vertices N, we need to make sure to restart the algorithm from one of the vertices that have not yet been visited.

The depth-first (DF) search visits the graph following the same strategy that is usually employed to cross a maze: the search goes on visiting new vertices as long as this is possible; when unvisited neighbors are no longer available, the search goes back and chooses a different, not yet visited, direction at the last encountered junction. In Figure 17.5 we show the result of a DF search, starting from the vertex D. The gray line indicates the tour made by the DF search algorithm to reach all the vertices of the graph. The number close to the vertices indicates at what time the algorithm passes by that vertex. We label the vertices with letters to avoid any confusion.

![](img/570d1241c963f2cc16893c13be889b10_538_0.png)

Fig. 17.5 A graph visited with the depth-first search algorithm. The numbers at the vertices indicate the order in which they are visited during the search. The highlighted edges are those the search algorithm travels along. On the right, we show the state of the stack during the first steps of the search. The gray vertex is the one the algorithm is working on.

The algorithm starts from D, lists its not yet visited neighbors (A and H) and selects one of them, for example A (here we adopt the rule of choosing the vertices in alphabetical order). It moves to A, again lists its not visited neighbors (B and E) and chooses B. It continues in this way, until it reaches K, where it gets blocked the first time: K does not have any not visited neighbors, because both F and G have already been visited by the algorithm. So, the algorithm goes back on its steps until it finds a neighbor, among those that have been listed so far, which still needs to be visited, such as the vertex E neighboring F. Moving towards E and analyzing the neighbors of E, it finds out A has already been visited, so it is not even listed, while H and J are included in the list. It continues along H and finally arrives at J. At this point, it might seem the algorithm has finished its task (from the figure it is obvious that all nodes have been visited). However, the algorithm filled a list of vertices to be potentially visited, and until this list

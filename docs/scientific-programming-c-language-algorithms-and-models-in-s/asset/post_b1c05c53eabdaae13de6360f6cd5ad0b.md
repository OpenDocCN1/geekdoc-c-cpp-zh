
## Graphs and graph algorithms

> “To find the way out of a labyrinth,” William recited, “there is only one means. At every new junction, never seen before, the path we have taken will be marked with three signs. [...]”
> “How do you know that? Are you an expert on labyrinths?”
> “No, I am citing an ancient text I once read.”
> “And by observing this rule you get out?”
> “Almost never, as far as I know. But we will try it, all the same. [...]”
> Umberto Eco, The name of the rose (1980).

The scientific approach to solve a problem requires in general to construct abstract representations of the problem, maintaining only the relevant characteristics. In case a system can be considered as a set of “objects” and links between these, a graph representation results to be particularly simple and useful. In the graph associated to the system the objects are represented as nodes and the links connecting them as edges between the nodes.

The world surrounding us is full of problems which can be represented as graphs. For example, to calculate the degree of family relationship between two persons, we can simply imagine a graph where the nodes are the people in question and their relatives and draw an edge between each parent-child couple. The minimum number of edges we need to cross to go from one person to another is equal to their degree of kinship. Another example consists in calculating the time to travel by car between two European cities. It is enough to draw a graph whose nodes are the European cities; an edge between two nodes is present if there exists a road connecting the corresponding cities in a direct way. In this case, in order to represent the problem, some more information is required: namely, the time needed to travel along each road, that can be written next to the edge representing it. In general, though, a node does not always correspond to a physical object, such as a person or a city. To represent a road map with a graph, the edges are streets and the nodes are their intersections. In what follows we will consider other examples of graphs.

In the first part of this chapter, we introduce graphs, define some of their fundamental properties and show how to manage them with a computer program. Next, we show several graph algorithms, such as those searching for the shortest path between two points, the graph connected components and its minimum spanning tree. In the last part of this chapter, we use these algorithms to study the percolation phenomenon, already introduced in Chapter 13 and here discussed in some more detail.

### 17.1 Graph definition and its main properties

A graph consists of a set of nodes or vertices and a set of edges connecting the vertices. Mathematically speaking, we write G = (V, E), where G is the graph, V is the set of vertices and E is the set of edges. In Figure 17.1 we show examples of graphs consisting of |V| = 9 vertices (the circles) and |E| = 7 edges (the lines connecting the circles). The symbols |V| and |E| indicate the cardinality of the set of vertices and edges, respectively, i.e., their number of elements. The set V and E of the two graphs of Figure 17.1 are:

```
V = {1, 2, 3, 4, 5, 6, 7, 8, 9},
E = ({1, 4}, {5, 8}, {6, 3}, {6, 5}, (7, 5), (8, 9), (9, 6)) . (17.1)
```

Each edge is represented by the couple of vertices it connects.

The difference between the two graphs of Figure 17.1 is that the one on the left is an undirected graph, while the one on the right is a directed graph. In the former one, an edge between the vertices X and Y can be written either like (X, Y) or, in a completely equivalent way, as (Y, X). Instead, in case of a directed graph, each edge has a certain direction: in the representation (X, Y) the vertex X is the start vertex and Y the end vertex. A famous example of an oriented graph is the World Wide Web (WWW) whose vertices are hypertextual pages and the edges are the so-called hyperlinks between these pages, which are obviously directed.

The set of all undirected graphs is a subset of the directed graphs as each undirected edge can be viewed as the union of two directed edges between the same vertices, but with opposite directions. Even though the class of directed graphs is more general than that of undirected graphs, we mainly deal with the latter kind in this chapter as they are enough for our purposes. In the following, to introduce some graph properties we refer to the undirected graph in Figure 17.1(a).

![](img/570d1241c963f2cc16893c13be889b10_529_0.png)

Fig. 17.1 Examples of graphs consisting of 9 vertices and 7 edges: (a) an undirected graph (b) a directed graph

Two vertices are said to be adjacent or neighbors (or nearest neighbors) if there exists an edge directly connecting them. In the example in the figure, the vertices 1 and 4 are adjacent, just like 5 and 6. Instead, the vertices 2 and 3 or 7 and 8 are not adjacent. The degree of a vertex is equal to the number of edges incident on that vertex. For example, for the graph in Figure 17.1(a), we have that c1 = 1, c2 = 0, c3 = 1, c4 = 1, c5 = 3, c6 = 3, c7 = 1, c8 = 2 and c9 = 2. The vertex 2 is an isolated vertex. In case of a directed graph, we possibly have to define two different degrees, one counting the edges leaving the vertex (out-degree), and another counting those arriving (in-degree).

A path from vertex X to a vertex Y is a sequence Z0, Z1, ..., Zn-1, Zn of vertices, such that Z0 = X, Zn = Y and each couple of successive vertices is connected, i.e., such that (Zi-1, Zi) ∈ E for i = 1, ..., n. For example, the vertex sequence 7-5-6-3 is a path, made of the edges (7, 5), (5, 6) and (6, 3). Not all vertex couples can be the ending point of a path. For example, there does not exist any path between the vertices 4 and 3. Vice versa, when it does exist, the path between two vertices may not be unique. Two other paths between 7 and 3 are the sequences 7-5-8-9-6-3 and 7-5-6-9-8-5-6-3. The first one is a simple path because none of its vertices is repeated throughout the sequence.

A graph is said to be connected if there exists a path between every couple of vertices belonging to the graph, i.e., if from each vertex we can reach every other vertex by moving along the edges of the graph. A disconnected graph can be decomposed in connected components (Section 13.3). Two vertices belong to the same connected component if there exists at least one path between them. The other way around, if such a path does not exist, the vertices belong to different connected components of the graph. The graph in Figure 17.1(a) consists of three connected components: a first one consists of the vertices 1 and 4, a second one is the isolated vertex 2 and finally a third one contains the six remaining vertices.

If the first and last vertex of a path coincide ($Z_0 = Z_n$), it is called a cycle. A cycle is simple if none of its vertices appear more than once in it. In the figure, the sequence 5-6-9-8-5 is a simple cycle. For each cycle, there exist several equivalent representations: for example, we can also write 5-8-9-6-5 or 8-5-6-9-8 to refer to the same cycle.

A connected and acyclic (not containing any cycles) undirected graph is said to be a tree. A set of trees is called a forest. The spanning tree of a graph $G$ is an acyclic subgraph $G' = (V, E')$, containing all the vertices of the graph $G$ and a subset of edges, $E' \subseteq E$, needed to connect all vertices. In case the graph $G$ has a unique connected component, its spanning tree is indeed a tree. If a graph consists of several connected components, the spanning tree is a forest because it consists of several trees, namely one for each connected component. In case $G$ is a forest, the spanning tree is $G$ itself. In Section 17.3 we consider some examples of spanning trees.

### Exercise 17.1 - Trees and forests

Calculate how many edges a tree of $N$ vertices contains. Suppose $N$ vertices form a forest of $A$ trees. How many edges does this forest have? How the forest change if we remove an edge from the forest? And what if we delete $k$ edges?

The execution times of the algorithms which are applied to a graph $G = (V, E)$ grow with the graph size and more in particular, with the number of its vertices $N = |V|$ and the number of its edges $M = |E|$. Often, algorithms performing the same task or solving the same problem take a time growing in a different way. For example, suppose we have two algorithms solving a given problem, and whose execution time grows in one case like $T_1 \propto N^3$ and in the other like $T_2 \propto M^2$. Which one is more

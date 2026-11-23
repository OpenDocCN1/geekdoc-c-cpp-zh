
Each **edge** is a tuple (u, v) where u, v ∈ V. There can be a third component weight to the tuple. **Weight** is cost to go from one vertex to another.

Edge in a graph can be directed or undirected. If the edges of graph are one way it is called **Directed graph** or **Digraph**. The graph whose edges are two ways are called **Undirected graph** or just graph.

A **Path** is a sequence of edges between two vertices. The length of a path is defined as the sum of the weight of all the edges in the path.

Two vertices u and v are **adjacent** if there is an edge whose endpoints are u and v.

In the below graph:

```
V = { V1, V2, V3, V4, V5, V6, V7, V8, V9 } ,
E = {
    (V1,V0,1),(V2,V1,2),(V3,V2,3),(V3,V4,4),(V5,V4,5),
    (V1,V5,6),(V2,V5,7),(V3,V5,8),(V4,V5,9)
}
```

![](img/d30fe075b79bcfb1f5ef7440f98517d8_461_0.png)

The **in-degree** of a vertex v, Denoted by indeg(v) is the number of incoming edges to the vertex v. The **out-degree** of a vertex v, Denoted by outdeg(v) is the number of outgoing edges of a vertex v. The **degree** of a vertex v, Denoted by deg(v) is the total number of edges whose one endpoint is v.

deg(v) = Indeg (v) + outdeg (v)

In the above graph
deg(V4)=3, indeg(V4)=2 and outdeg(V4)=1

A **Cycle** is a path that starts and ends at the same vertex and include at least one vertex.

An edge is a **Self-Loop** if its two endpoints coincide. This is a form of a cycle.

A vertex v is **Reachable** from vertex u or “u reaches v” if there is a path from
u to v. In an undirected graph if v is reachable from u then u is reachable
from v. However, in a directed graph it is possible that u reaches v but there
is no path from v to u.

A graph is **Connected** if for any two vertices there is a path between them.

A **Forest** is a graph without cycles.

A **Sub-Graph** of a graph G is a graph whose vertices and edges are a subset
of the vertices and edges of G.

A **Spanning Sub-Graph** of G is a graph that connects all the vertices of G.

A **Tree** is a acyclic connected graph.

A **Spanning tree** of a graph is a spanning sub-graph, which is also a tree that
means, a connected graph, which connects all the vertices of graph and that,
does not have a cycle.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_463_0.png)

## Graph

![](img/d30fe075b79bcfb1f5ef7440f98517d8_463_1.png)

## Spanning Tree

## Graph Representation

In this section, we introduce the data structure for representing a graph. In the below representations we maintain a collection to store edges and vertices of the graph.

## Adjacency Matrix

One of the ways to represent a graph is to use two-dimensional matrix. Each combination of row and column represent a vertex in the graph. The value stored at the location row v and column w is the edge from vertex v to vertex w. The nodes that are connected by an edge are called adjacent nodes. This matrix is used to store adjacent relation so it is called the Adjacency Matrix. In the below diagram, we have a graph and its Adjacency matrix.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_465_0.png)

In the above graph, each node has weight 1 so the adjacency matrix has just 1s or 0s. If the edges are of different weights that weight will be filled in the matrix.

Pros: Adjacency matrix implementation is simple. Adding/Removing an edge between two vertices is just O(1). Query if there is an edge between two vertices is also O(1)

Cons: It always consumes O(V^2) space, which is an inefficient way to store when a graph is a sparse.
Sparse Matrix: In a huge graph, each node is connected with fewer nodes. So most of the places in adjacency matrix are empty. Such matrix is called sparse matrix. In most of the real world problems adjacency matrix is not a good choice for store graph data.

## Adjacency List

A more space efficient way of storing graph is adjacency list. In adjacency list, we use pointers to a linked list node. Each pointer corresponds to vertices in a graph. Each pointer will then point to the vertices, which are connected to it and store this as a list.

In the below diagram node 2 is connected to 1, 3 and 4. Therefore, the pointer at location 2 is pointing to a list that contain 1, 3 and 4.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_466_0.png)

The adjacency list helps us to represent a sparse graph. An adjacency list representation also allows us to find all the vertices that are directly connected to any vertices by just one link list scan. In all our programs, we are going to use the adjacency list to store the graph.

Below is C code for adjacency list representation of an undirected graph:

```c
Example 13.1:
struct ListNode {
 int weight;
 int index;
 ListNode* next;
};
typedef ListNode* ListPtr;
typedef struct Graph_t{
ListPtr* dpHead;
int count;
} Graph;
typedef Graph* GraphPtr;
```

```c
void GraphInit(GraphPtr pgraph, int nodeCount)//one extra sentinel for ease
{
    ListPtr* dpHead = (ListPtr*)malloc((nodeCount) * sizeof(ListPtr));
    for(int i=0; i<=nodeCount; i++)
        dpHead[i] = NULL;
    pGraph->dpHead = dpHead;
    pGraph->count = nodeCount;
}
```

```c
int GraphInsert(GraphPtr G, int src, int dst, int weight)
{
    ListPtr temp = (ListPtr)malloc(sizeof(ListNode));
    temp->weight = weight;
    temp->index = dst;
    temp->next = G->dpHead[src];
    G->dpHead[src] = temp;
    return 1;
}
```

```c
void UndirectedGraphInsert(GraphPtr G, int src, int dst, int weight)
{
    GraphInsert( G, src, dst, weight);
    GraphInsert( G, dst, src, weight);
}
```

```c
void GraphPrint(GraphPtr G)
{
    int count = G->count, index;
    for (index = 0; index < count; index++)
    {
        ListPtr head = G->dpHead[index];
        printf("\n Adjacency list of index %d are [ ", index);
        while(head)
        {
            printf(" %d ", head->index);
            head = head->next;
        }
        printf(" ]\n");
    }
}
```

```c
int main()
{
    int nodeCount=8;
    Graph gph;
    GraphInit(&gph,nodeCount);
    UndirectedGraphInsert(&gph, 0,1,1);
    UndirectedGraphInsert(&gph, 0,2,1);
    UndirectedGraphInsert(&gph, 0,3,1);
    UndirectedGraphInsert(&gph, 1,4,1);
    UndirectedGraphInsert(&gph, 2,5,1);
    UndirectedGraphInsert(&gph, 3,6,1);
    UndirectedGraphInsert(&gph, 4,7,1);
    UndirectedGraphInsert(&gph, 5,7,1);
    UndirectedGraphInsert(&gph, 6,7,1);
    GraphPrint(&gph);
    return 0;
}
```

## Graph traversals

The Depth first search (DFS) and Breadth first search (BFS) are the two algorithms used to traverse a graph. These same algorithms can also be used to find some node in the graph, find if a node is reachable etc.

Traversal is the process of exploring a graph by examining all its edges and vertices.

A list of some of the problems that are solved using graph traversal are:

- 1. Determining a path from vertex u to vertex v, or report an error if there is no such path.
- 2. Given a starting vertex s, finding the minimum number of edges from vertex s to all the other vertices of the graph.
- 3. Testing of a graph G is connected.
- 4. Finding a spanning tree of a Graph.
- 5. Finding if there is some cycle in the graph.

## Depth First Traversal

The DFS algorithm we start from starting point and go into depth of graph until we reach a dead end and then move up to parent node (Backtrack). In DFS, we use stack to get the next vertex to start a search. Alternatively, we can use recursion (system stack) to do the same.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_470_0.png)

### Algorithm steps for DFS

- 1. Push the starting node in the stack.
- 2. Loop until the stack is empty.
- 3. Pop the node from the stack.inside loop call this node current.
- 4. Process the current node. //Print, etc.
- 5. Traverse all the child nodes of the current node and push them into stack.
- 6. Repeat steps 3 to 5 until the stack is empty.

### Stack based implementation of DFS

### Example 13.2:

```c
void DFSSStack(GraphPtr G)
{
    int count = G->count;
    int* visited = (int*)malloc((count)*sizeof(int));
    int curr;
    Stack stk;
}
```

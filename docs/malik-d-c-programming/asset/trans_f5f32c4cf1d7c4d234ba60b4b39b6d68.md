
图可以以图形方式表示。顶点绘制为圆形，圆内的标签表示顶点。在无向图中，边使用线条绘制。在有向图中，边使用箭头绘制。此外，在有向图中，图形有向边的尾部是起点，头部是终点。

### 示例 20-1

图 20-3 显示了一些无向图的示例。

![](img/aa84ba351d82a9d82a66bc1df372151c_1456_0.png)

图 20-3 各种无向图

### 示例 20-2

图 20-4 显示了一些有向图的示例。

![](img/aa84ba351d82a9d82a66bc1df372151c_1457_0.png)

图 20-4 各种有向图

对于图 20-4 中的图，我们有

V(G₁) = {1, 2, 3, 4, 5}          E(G₁) = {(1, 2), (1, 4), (2, 3), (2, 5), (4, 2), (4, 3), (4, 5)}
V(G₂) = {0, 1, 2, 3, 4, 5, 6, 7, 8}   E(G₂) = {(0, 1), (0, 3), (1, 2), (1, 5), (2, 0), (2, 7), (3, 4),
(3, 6), (4, 8), (5, 4), (6, 0), (8, 5), (8, 6)}

设 G 为无向图。设 u 和 v 为 G 中的两个顶点。如果存在从一个顶点到另一个顶点的边，则称 u 和 v 相邻；即，(u, v) ∈ E(G)。设 e = (u, v) 为 G 中的一条边。我们称边 e 关联于顶点 u 和 v。关联于单个顶点的边称为自环。如果两条边 e₁ 和 e₂ 关联于同一对顶点，则称 e₁ 和 e₂ 为平行边。如果图没有自环和平行边，则称为简单图。如果存在顶点序列 u₁, u₂, ..., uₙ，使得 u = u₁、v = uₙ，且对于所有 i = 1, 2, ..., n - 1，(uᵢ, uᵢ₊₁) 都是一条边，则称存在从 u 到 v 的路径。如果存在从 u 到 v 的路径，则称顶点 u 和 v 连通。简单路径是指除了可能的第一个和最后一个顶点外，所有顶点都互不相同的路径。G 中的环是指第一个和最后一个顶点相同的简单路径。如果从任一顶点到任何其他顶点都存在路径，则称 G 为连通图。连通顶点的极大子集称为 G 的连通分量。

设 G 为有向图，设 u 和 v 为 G 中的两个顶点。如果存在从 u 到 v 的边，即 (u, v) ∈ E(G)，则称 u 与 v 相邻，v 由 u 邻接。G 中路径和环的定义与无向图的类似。如果 G 中任意两个顶点都连通，则称 G 为强连通图。

考虑图 20-4 中的有向图。在 G1 中，1-4-2-5 是从顶点 1 到顶点 5 的路径。G1 中没有环。在 G2 中，0-3-4-8-5 是从顶点 0 到顶点 5 的路径；6-0-1-2-7 是从顶点 6 到顶点 7 的路径；0-1-2-0 是一个环；3-4-8-6-0-3 是一个环；0-1-5-4-8-6-0 是一个环。

## 图的表示

要编写处理和操作图的程序，必须将图存储——即表示——在计算机内存中。图可以用多种方式在计算机内存中表示。我们现在讨论两种常用方法：邻接矩阵和邻接表。

### 邻接矩阵

设 G 为具有 n 个顶点的图，其中 n > 0。设 V(G) = {v1, v2, ..., vn}。G 的邻接矩阵 AG 是一个二维 n × n 矩阵，如果存在从 vi 到 vj 的边，则 AG 的第 (i, j) 个元素为 1，否则为 0。即：

```
A_G(i,j) = \begin{cases} 1 & \text{if } (v_i, v_j) \in E(G) \\ 0 & \text{otherwise} \end{cases}
```

在无向图中，如果 (vi, vj) ∈ E(G)，则 (vj, vi) ∈ E(G)，因此 AG(i, j) = 1 = AG(j, i)。由此可见，无向图的邻接矩阵是对称的。

### 示例 20-3

考虑图 20-4 中的有向图。有向图 G1 和 G2 的邻接矩阵如下：

$A_{G_1} = \begin{bmatrix} 0 & 1 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 1 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 & 1 \\ 0 & 0 & 0 & 0 & 0 \end{bmatrix}$ and $A_{G_2} = \begin{bmatrix} 0 & 1 & 0 & 1 & 0 & 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 & 0 & 1 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 \end{bmatrix}$

### 邻接表

设 G 为具有 n 个顶点的图，其中 n > 0。设 V(G) = {v1, v2, ..., vn}。在邻接表表示中，对应于每个顶点 vi，存在一个链表，链表的每个节点包含顶点 v，使得 (vi, v) ∈ E(G)。由于有 n 个节点，我们使用一个大小为 n 的数组 A，使得 A[i] 是指向包含 vi 邻接顶点的链表第一个节点的引用变量。显然，每个节点有两个组件，即 vertex 和 link。组件 vertex 包含与顶点 i 邻接的顶点的索引。

### 示例 20-4

考虑图 20-4 中的有向图。图 20-5 显示了有向图 G1 和 G2 的邻接表。

![](img/aa84ba351d82a9d82a66bc1df372151c_1459_0.png)

图 20-5 图 20-4 中图的邻接表

## 图的操作

既然你知道如何在计算机内存中表示图，下一步显然是学习图的基本操作。图上常见的操作如下：

- 1. 创建图。即，使用特定的图表示将图存储在计算机内存中。
- 2. 清除图。此操作使图为空。
- 3. 确定图是否为空。
- 4. 遍历图。
- 5. 打印图。

在本章后面讨论特定应用或特定图时，我们将添加更多图的操作。

图在计算机内存中的表示取决于特定应用。为说明起见，我们使用图的邻接表（链表）表示。因此，对于每个顶点 v，与 v 邻接的顶点（在有向图中，也称为**直接后继**）存储在与 v 关联的链表中。

要管理链表中的数据，我们使用在第 16 章中讨论的类 unorderedLinkedList。

图顶点的标记取决于特定应用。如果你处理的是城市图，可以用城市名称标记顶点。但是，为了编写操作图的算法并简化算法，顶点必须有一定的顺序。即，我们必须指定第一个顶点、第二个顶点，等等。因此，为简单起见，在本章中，我们假设图的 n 个顶点编号为 0, 1, ..., n - 1。此外，由此可知，我们将设计用于实现图算法的类不会是模板。

## 图作为抽象数据类型

在本节中，我们描述实现图作为抽象数据类型（ADT）的类，并提供实现图操作的函数定义。

以下类将图定义为 ADT：

```
class graphType
{
public:
    bool isEmpty() const;
    //Function to determine whether the graph is empty.
    //Postcondition: Returns true if the graph is empty;
    //               otherwise, returns false.

    void createGraph();
    //Function to create a graph.
    //Postcondition: The graph is created using the
    //               adjacency list representation.

    void clearGraph();
    //Function to clear graph.
    //Postcondition: The memory occupied by each vertex
    //               is deallocated.

    void printGraph() const;
    //Function to print graph.
    //Postcondition: The graph is printed.

    void depthFirstTraversal();
    //Function to perform the depth first traversal of
    //the entire graph.
    //Postcondition: The vertices of the graph are printed
    //   using depth first traversal algorithm.

    void dftAtVertex(int vertex);
    //Function to perform the depth first traversal of
    //the graph at a node specified by the parameter vertex.
    //Postcondition: Starting at vertex, the vertices are
    //   printed using depth first traversal
    //   algorithm.

    void breadthFirstTraversal();
    //Function to perform the breadth first traversal of
    //the entire graph.
    //Postcondition: The vertices of the graph are printed
    //   using breadth first traversal algorithm.

    graphType(int size = 0);
    //Constructor
    //Postcondition: gSize = 0; maxSize = size;
    //   graph is an array of pointers to linked
    //   lists.

    ~graphType();
    //Destructor
    //The storage occupied by the vertices is deallocated.

protected:
    int maxSize; //maximum number of vertices
    int gSize; //current number of vertices
    unorderedLinkedList<int> *graph; //array to create
    //adjacency lists

private:
    void dft(int v, bool visited[]);
    //Function to perform the depth first traversal of
    //the graph at a node specified by the parameter vertex.
    //This function is used by the member functions
    //depthFirstTraversal and dftAtVertex.
    //Postcondition: Starting at vertex, the vertices are
    //   printed using depth first traversal
    //   algorithm.
};
```

将类 graphType 的 UML 类图留作练习。

接下来讨论类 graphType 的函数定义。

如果顶点数为零——即 gSize 为 0，则图为空。因此，函数 isEmpty 的定义是：

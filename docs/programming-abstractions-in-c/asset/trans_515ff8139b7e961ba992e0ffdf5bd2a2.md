
## 图 19-4 创建航空公司图的程序（续）

```
/* Function: initAirlineGraph
 * Usage: initAirlineGraph(airline);
 *
 * Initializes the airline graph to hold the flight data from Figure 19-2.
 * In a real application, the program would almost certainly read this
 * information from a data file.
 */
void initAirlineGraph(SimpleGraph & airline) {
   addNode(airline, "Atlanta");
   addNode(airline, "Boston");
   addNode(airline, "Chicago");
   addNode(airline, "Dallas");
   addNode(airline, "Denver");
   addNode(airline, "Los Angeles");
   addNode(airline, "New York");
   addNode(airline, "San Francisco");
   addNode(airline, "Seattle");
   addNode(airline, "Washington, D.C.");
   addFlight(airline, "Atlanta", "Chicago", 599);
   addFlight(airline, "Atlanta", "Dallas", 725);
   addFlight(airline, "Atlanta", "New York", 756);
   addFlight(airline, "Boston", "New York", 191);
   addFlight(airline, "Boston", "Seattle", 2489);
   addFlight(airline, "Chicago", "Denver", 907);
   addFlight(airline, "Chicago", "Los Angeles", 1701);
   addFlight(airline, "Dallas", "Los Angeles", 1240);
   addFlight(airline, "Dallas", "San Francisco", 1468);
   addFlight(airline, "Denver", "San Francisco", 954);
   addFlight(airline, "Portland", "San Francisco", 550);
   addFlight(airline, "Portland", "Seattle", 130);
}

/* Function: addFlight
 * Usage: addFlight(airline, c1, c2, miles);
 *
 * Adds an arc in each direction between the cities c1 and c2.
 */
void addFlight(SimpleGraph & airline, string c1, string c2, int miles) {
   Node *n1 = airline.nodeMap[c1];
   Node *n2 = airline.nodeMap[c2];
   addArc(airline, n1, n2, miles);
   addArc(airline, n2, n1, miles);
}
```

## 图 19-4 创建航空公司图的程序（续）

```
/*
 * Function: addNode
 * Usage: addNode(g, name);
 * -----------------------
 * Adds a new node with the specified name to the graph.
 */

void addNode(SimpleGraph & g, string name) {
  Node *node = new Node;
  node->name = name;
  g.nodes.add(node);
  g.nodeMap[name] = node;
}

/*
 * Function: addArc(g, n1, n2, cost);
 * ---------------------------------
 * Adds a directed arc to the graph connecting n1 to n2.
 */

void addArc(SimpleGraph & g, Node *n1, Node *n2, double cost) {
  Arc *arc = new Arc;
  arc->start = n1;
  arc->finish = n2;
  arc->cost = cost;
  g.arcs.add(arc);
  n1->arcs.add(arc);
}
```

这意味着 Node 和 Arc 指针按其默认顺序出现，该顺序由这些结构出现的内存地址定义。由于内存地址与城市名称无关，输出的字母顺序排列有些神秘。

这种看似奇怪的行为的原因是，大多数 C++ 运行时系统按请求出现的顺序分配堆内存。图 19-4 中的初始化代码按字母顺序创建城市和连接信息，这意味着第二个城市的节点出现在比第一个城市节点更高的内存地址处。因此，输出如此整齐有序仅仅是巧合，在所有平台上可能都不成立。如您将在第 19.5 节中看到，可以扩展图结构，使迭代保证按名称字母顺序处理节点。

## 19.4 图遍历

如前例所示，遍历图中的节点很容易，只要您愿意按集合抽象所强加的顺序处理节点即可。然而，许多图算法要求您按考虑连接关系的顺序处理节点。此类算法通常从某个节点开始，然后通过沿着弧从一个节点移动到另一个节点，对每个节点执行某些操作。该操作的确切性质取决于算法，但执行该操作（无论是什么）的过程称为**访问**该节点。通过沿着图的弧访问每个节点的过程称为**遍历**图。

在第 16 章中，您了解到树存在多种遍历策略，其中最重要的是前序、后序和中序遍历。与树一样，图也支持多种遍历策略。对于图，两种基本遍历算法是**深度优先搜索**和**广度优先搜索**，将在接下来的两个节中描述。

为了使算法的机制更易于理解，深度优先搜索和广度优先搜索的实现假设客户端已提供一个名为**访问**的函数，用于处理每个单独节点所需的任何处理。因此，遍历的目标是按照由连接关系决定的顺序，对每个节点调用一次（且仅一次）**访问**。由于图通常有多条不同路径通向同一节点，确保遍历算法不会多次访问同一节点需要额外的簿记工作来跟踪哪些节点已被访问。为此，接下来两个节中的实现定义了一个名为**已访问**的节点集，用于跟踪已处理的节点。

### 深度优先搜索

遍历图的深度优先策略与树的前序遍历类似，具有相同的递归结构。唯一的额外复杂性是图可能包含循环。因此，跟踪已访问的节点至关重要。从特定节点开始实现深度优先搜索的代码出现在图 19-5 中。

在此实现中，**depthFirstSearch** 是一个包装函数，其唯一目的是引入用于跟踪已处理节点的**已访问**集。函数**visitUsingDFS**访问当前节点，然后为从当前节点直接可访问的每个节点递归调用自身。

### 图 19-5 执行深度优先搜索的代码

```
/* Function: depthFirstSearch
 * Usage: depthFirstSearch(node);
 * ------------------------------
 * Initiates a depth-first search beginning at the specified node.
 */
void depthFirstSearch(Node *node) {
   Set<Node *> visited;
   visitUsingDFS(node, visited);
}

/* Function: visitUsingDFS
 * Usage: visitUsingDFS(node, visited);
 * ------------------------------------
 * Executes a depth-first search beginning at the specified node that
 * avoids revisiting any nodes in the visited set.
 */
void visitUsingDFS(Node *node, Set<Node *> & visited) {
   if (visited.contains(node)) return;
   visited.add(node);
   foreach (Arc *arc in node->arcs) {
      visitUsingDFS(arc->finish, visited);
   }
}
```

深度优先策略最容易通过在简单示例（例如章节开头介绍的航空公司图）中跟踪其操作来理解：

![](img/0b1a45d6f24e03accf8c3b950de16661_819_0.png)

在此图的渲染中，节点被绘制为空心圆，以指示它们尚未被访问。随着算法的进行，这些圆中的每一个都将被标记一个数字，记录该节点被处理的顺序。

假设您通过进行以下调用来启动深度优先搜索：

```
depthFirstSearch(airline.nodeMap["San Francisco"]);
```

对 depthFirstSearch 函数本身的调用会创建一个空的已访问集，然后将控制权交给递归函数 visitUsingDFS。第一次调用访问旧金山节点，如下图所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_820_0.png)

代码随后对 visitUsingDFS 进行多次递归调用，每次循环一次：

```
foreach (Arc *arc in node->arcs) {
    visitUsingDFS(arc->finish, visited);
}
```

这些调用发生的顺序取决于 foreach 遍历弧的顺序。假设 foreach 按字母顺序处理节点，循环的第一个周期会用达拉斯节点调用 visitUsingDFS，导致以下状态：

![](img/0b1a45d6f24e03accf8c3b950de16661_820_1.png)

鉴于代码的编写方式，程序在考虑离开旧金山节点的其他可能路线之前，必须完成涉及达拉斯节点的整个调用。因此，下一个要访问的节点是从达拉斯可到达的按字母顺序排在第一位的城市，即亚特兰大：

![](img/0b1a45d6f24e03accf8c3b950de16661_820_2.png)

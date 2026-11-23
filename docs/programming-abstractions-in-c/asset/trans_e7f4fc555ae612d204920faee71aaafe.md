

![](img/0b1a45d6f24e03accf8c3b950de16661_811_0.png)

在一个更简单的实现中，这使得更容易专注于高级操作，而不是对象表示的细节。其次，低级结构在实践中经常被使用，因为图出现的上下文变化很大，很难将这些应用程序装入一个通用框架。出于这个原因，将图抽象的相关部分添加到其他数据结构的底层实现中通常是有意义的。如果你这样做，代码可能会类似于本章后面介绍的基于结构的实现。

## 19.3 低级图抽象

本节的目标是为低级图包设计数据结构，其中层次结构的三个层级——整个图、单个节点以及连接这些节点的弧——都使用 C++ 结构类型表示。作为最终设计的初步尝试，本节介绍了一个基于结构的接口，定义了三个结构，如下：

- 一个名为 SimpleGraph 的结构类型，该名称特意选择，以将此类型与本章后面介绍的 Graph 类区分开来。与图的数学定义一样，SimpleGraph 包含两个集合：一个指定图中的节点，另一个指定弧。此外，由于此表述中的节点有名称，因此 SimpleGraph 结构包含一个映射很有用，该映射允许客户端将名称转换为相应的节点结构。

- 一个名为 `Node` 的结构类型，包含节点的名称和一个集合，指示哪些弧从该节点延伸到图中的其他节点。

- 一个名为 `Arc` 的结构类型，指定弧的端点，以及表示成本的数值。

对数据类型的这种非正式描述提供了编写必要定义所需的几乎所有信息，但设计过程中需要包含一个重要的注意事项。从概念上讲，`SimpleGraph` 结构不仅作为其节点集合的一部分“包含” `Node` 值，还作为弧集合中元素的组成部分包含 `Node` 值。同样，`Arc` 值出现在两个地方，因为 `SimpleGraph` 和 `Node` 结构都指定了一组弧。在每种情况下，当这些结构中不同部分出现的节点和弧引用抽象结构中的同一实体时，它们必须是相同的。例如，与 `Atlanta` 对应的 `Node` 必须是同一个 `Node`，无论它出现在顶级节点集合中还是内部弧中。它们不能简单地互为副本，因为在这种情况下，对一个副本的更改不会反映在其他副本中。

这一观察的关键含义是，用于表示图的集合和结构不能直接包含 `Node` 和 `Arc` 值。共享公共结构的需求意味着，对这些结构的所有内部引用都必须指定指向 `Node` 和 `Arc` 值的 _指针_。因此，`SimpleGraph` 结构中的集合必须使用 `Node *` 和 `Arc *` 作为其元素类型，而不是底层结构类型本身。`Node` 结构中的弧集合和 `Arc` 结构中的节点引用也是如此。图 19-3 显示了低级图接口的结构，该接口称为 `graphtypes.h`，以将其与第 19.5 节中出现的更复杂的图 `.h` 接口区分开来。

如图 19-3 所示，定义图结构的数据以集合形式存储，其元素为节点或弧。此外，这些集合使用第 15 章中的参数化 `Set` 类表示。这样做的一个优点是，数据结构与图的数学表述紧密对应，后者是用集合定义的。在 `set.h` 框架之上构建此接口在简化实现方面也具有显著优势。

当你用另一个抽象来定义一个抽象时——就像当前提议用集合来定义图一样——所产生的抽象被称为 _分层_。分层抽象有许多优点。首先，它们通常很容易实现，因为大部分工作可以交给现有的较低级接口。例如，用集合定义 `graphtypes.h` 接口

### 图 19.3 基于结构的图抽象

```
/*
 * File: graphtypes.h
 * * This file defines low-level data structures that represent graphs.
 */
#ifndef _graphtypes_h
#define _graphtypes_h
#include <string>
#include "map.h"
#include "set.h"
struct Node; /* Forward references to these two types so */
struct Arc; /* that the C++ compiler can recognize them. */
/*
 * Type: SimpleGraph
 * *
 * This type represents a graph and consists of a set of nodes, a set of
 * arcs, and a map that creates an association between names and nodes.
 */
struct SimpleGraph {
    Set<Node *> nodes;
    Set<Arc *> arcs;
    Map<std::string,Node *> nodeMap;
};
/*
 * Type: Node
 * *
 * This type represents an individual node and consists of the
 * name of the node and the set of arcs from this node.
 */
struct Node {
    std::string name;
    Set<Arc *> arcs;
};
/*
 * Type: Arc
 * *
 * This type represents an individual arc and consists of pointers
 * to the endpoints, along with the cost of traversing the arc.
 */
struct Arc {
    Node *start;
    Node *finish;
    double cost;
};
#endif
```

集合消除了为图定义单独迭代设施的必要性，因为集合已经支持迭代。因此，如果你想遍历图 g 中的节点，你只需要写

```
foreach (Node *node in g.nodes) {
    code to process an individual node
}
```

除了简化迭代过程之外，用集合定义图还使得可以应用并集和交集等更高级的集合操作。理论计算机科学家通常用这些操作来表述图算法，而将这些操作提供给客户端通常使这些算法更容易编码。

### 使用 graphtypes.h 接口

与本书中迄今看到的接口文件不同，graphtypes.h 文件——按当前状态——引入了三种结构类型，但没有类或方法。因此，它不需要实现，所以不需要 graphtypes.cpp 文件。接口不提供用于处理图、节点和弧的一组方法，这一事实迫使客户端定义自己的工具来创建所需的数据结构。例如，图 19-4 中的代码使用几个辅助函数来创建本章前面介绍的航空公司图，然后调用 printAdjacencyLists 函数遍历每个城市并显示一步之内可到达的城市名称，如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_814_0.png)

如果你仔细考虑示例运行中显示的输出，城市名称按字母顺序出现这一事实可能会让你感到惊讶。构建图的集合，至少在其数学形式中，是无序集合。Set 类允许客户端指定一个比较函数，该函数定义集合实现中使用的二叉搜索树的排序关系。然而，在此示例中，没有出现比较函数，这

### 图 19-4 创建航空公司图的程序

```
/*
 * File:   AirlineGraph.cpp
 *
 * This program initializes the graph for the airline example and then
 * prints the adjacency lists for each of the cities.
 */

#include <iostream>
#include <string>
#include "graphutils.h"
#include "set.h"
using namespace std;

/* Function prototypes */

void printAdjacencyLists(SimpleGraph & g);
void initAirlineGraph(SimpleGraph & airline);
void addFlight(SimpleGraph & airline, string c1, string c2, int miles);
void addNode(SimpleGraph & g, string name);
void addArc(SimpleGraph & g, Node *n1, Node *n2, double cost);

/* Main program */

int main() {
   SimpleGraph airline;
   initAirlineGraph(airline);
   printAdjacencyLists(airline);
   return 0;
}

/* Function: printAdjacencyLists
 * Usage: printAdjacencyLists(g);
 * ------------------------------
 * Prints out the adjacency list for each city in the graph.
 */

void printAdjacencyLists(SimpleGraph & g) {
   foreach (Node *node in g.nodes) {
      cout << node->name << " => ";
      bool first = true;
      foreach (Arc *arc in node->arcs) {
         if (!first) cout << ", ";
         cout << arc->finish->name;
         first = false;
      }
      cout << endl;
   }
}


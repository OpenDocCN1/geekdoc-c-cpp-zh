

graph.h 接口本身无法了解 City 和 Flight 子类的任何信息，因为这些属于单个客户端的领域。每当图方法返回一个 Node * 或 Arc * 时，应用程序都需要将该指针强制转换为 City * 或 Flight *，具体取决于情况。在程序中包含所有这些类型转换会引入如此多的复杂性，以至于掩盖了底层算法的优雅性。

## 采用中间策略

幸运的是，可以采用一种稍不那么激进的策略，既能利用面向对象设计的强大功能，又能保留低级结构化方法的简单性。传统的集合类使用模板参数来指定其元素类型。这种设计的基本思想是导出一个参数化的 Graph 类，让客户端为节点和弧选择结构类型。然而，这些结构类型不能任意选择，而必须遵守一些基本规则，以便它们能在图的上下文中正确运行。这些必需字段本质上是低级结构中出现的字段。因此，客户端选择用于表示节点的类型必须包含

- 一个名为 name 的公共字符串字段，用于指定节点的名称

- 一个名为 arcs 的公共字段，用于指定从该节点开始的弧集

客户端选择用于表示弧的类型必须包含

- 名为 start 和 finish 的公共字段，用于指示弧的端点

此外，这些结构类型中的每一个都必须使用客户端数据结构来定义其内部字段。因此，节点中包含的弧集的元素类型必须是指向客户端弧类型的指针。以完全相同的方式，弧结构中的两个节点指针必须声明为指向客户端节点类型的指针。

用于表示弧的结构通常包含一个 cost 字段，用于指示遍历该弧的成本，该成本可能指实际货币成本，也可能不指。对于某些应用程序，成本可能对应距离、旅行时间或危险程度。共同主题是，处理这些图的算法更偏好成本较低的弧。

一个简单的示例将有助于澄清这些规则。借鉴前一节的讨论，假设你的目标是定义一个航空公司图，其中节点对应城市，弧对应航班。用于表示城市节点（City）的类型必须包含城市名称和离开该城市的航班集，因为这些字段是 Graph 类所要求的。City 类型还可能包含其他信息，例如三字机场代码。用于表示航班（Flight）的类型必须包含名为 start 和 finish 的字段，它们分别是指向源城市和目的城市的 City 结构指针。该类型还可能包含航班成本和航班号。因此，这些结构类型的定义可能如下所示：

```
struct City {
    string name;
    Set<Flight *> arcs;
    string airportCode;
};
```

```
struct Flight {
    City *start;
    City *finish;
    double cost;
    int flightNumber;
};
```

然后，航空图本身将被声明为使用适当节点和弧类型特化的 Graph 模板类的实例，如下所示：

```
Graph<City, Flight> g;
```

包含模板参数意味着 Graph 类可以访问客户端使用的节点和弧类型，从而消除了对类型转换的需求。

此外，客户端可以通过定义包含类型参数的 Graph 子类来进一步简化结构。例如，如果你定义一个类

```
class AirlineGraph : public Graph<City,Flight>
```

然后你可以声明 AirlineGraph 类型的变量和参数，它们将继承类型信息。

图 19-7 显示了使用这种将 Graph 定义为模板类的中间策略的图包接口。相应的实现相当简单直接，留给读者作为练习。

## 图 19.7 参数化 Graph 类的接口

```
/*
 * File: graph.h
 *
 * This file is the interface for a flexible graph package that
 * exports a parameterized Graph class.
 */

#ifndef _graph_h
#define _graph_h

#include <string>
#include "set.h"
#include "map.h"

/*
 * Comparison functions: NodeCompare, ArcCompare
 *
 * These functions are the standard versions of the comparison
 * functions used for nodes and arcs, respectively.
 */

template <typename NodeType>
int NodeCompare(NodeType *n1, NodeType *n2);

template <typename NodeType, typename ArcType>
int ArcCompare(ArcType *a1, ArcType *a2);

/*
 * Class: Graph<NodeType,ArcType>
 *
 * This class represents a graph with the specified node and arc
 * types. The NodeType and ArcType parameters indicate the record
 * or object types used for nodes and arcs, respectively. These
 * types can contain any fields or methods required by the client,
 * but must contain the following public fields required by the
 * Graph package itself:
 *
 * The NodeType definition must include:
 *   - A string field called name
 *   - A Set<ArcType *> field called arcs
 *
 * The ArcType definition must include:
 *   - A NodeType * field called start
 *   - A NodeType * field called finish
 */

template <typename NodeType, typename ArcType>
class Graph {

public:
```

## 图 19-7 参数化 Graph 类的接口（续）

```
/* Constructor: Graph
 * Usage: Graph<NodeType, ArcType> g;
 * ---------------------------------
 * Creates an empty Graph object.
 */
Graph();

/* Destructor: ~Graph
 * Usage: (usually implicit)
 * ---------------------------------
 * Frees the internal storage allocated to represent the graph.
 */
~Graph();

/* Method: size
 * Usage: int size = g.size();
 * ---------------------------------
 * Returns the number of nodes in the graph.
 */
int size();

/* Method: isEmpty
 * Usage: if (g.isEmpty()) . . .
 * ---------------------------------
 * Returns true if the graph is empty.
 */
bool isEmpty();

/* Method: clear
 * Usage: g.clear();
 * ---------------------------------
 * Reinitializes the graph to be empty, freeing any heap storage.
 */
void clear();
```

## 图 19-7 参数化 Graph 类的接口（续）

```
/* Method: addNode
 * Usage: NodeType *node = g.addNode(name);
 *        NodeType *node = g.addNode(node);
 * ----------------------------------------------------------
 * Adds a node to the graph. The first version of this method
 * creates a new node of the appropriate type and initializes its
 * fields; the second assumes that the client has already created
 * the node and simply adds it to the graph. Both versions of this
 * method return a pointer to the node.
 */
NodeType *addNode(std::string name);
NodeType *addNode(NodeType *node);
```

```
/* Method: removeNode
 * Usage: g.removeNode(name);
 *        g.removeNode(node);
 * ----------------------------------------------------------
 * Removes a node from the graph, where the node can be specified
 * either by its name or as a pointer value. Removing a node also
 * removes all arcs that contain that node.
 */
void removeNode(std::string name);
void removeNode(NodeType *node);
```

```
/* Method: getNode
 * Usage: NodeType *node = g.getNode(name);
 * ----------------------------------------------------------
 * Looks up a node in the name table attached to the graph and
 * returns a pointer to that node. If no node with the specified
 * name exists, getNode signals an error.
 */
NodeType *getNode(std::string name);
```

```
/* Method: nodeExists
 * Usage: if (g.nodeExists(name)) . . .
 * ----------------------------------------------------------
 * Returns true if a node with the given name exists in the graph.
 */
bool nodeExists(std::string name);
```


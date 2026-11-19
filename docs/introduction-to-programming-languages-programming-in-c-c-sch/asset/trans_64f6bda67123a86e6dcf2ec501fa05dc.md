
如果我们使用目标 Hanoi(3) 调用该规则，将得到以下输出。检查步骤，我们可以看到，没有任何步骤移动了超过一个磁盘，也没有将较大的磁盘放在较小的磁盘上。

```
Move top from source to destination
Move top from source to center
Move top from destination to center
Move top from source to destination
Move top from center to source
Move top from center to destination
Move top from source to destination
```

## 5.4.5 图模型与处理

在开始在图上定义 Prolog 规则之前，我们先学习图的基础知识。图是一种数学模型和数据结构，广泛用于表示相关对象。图由一组节点和节点之间的一组边组成。如果为每条边定义了方向，则该图是一个 **有向图**；如果没有为任何边定义方向，则该图是一个 **无向图**。假设边的方向是街道的行驶方向，有向图允许沿边方向流动。无向图允许沿边的两个方向流动。从节点 N1 到节点 N2 的 **路径** 是连接 N1 到 N2 的一组边序列，例如，** (N1, X1), (X1, X2), (X2, X3), ..., (Xk, N2) **。我们还说，如果存在从 N1 到 N2 的路径，则节点 N1 与节点 N2 **连接**。

在本节中，我们在事实库中表示有向图，并定义递归规则来搜索图。我们使用一组边来表示图，其中每条边由附加到边上的两个节点组成。示例如下。

```
edge(a,b).
edge(a,c).
edge(b,d).
edge(c,d).
edge(c,f).
edge(d,e).
edge(f,g).
edge(g,h).
edge(i,j).
edge(j,k).
edge(k,i).
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_326_0.png)

现在，我们可以定义规则来搜索事实库，并检查给定的节点是否通过路径连接。请考虑以下连接规则的定义：

```
connected(Node1, Node2) :- edge(Node1, Node2).
connected(Node1, Node2) :- connected(Node1, X), connected(X, Node2).
```

这组规则是递归规则，其中第一条规则是停止条件，而第二条规则从两个较小问题的解构建出大小为 N 的问题的解。换句话说，它表示：如果节点 1 与节点 X 连接，且节点 X 与节点 N2 连接，则节点 1 与节点 N2 连接。但是，第二条规则中使用了两个递归调用，这会使搜索变得不必要地复杂。这两个递归规则不基于停止条件，可能导致无限循环。定义规则的更好方法是使用停止条件且仅使用一个递归调用：

```
connected(Node1, Node2) :- edge(Node1, Node2).
connected(Node1, Node2) :- edge(Node1, X), connected(X, Node2).
```

现在让我们考虑如何将有向图转换为无向图。由于无向图允许流在每条边的两个方向上流动，如果存在 edge(a, b)，我们可以简单地将镜像边 (b, a) 添加到事实库中。这种方法可行，但可能导致数据不一致问题，因为镜像边提供了冗余事实。更好的方法是定义一条规则来描述每条边都是双向的这一事实。考虑将以下镜像规则添加到图事实库中：

```
edge(X, Y) :- edge(Y, X).
```

这个简单的规则能将有向图转换为无向图吗？答案是否定的！仔细检查此规则，我们可以看到它是一个递归规则，因为规则的条件部分调用了其结论部分。一旦我们识别出该规则是递归规则，就知道它是不正确的，因为它不遵循设计递归规则的四步抽象方法。没有停止条件，因此该规则可能进入无限循环。例如，目标

```
?- edge(a, d)
```

会导致无限循环。当然，并非所有目标都会陷入无限循环。

为解决此问题，我们可以定义一个辅助规则：adjacent(X, Y) :- edge(X, Y); edge(Y, X)。然后，我们使用辅助规则来定义连接规则，而不遵循边的方向。

```
adjacent(X, Y) :- edge(X, Y); edge(Y, X).
connected(Node1, Node2) :- adjacent(Node1, X), connected(X, Node2).
```

## 5.4.6 地图表示与着色

地图着色是图论和人工智能的典型应用。为了使地图更易读，相邻区域（例如，州）必须用不同颜色标记。以美国地图为例，我们可以使用一组 Prolog 事实来定义各州及其标记的颜色。图 5.3 展示了美国西部八个州的一部分地图及其图模型。图中的每个节点代表一个州。如果两个州相邻（共享一段边界），则两个节点之间有一条无向边。在图的最右侧部分，图被三种不同颜色着色：橙色、黄色和红色。问题是，颜色是否正确应用，使得相邻州被标记为不同颜色？

![](img/2d62ff58ee858b9744f03ead2bbceaf2_328_0.png)

图 5.3. 地图、其图模型及着色。

如果图中只有七个州，通过桌面检查颜色可能足以回答这个问题。但是，在将所有州添加到图中后，问题就不再是小事了。为了一般性地解决问题，我们可以使用一组 Prolog 事实和规则：

```
edge(az, ca).    color(az, orange).
edge(az, nv).    color(ca, yellow).
edge(az, ut).    color(nv, red).
edge(ca, nv).    color(ut, yellow).
edge(ca, or).    color(or, orange).
edge(nv, ut).    color(id, yellow).
edge(nv, or).    color(wy, red).
edge(nv, id).    color(wa, red).
edge(ut, id).
edge(ut, wy).
edge(id, wy).
edge(id, wa).
edge(or, id).
edge(or, wa).
adjacent(X, Y) :- edge(X, Y); edge(Y, X).
miscolor(S1, S2, Color) :-
    adjacent(S1, S2), color(S1, Color), color(S2, Color).
```

事实 edge/2 和 color/2 非常直接。adjacent 规则与我们在前面的图示例中讨论的规则相同。miscolor/3 规则有三个条件，用于检查两个州是否相邻以及两个州是否具有相同的颜色。

现在，我们可以通过询问带有三个变量的问题来测试程序：miscolor(S1, S2, C)。该问题将生成以下输出：

```
C = yellow
S1 = ut
S2 = id ? ;
C = yellow
S1 = id
S2 = ut ? ;
no
```

从输出中我们可以看到，ut（犹他州）和 id（爱达荷州）相邻，但两者都被标记为黄色。检测到着色错误。要修复错误，我们可以为 ut 或 id 使用另一种颜色，例如绿色。修复错误并再次测试程序后，未检测到错误：

```
| ?- miscolor(S1, S2, C).
no
```

## 5.5 列表与列表操作

与我们在 Scheme 中讨论的类似，Prolog 使用对来定义列表。在 Scheme 中讨论的所有关于对和列表的概念、规则和操作都可以应用于 Prolog，只是语法不同。

### 5.5.1 对和列表的定义

对是 Prolog 中的一种结构化数据类型。对由一对括号中的两个项目组成，两个项目由垂直线分隔：[X | Y]。使用 BNF 表示法，Prolog 对定义为

```
<pair> ::= [<A>|<B>]
```

其中 A 和 B 都可以是变量、值或任何数据类型的项目。使用 Scheme 的术语，A 是 (car pair) 的值，B 是 (cdr pair) 的值。以下是几个对的示例：

```
[1 | 2]
[1 | [2 | 3]]
[1 | [2 | [3 | []]]]
[[2 | [8 | 7]] | [4 | 8]]
[12 | [2 | [8 | [4 | [3 | 7]]]]]
```

与 Scheme 列表类似，Prolog 列表可以通过对递归定义：

```
<list> ::= [] (empty list)
<list> ::= [<H> | <list>]
where
<H> is a variable, a value, or an item of any type;
```

根据定义，所有列表都是列表，只是空列表不是对。但是，有许多对不是列表。

Prolog 的执行（搜索）模型并不真正区分列表和对。定义在列表上的规则可以应用于对，即使对不是列表。但是，当对不是列表时，结果可能会令人惊讶。例如，成员规则可以应用于对：

```
?- member(1, [1 | [2 | 3]]). % It returns "true"
?- member(2, [1 | [2 | 3]]). % It returns "true"
?- member(3, [1 | [2 | 3]]). % It returns "false"
```

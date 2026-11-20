

## 队列
map_ [ ]
size_ 6
start_
cur_ [ ]
first_ [ ]
last_ [ ]
block_ [ ]
finish_
cur_ [ ]
first_ [ ]
last_ [ ]
block_ [ ]

## 映射
0
0
...
0

## 块
x0
x1

## 块
x2
x3
x4
x5

## 块
x6
x7

- 优点：
  - 元素永不改变其位置，因此指向元素的指针和引用是稳定的
- 缺点：
  - 虽然每个单独存放元素数据的块是连续的，但块之间不连续
  - 虽然元素因插入和删除而永不重定位，但迭代器可能会失效
- 某些 `std::deque` 实现中使用的类似数据结构

- 基于双向链表的队列实现
- 代码示例：

```
// queue node
template <class T> struct Node {
    Node* next_; // pointer to next entry in queue
    Node* prev_; // pointer to previous entry in queue
    T elem_; // element data
};

template <class T> class Queue {
    // ...
    Node<T>* first_; // first entry in queue
    Node<T>* last_; // last entry in queue
    std::size_t size_; // number of queued elements
};
```

- 入队操作使用链表的插入操作在列表末尾插入元素
- 出队操作使用链表的删除操作从列表头部删除元素
- front 操作提供对列表头部元素的访问

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1522_0.png)

## 基于节点的队列实现备注

- 优点：
  - 入队和出队操作可以在 O(1) 时间内完成
  - 稳定的元素引用
- 缺点：
  - 元素在内存中不是连续存储的

## 第 6.3.2 节

## 多路树和二叉树

## 树

- 树是非线性层次数据类型
- 树由零个或多个节点组成
- 除根节点外，每个节点都有父节点
- 每个节点有零个或多个子节点
- 不包含任何节点的树为空树
- 如果节点 n 是节点 q 的子节点，则称节点 q 为节点 n 的父节点
- 根节点：树中没有父节点的节点
- 如果节点 q 和节点 n 有相同的父节点，则称节点 q 为节点 n 的兄弟节点
- 如果每个节点的子节点具有线性顺序，则称该树为有序树

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1525_0.png)

- A 是根节点
- B 是 A 的子节点
- A 是 B 的父节点
- C 和 D 是 B 的兄弟节点

- 树中长度为 k 的路径是 k + 1 个节点 n0,n1,...,nk 的序列，其中 ni 是 ni+1 的父节点
- 如果节点 q 在从根节点到 n 的路径上，则称节点 q 为节点 n 的祖先
- 如果节点 q 在从 n 到叶子节点的路径上，则称节点 q 是节点 n 的后代
- 每个节点既是自身的祖先，也是自身的后代
- 如果节点 q 是 n 的祖先且与 n 不同，则称节点 q 为 n 的真祖先
- 如果节点 q 是 n 的后代且与 n 不同，则称节点 q 是 n 的真后代

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1526_0.png)

- A, B, F 是长度为 2 的路径
- A 和 B 是 E 的真祖先
- E 和 F 是 B 的真后代
- B 是自身的祖先和后代

## 树术语（续 1）

- 以节点 n 为根的子树是由 n 及其所有后代组成的树（例如，根的子树是整棵树）
- 节点的度是其子节点的数量
- 树的度是树中所有节点的最大度
- 内部节点是至少有一个子节点的节点
- 外部节点（也称为叶子节点）是没有任何子节点的节点

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1527_0.png)

- 由节点 B、E 和 F 组成的树是与节点 B 关联的子树
- 节点 B 的度是 2
- 树的度是 3
- A、B 和 D 是内部节点
- C、E、F、G 和 H 是叶子节点

## 树术语（续 2）

- 节点的深度（也称为层级）是从根到节点的路径长度（或等价地，节点的真祖先数量）（例如，根节点的深度为零）

- 树的第 d 层是树中深度为 d 的所有节点

- 节点的高度是从节点到任意叶子节点的最长路径长度（例如，叶子节点的高度为零）

- 树的高度是树中所有节点的最大高度（即根节点的高度），如果树非空；否则定义为 – 1

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1528_0.png)

- 节点 C 和 E 的深度分别为 1 和 2
- 节点 B、C 和 D 在第 1 层
- 节点 D 的高度是 1
- 树的高度是 2

- 节点 n 的权重是 n 所拥有的后代叶子节点的数量

- 树的权重是树中叶子节点的数量（即根节点的权重）

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1529_0.png)

- 节点 B 和 C 的权重分别为 2 和 0

- 树的权重是 5

## 树遍历

- 前序遍历：在访问其后代之前访问节点（即，先父后子）
- 后序遍历：在访问其后代之后访问节点（即，先子后父）
- 前序遍历可用于，例如，打印分层文档，其中节点对应文档中的章节
- 后序遍历可用于，例如，计算目录及其子目录中文件占用的空间

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1530_0.png)

- 前序遍历访问节点的顺序为：A, B, E, F, C, D, G, H
- 后序遍历访问节点的顺序为：E, F, B, C, G, H, D, A

## 树的应用

- 在分层文件系统中表示目录树
  - 每个内部节点对应目录
  - 每个叶子节点对应文件（或空目录）

- 表示算术表达式
  - 每个内部节点对应运算符
  - 每个叶子节点对应操作数

- 表示决策过程
  - 每个内部节点对应具有是/否答案的问题
  - 每个叶子节点对应决策过程的最终结果

- 在集合中搜索元素
  - 节点对应集合中的元素
  - 节点根据元素键定位在树中

- 树 ADT 提供了树数据类型的抽象

- 树 ADT 提供的操作包括：

- clear：从树中删除所有节点

- size：获取树中节点的数量

- is empty：测试树是否为空（即，不包含任何节点）

- root：获取树的根节点

- parent：获取节点的父节点（该节点不是根节点）

- children：获取节点的子节点

- is internal：测试节点是否为内部节点

- is external：测试节点是否为外部节点

- is root：测试节点是否为根节点

- replace：替换节点中的元素

- 可能提供用于遍历树的迭代器 ADT

- 通常，树 ADT 本身并不特别有用

- 相反，树 ADT 通常用于构建其他更特定于任务的 ADT（例如，集合 ADT、多重集 ADT 等）

- 基于节点的树实现
- 每个节点都有指向第一个子节点和下一个兄弟节点的指针
- 后续子节点可以通过从第一个子节点沿着兄弟指针访问
- 允许节点数据结构的大小保持常量（即，与最大子节点数量无关）
- 代码示例：

```
template <class T> struct Node {
    Node* parent_; // pointer to parent
    Node* child_; // pointer to first child
    Node *sibling_; // pointer to next sibling
    T elem_;
};

template <class T> class Tree {
    // ...
    Node<T>* root_; // pointer to root node
    std::size_t size_; // number of nodes in tree
};
```

**树**
root_ [ ]
size_ 6

**节点**
parent_ 0
child_
sibling_ 0
elem_

**节点**
parent_ [ ]
child_ 0
sibling_ [ ]
elem_ [ ]

**节点**
parent_ [ ]
child_
sibling_ [ ]
elem_ [ ]

**节点**
parent_ [ ]
child_ 0
sibling_ 0
elem_ [ ]

**节点**
parent_ [ ]
child_ 0
sibling_ [ ]
elem_ [ ]

**节点**
parent_ [ ]
child_ 0
sibling_ 0
elem_ [ ]


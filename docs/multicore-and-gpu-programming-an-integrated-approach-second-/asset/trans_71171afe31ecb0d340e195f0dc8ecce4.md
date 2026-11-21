

![](img/3bb2d26f75394d1c5a3c31f11b290faf_751_0.png)

它们是执行taskgroup指令的结构化块的线程的子项或后代。

taskgroup指令的末尾隐含了一个屏障，针对在关联并行区域内以任何方式生成的所有任务。

taskgroup指令扩展了我们在parallel for和taskloop中见过的reduction子句的概念，通过task_reduction和in_reduction这对子句实现：

- task_reduction( reduction_identifier: list_of_variables ): 可与taskgroup指令一起使用，用于声明参与该组的任务对列出的变量进行操作。任务组终止后，列出的变量将包含归约操作的值。
- in_reduction( reduction_identifier: list_of_variables ): 可与taskloop或task指令一起使用，用于声明相应的任务参与列出的变量的归约。带有in_reduction子句的任务必须属于带有task_reduction子句的taskgroup。

为了展示上述所有内容，让我们来考虑k叉树的遍历。k叉树是指其节点最多拥有k个子节点的树。二叉树是k叉树在k=2时的特例。一棵4叉树的示例如图8.8所示。

k叉树的一个节点可以用以下结构表示：

### 列表8.24：k叉树节点的结构模板。

```
// File : k-ary.cpp

template < typename T > struct Node
{
  T data;
  int parent;
  vector < int >children;
};
```

该结构包含一个用于存储节点关联数据的字段，以及一个指向父节点的“指针”和一个指向其子节点的“指针”向量。由于使用数组来保存树节点（参见列表8.25中的第25行），这些“指针”实际上是相应Node结构体实例的索引。

k叉树可以基于此Node结构构建，如下所示：

### 列表8.25：k叉树的类模板。

```cpp
// File : k-ary.cpp
static int __count;
//======================================================
// Node 0 is supposed to be the root
template <typename T > class KTree
{
public:
    KTree (int n);
    void setData (int i, T d);
    void addEdge (int a, int b);
    void preOrder ();
    int filterCount (bool pred (T));
private:
    int N;
    void preOrder_aux (int);
    void filterCount_aux (int, bool pred (T));
    unique_ptr < Node < T > [] > nodes;
};
//======================================================
template < typename T > KTree < T >::KTree (int n)
{
    nodes = make_unique < Node < T > [] > (n);
    nodes[0].parent = -1;
    N = n;
}
//======================================================
template < typename T > void KTree < T >::setData (int i, T d)
{
    nodes[i].data = d;
}
//======================================================
template < typename T > void KTree < T >::addEdge (int a, int b)
{
    nodes[a].children.push_back (b);
    nodes[b].parent = a;
}
//======================================================
template < typename T > void KTree < T >::preOrder ()
{
#pragma omp parallel
{
#pragma omp single
{
#pragma omp taskgroup
preOrder_aux (0);
}
}
}

//--------------------------------------------------------------
template < typename T > void KTree < T >::preOrder_aux (int n)
{
cout << nodes[n].data << endl;
#pragma omp taskloop grainsize(1)
for (int i = 0; i < nodes[n].children.size (); i++)
preOrder_aux (nodes[n].children[i]);
}

//--------------------------------------------------------------
template < typename T > int KTree < T >::filterCount (bool pred (T))
{
__count = 0;

#pragma omp parallel
{
#pragma omp single
{
#pragma omp taskgroup task_reduction(+:__count)
filterCount_aux (0, pred);
}
}
return __count;
}

//--------------------------------------------------------------
template < typename T > void KTree < T >::filterCount_aux (int n,
bool pred (T))
{
__count += pred (nodes[n].data);
#pragma omp taskloop grainsize(1) in_reduction(+:__count)
for (int i = 0; i < nodes[n].children.size (); i++)
filterCount_aux (nodes[n].children[i], pred);
}

//==============================================================
// Expecting the first line to contain the number of nodes and the
// number of edges E
// E lines follow, each having the ID of the parent and the ID of
// the child. IDs start from 0
unique_ptr < KTree < int > > readTree (const char *fname)
{
ifstream fin (fname);
int N, E, a, b;
fin >> N >> E;
unique_ptr < KTree < int > > tree = make_unique < KTree < int > >(N);
for (int i = 0; i < N; i++)
tree->setData (i, i);
while (EOF)
{
fin >> a >> b;
tree->addEdge (a, b);
}
fin.close ();
return move (tree);
}
////////////////////////////////////////////////////////////////
bool pred (int n)
{
return n % 2 == 0;
}
////////////////////////////////////////////////////////////////
int main (int argc, char **argv)
{
auto tree = readTree (argv[1]);
tree->preOrder ();
cout << " Count " << tree->filterCount (pred) << endl;
...
}
```

KTree类模板基于一个固定大小的Node结构体数组（在第25行定义），该数组在构建树时分配（第31行），因此第29行的构造函数需要一个指定树中节点数量的参数。动态增长的树也可以通过一些额外努力来实现（例如，使用Node实例的向量），但值得注意的是，我们可以在不修改preOrder方法逻辑的情况下做到这一点，该方法旨在以先序方式打印树的内容。对nodes字段使用智能指针简化了内存管理。

nodes数组中的第一个节点作为树的根节点。addEdge和setData方法分别用于通过建立节点之间的连接以及用关联信息填充节点来构建树。1 从第98行开始的readTree函数用于从文件读取k叉树，并向调用者返回一个指向KTree实例的唯一指针。预期的简单文件格式示例如图8.8所示。为了我们示例的目的，我们仅用节点在nodes数组中的位置来填充Node实例（第104–105行）。

先序遍历通过两个方法完成：

[1] KTree实例可以并行遍历，但并非设计为并行操作。相关技术在第4章中介绍。

- 1. preOrder在第50行定义，充当前端。它用于设置并行区域（第52行）并为将处理树节点的任务创建taskgroup（第55行）。第54行的single指令至关重要，否则团队中的所有线程都将执行第56行。
- 2. preOrder_aux充当后端方法，在使用taskloop指令遍历子节点之前打印父节点的数据（第63行）。第64行指令生成的所有任务都属于在第55行启动的taskgroup。

一种筛选操作，即计算满足谓词函数的节点数，可以以类似的方式实现，如在filterCount和filterCount_aux方法中所见（第70–93行）。filterCount和filterCount_aux期望一个谓词函数指针作为参数。在列表8.25中，我们只是检查Node的data字段中存储的数字是否为偶数（参见第116行的函数pred）。

相对于先序方法的主要补充是在第78行和第90行分别使用task_reduction和in_reduction子句，这些子句标识将使用加法运算符来归约__count变量的每个任务私有副本。12 task_reduction子句专用于taskgroup指令，而in_reduction子句用于组内生成的各个任务。

第64行和第90行的grainsize()子句强制每个节点使用一个任务。对于大型树，这可能会失控。一个可能的解决方案是利用遍历深度作为创建新任务的决定因素。

如果假设我们有P个CPU核心且树是完美的，即所有内部节点都有k个子节点，那么当遍历达到深度d时，生成的任务数量将等于

```
0 + k + k^2 + k^3 + ... + k^d = (k^d + ... + k + k^0) - 1 = \frac{k^{d+1} - 1}{k - 1} - 1. (8.6)
```

左侧表达式的第一项为零，因为根节点没有生成新任务。

如果我们希望生成的任务最多为2 · P，则应满足以下条件：

```
\frac{k^{d+1} - 1}{k - 1} \le 2 \cdot P \Rightarrow
k^{d+1} \le (2 \cdot P + 1) \cdot (k - 1) + 1 \Rightarrow
d \le \frac{\log((2 \cdot (P + 1)) \cdot (k - 1) + 1)}{\log(k)} - 1. (8.7)
```

12 陷阱：使用全局变量作为__count可能看起来很奇怪，因为本可以使用类私有数据成员。不幸的是，在本书测试中，直到GCC 10.1编译器，方法模板内的task指令中的reduction子句导致了内部编译器错误。


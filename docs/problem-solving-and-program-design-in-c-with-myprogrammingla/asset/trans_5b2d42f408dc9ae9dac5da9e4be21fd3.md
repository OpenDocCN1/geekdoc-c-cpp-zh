

### 图 13.39 二叉树查找 42

![](img/944e01ebbdc28f505e9d5f582696b394_772_0.png)

![](img/944e01ebbdc28f505e9d5f582696b394_772_1.png)

![](img/944e01ebbdc28f505e9d5f582696b394_772_2.png)

![](img/944e01ebbdc28f505e9d5f582696b394_772_3.png)

该树，因此我们不会插入该项。（不允许重复键。）如果不成功，搜索将在该项的父节点处终止。如果该项的键小于其父节点的键，我们将新节点作为父节点的左子树附加，并将该项插入此节点。如果该项的键大于其父节点的键，我们将新节点作为父节点的右子树附加，并将该项插入此节点。以下递归算法维护二叉搜索树属性；前两种情况是简单情况。

### 二叉搜索树插入算法

- 1. 如果树为空
- 2. 将新项插入树的根节点。
   否则如果根的键与新项的键匹配
- 3. 跳过插入—重复键。
   否则如果新项的键小于根的键
- 4. 将新项插入根的左子树。
   否则
- 5. 将新项插入根的右子树。

图 13.40 从键列表构建一棵树：40、20、10、50、65、45、30。插入每个键时所遵循的搜索路径以颜色显示。

最后插入的节点（右下角图表）包含键 30，并插入在节点 20 的右子树中。让我们追踪一下这是如何发生的。目标键 30 小于 40，因此我们将 30 插入节点 40 的左子树；该树的根为 20。目标键 30 大于 20，因此我们将 30 插入节点 20 的右子树，这是一棵空树。因为节点 20 没有右子树，我们分配一个新节点并将目标 30 插入其中；新节点成为节点 20 右子树的根。

请注意，如果我们更改插入键的顺序，将会得到一棵非常不同的树。例如，如果我们按递增顺序插入键（10、20、30、...），每个新键都将插入前一个键的右子树中，所有左指针都将为 NULL。生成的树将类似于链表。

### 图 13.40 构建二叉搜索树

![](img/944e01ebbdc28f505e9d5f582696b394_773_0.png)

在图 13.41 中，我们展示了二叉树插入算法的一个实现。main 函数反复扫描整数并调用 tree_insert 将它们插入二叉搜索树。在此实现中，我们定义了一个宏，它形式化了动态分配节点的标准模式。如果我们正在分配类型为 node_t 的节点，我们总是将指针强制转换为类型 node_t *。使用宏

```
#define TYPED_ALLOC(type) (type *)malloc(sizeof (type))
```

我们可以通过简单地编写：

```
nodep = TYPED_ALLOC(node_t);
```

来给 nodep 赋予所需的值。main 函数在每次插入后通过调用 tree_inorder 函数显示生成的有序列表。接下来，我们研究一个可能成为该显示函数基础的算法。

### 图 13.41 创建二叉搜索树

```
/*
 * Create and display a binary search tree of integer keys.
 */
#include <stdio.h>
#include <stdlib.h>

#define TYPED_ALLOC(type) (type *)malloc(sizeof (type))

typedef struct tree_node_s {
   int key;
   struct tree_node_s *leftp, *rightp;
} tree_node_t;

tree_node_t *tree_insert(tree_node_t *rootp, int new_key);
void tree_inorder(tree_node_t *rootp);

int
main(void)
{
   tree_node_t *bs_tree; /* binary search tree */
   int data_key; /* input - keys for tree */
   int status; /* status of input operation */

   bs_tree = NULL; /* Initially, tree is empty */
```

### 图 13.41（续）

```
/* As long as valid data remains, scan and insert keys,
displaying tree after each insertion. */
for (status = scanf("%d", &data_key);
status == 1;
status = scanf("%d", &data_key)) {
bs_tree = tree_insert(bs_tree, data_key);
printf("Tree after insertion of %d:\\n", data_key);
tree_inorder(bs_tree);
}

if (status == 0) {
printf("Invalid data >>%c\\n", getchar());
} else {
printf("Final binary search tree:\\n");
tree_inorder(bs_tree);
}

return (0);
}

/*
* Insert a new key in a binary search tree. If key is a duplicate,
* there is no insertion.
* Pre: rootp points to the root node of a binary search tree
* Post: Tree returned includes new key and retains binary
* search tree properties.
*/
tree_node_t *
tree_insert(tree_node_t *rootp, /* input/output – root node of
binary search tree */
int new_key) /* input – key to insert */
{
if (rootp == NULL) { /* Simple Case 1 – Empty tree */
rootp = TYPED_ALLOC(tree_node_t);
rootp->key = new_key;
rootp->leftp = NULL;
rootp->rightp = NULL;
} else if (new_key == rootp->key) { /* Simple Case 2 */
/* duplicate key – no insertion */
} else if (new_key < rootp->key) { /* Insert in */
rootp->leftp = tree_insert /* left subtree */ /*(continued)*/
(rootp->leftp, new_key);
} else {
/* Insert in right subtree */
rootp->rightp = tree_insert(rootp->rightp,
new_key);
}
return (rootp);
}
```

### 显示二叉搜索树

要以键值顺序列出二叉搜索树的内容，请使用下一个递归算法。

### 显示二叉搜索树的算法

- 1. 如果树不为空
- 2. 显示左子树。
- 3. 显示根项。
- 4. 显示右子树。

对于每个节点，其左子树中的键在根键之前显示；其右子树中的键在根键之后显示。因为根键值位于其左子树和右子树的键值之间，该算法按键值顺序显示项，如所期望的那样。因为节点的数据组件按顺序显示，该算法也称为 **中序遍历**。

中序遍历按键值顺序显示二叉搜索树中的项

表 13.3 跟踪了遍历算法为图 13.40 中最后一棵树生成的调用序列。完成所示最后一步——“显示节点 40 的右子树。”——的调用序列留作本节末尾的练习。迄今为止的跟踪按 10、20、30、40 的序列显示项键。

### 表 13.3 树显示算法跟踪

| 跟踪 |
| :--- |
| 显示节点 40 的左子树。 |
| 显示节点 20 的左子树。 |
| 显示节点 10 的左子树。 |
| 树为空—从显示节点 10 的左子树返回。 |
| 显示键为 10 的项。 |
| 显示节点 10 的右子树。 |
| 树为空—从显示节点 10 的右子树返回。 |
| 从显示节点 20 的左子树返回。 |
| 显示键为 20 的项。 |
| 显示节点 20 的右子树。 |
| 显示节点 30 的左子树。 |
| 树为空—从显示节点 30 的左子树返回。 |
| 显示键为 30 的项。 |
| 显示节点 30 的右子树。 |
| 树为空—从显示节点 30 的右子树返回。 |
| 从显示节点 20 的右子树返回。 |
| 从显示节点 40 的左子树返回。 |
| 显示键为 40 的项。 |
| 显示节点 40 的右子树。 |

## C 焦点 VIVO 320

### 从您的 PC 进行视频会议

视频会议，曾经是未来电影的一个特征，如今已成为计算机行业增长最快的领域之一。C 语言在使视频会议成为一种负担得起且备受追捧的技术方面发挥了重要作用。

1992 年，Staffan Ericsson 博士意识到，可以在高性能个人计算机（如 Intel Pentium 或 Motorola PowerPC）中传输视频会议所需的全动态视频、音频和通信处理。这一认识促使他创立了 Vivo Software, Inc.，这是一家生产基于标准的软件的公司，允许个人计算机充当视觉通信工具。

当 Ericsson、Brend Giriod 博士和 Oliver Jones 开始解决实现问题时，视频会议项目才从概念阶段进入设计阶段。购买一台基于 486 的笔记本电脑和一份高效的 Watcom 32 位 C 编译器副本后，Ericsson 和 Giriod 在大约一个月内编写了视频压缩和解压缩软件的原型。

借鉴他们在信号处理方面的经验，他们将 C 语言用作高级汇编语言，使编译器生成巧妙的机器指令序列以高效地进行计算。几个月内，设计团队包括 Mary Deshon、Ted Mina、Joseph Kluck、John Bruder、Gerry Hall、David Markun、Ericsson 和 Jones。

团队预见到几个方面的困难。首先，他们知道视频会议协议需要硬实时性能，而当时的普通 PC 很难提供这种性能。其次，他们知道视频压缩将消耗他们能投入的所有计算能力；他们将不得不以极高的效率实现系统的这一部分。第三，他们知道这个极其苛刻的软件包必须非常用户友好。

为了处理对硬实时性能的需求，团队希望为 Windows 环境设计一个虚拟设备驱动程序。这个虚拟设备驱动程序需要包含处理视频会议系统通信方面的软件。在 Markun 的帮助下，团队决定使用 C 语言实现驱动程序。因为它是


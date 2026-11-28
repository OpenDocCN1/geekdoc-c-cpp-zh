

This page intentionally left blank

| 19.1 二叉树的定义与应用 | 19.3 二叉搜索树的模板注意事项 |
| --- | --- |
| 19.2 二叉搜索树操作 | 19.4 将所有内容整合在一起：家谱树 |

## 19.1 二叉树的定义与应用

**概念：** 二叉树与链表不同，链表中的节点最多只有一个后继节点，而二叉树中的节点可以有最多两个后继节点。

二叉树是一组节点的集合，其中每个节点都与最多两个后继节点相关联，分别称为左子节点和右子节点。二叉树中的每个节点不一定都有两个子节点；一个或两个子节点可能被省略。二叉树中没有子节点的节点称为叶子节点。

有子节点的节点被称为其子节点的父节点。要使非空节点集合符合二叉树的定义，每个节点最多只能有一个父节点，并且必须恰好有一个没有父节点的节点。这个没有父节点的节点称为二叉树的根节点。空节点集合被视为构成一棵空二叉树。

链表与二叉树之间存在一些相似之处。二叉树的根节点对应于列表的头节点，二叉树节点的子节点对应于列表中的后继节点，二叉树节点的父节点对应于列表中节点的前驱节点。当然，空列表的对应物是空二叉树。

### 二叉树的实现

二叉树用于在其节点中存储值。因此，二叉树中的一个节点将是一个结构或类对象，它包含一个用于存储值的成员，以及两个指向该节点左子节点和右子节点的成员：

```
struct TreeNode
{
    int value;
    TreeNode *left;
    TreeNode *right;
};
```

二叉树本身由指向树根节点的指针表示。图 19-1 展示了一个示例二叉树，未显示节点中存储的值。如果节点不拥有相应的子节点，则该节点中的左指针或右指针设置为 NULL。

### 图 19-1

![](img/9245f44394d422ccff065269d9e9978e_1136_0.png)

二叉树之所以被称为树，是因为它们看起来像一棵倒置的树。任何非空树都可以分为其根节点、左子树和右子树。直观地说，子树是树的一个完整分支，从某个特定节点向下延伸。图 19-2 显示了图 19-1 中二叉树的左子树。

### 二叉树的应用

在结构中存储大量信息时，搜索任何线性数据结构（例如数组或标准链表）都很慢。这是因为线性数据结构的顺序特性。二叉树及其推广是搜索大量信息的优秀数据结构。它们通常用于数据库应用程序中，以组织索引数据库记录的键值。当用于促进

### 图 19-2

![](img/9245f44394d422ccff065269d9e9978e_1137_0.png)

搜索时，二叉树称为二叉搜索树。二叉搜索树是本章的主要重点。

信息以一种方式存储在二叉搜索树中，这使得在树中搜索信息变得简单。例如，请查看图 19-3。

### 图 19-3

![](img/9245f44394d422ccff065269d9e9978e_1137_1.png)

该图描绘了一棵二叉搜索树，其中每个节点存储一个字母。请注意，根节点存储字母 M。根节点的左子节点存储字母 F，右子节点存储字母 R。值以这种方式存储在二叉搜索树中：节点的左子节点存储的值小于该节点的值，节点的右子节点存储的值大于该节点的值。这对于树中所有有子节点的节点都成立。

事实上，在二叉搜索树中，节点左侧的*所有*节点都存储小于该节点值的值。同样，节点右侧的所有节点都存储大于该节点数据的值。当应用程序搜索二叉搜索树时，它从根节点开始。如果根节点不存储搜索值，则应用程序将分支到左子节点或右子节点，具体取决于搜索值是小于还是大于根节点处的值。此过程将持续进行，直到找到该值或确定搜索值不在树中。图 19-4 说明了在所示二叉树中查找字母 P 的搜索模式。

### 图 19-4

![](img/9245f44394d422ccff065269d9e9978e_1138_0.png)

这种搜索二叉树的方式让人联想到用于排序数组的二分查找技术。假设二叉树是平衡的（意味着在每个节点处，左子树和右子树的节点数量大致相同），则搜索将在每一步将剩余待搜索的树的大小减少一半。这使得可以用相对较少的步骤搜索包含大量信息的树。

### 检查点

- 19.1 描述二叉树与链表之间的区别。
- 19.2 什么是根节点？
- 19.3 什么是子节点？
- 19.4 什么是叶子节点？
- 19.5 什么是子树？
- 19.6 为什么二叉树适用于必须搜索大量信息的算法？

## 19.2 二叉搜索树操作

**概念：** 可以对二叉搜索树执行许多操作，包括创建二叉搜索树、插入、查找和删除节点。

在本节中，您将学习可以对二叉搜索树执行的一些基本操作。我们将研究一个简单的类，该类实现用于存储整数值的二叉树。

### 创建二叉搜索树

我们将使用一个简单的抽象数据类型（ADT）：IntBinaryTree 类来演示基本的二叉树操作。我们的二叉树节点的基础是以下类声明：

```
class TreeNode
{
    friend class IntBinaryTree;
    int value;
    TreeNode *left;
    TreeNode *right;
    TreeNode(int value1,
    TreeNode *left1 = NULL,
    TreeNode *right1 = NULL
    )
    {
    value = value1;
    left = left1;
    right = right1;
    }
};
```

请注意，树中的每个节点都有一个值成员，以及两个指针来跟踪节点的左子节点和右子节点。该类将仅由 IntBinaryTree 的方法使用，IntBinaryTree 被声明为 TreeNode 的友元，以允许它访问 TreeNode 的所有成员。

完整的 IntBinaryTree 类如下：

### IntBinaryTree.h 的内容

```
1 #ifndef INTBINARYTREE_H
2 #define INTBINARYTREE_H
3

class IntBinaryTree
{
private:
    // The TreeNode class is used to build the tree
    class TreeNode
    {
        friend class IntBinaryTree;
        int value;
        TreeNode *left;
        TreeNode *right;
        TreeNode(int value1, TreeNode *left1 = NULL,
                 TreeNode *right1 = NULL)
        {
            value = value1;
            left = left1;
            right = right1;
        }
    };

    TreeNode *root; // Pointer to the root of the tree

    // Various helper member functions
    void insert(TreeNode *&, int);
    void destroySubtree(TreeNode *);
    void remove(TreeNode *&, int);
    void makeDeletion(TreeNode *&);
    void displayInOrder(TreeNode *) const;
    void displayPreOrder(TreeNode *) const;
    void displayPostOrder(TreeNode *) const;

public:
    // These member functions are the public interface
    IntBinaryTree() // Constructor
    { root = NULL; }
    ~IntBinaryTree() // Destructor
    { destroySubtree(root); }
    void insert(int num)
    { insert(root, num); }
    bool search(int) const;
    void remove(int num)
    { remove(root, num); }
    void showInOrder(void) const
    { displayInOrder(root); }
    void showPreOrder(void) const
    { displayPreOrder(root); }
    void showPostOrder(void) const
    { displayPostOrder(root); }
};
#endif
```

除了 TreeNode 类声明之外，该类还有一个 root 成员。这是指向二叉树根节点的指针，其作用类似于第 17 章链表类中的头指针。在许多情况下，将


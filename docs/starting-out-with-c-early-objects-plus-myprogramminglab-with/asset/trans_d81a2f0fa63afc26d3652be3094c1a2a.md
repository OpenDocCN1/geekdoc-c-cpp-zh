
将指向二叉树根节点的指针视为二叉树本身。因此，我们可以写

```
TreeNode *tree;
```

或

```
TreeNode *root;
```

并将两者都视为表示二叉树，因为根节点提供了对整棵树的访问。另一方面，将 IntBinaryTree 类的对象视为二叉树也是有用的，并写

```
IntBinaryTree Tree;
```

为避免混淆，我们将使用首字母大写的标识符来表示由 IntBinaryTree 类对象表示的二叉树，并使用首字母小写的标识符来表示由指向其根节点的指针表示的二叉树。

IntBinaryTree 的公共成员函数包括构造函数、析构函数，以及用于向树中插入新数字、搜索树以确定给定数字是否在树中、从树中删除数字，以及按不同顺序显示树中存储的数字的成员函数。这些成员函数将在以下各节中讨论。

程序 19-1 演示了如何创建 IntBinaryTree 对象并使用公共 insert 成员函数构建二叉搜索树。成员函数的实现代码在 IntBinaryTree.cpp 文件中；该文件的内容将在后面讨论。程序 19-1 执行后得到的树如图 19-5 所示。

## 程序 19-1

```
// This program builds a binary tree with 5 nodes.
#include <iostream>
#include "IntBinaryTree.h"
using namespace std;

int main()
{
   IntBinaryTree tree;

   cout << "Inserting numbers. ";
   tree.insert(5);
   tree.insert(8);
   tree.insert(3);
   tree.insert(12);
   tree.insert(9);
   cout << "Done.\n";
   return 0;
}
```

## 图 19-5

![](img/9245f44394d422ccff065269d9e9978e_1142_0.png)

## 二叉搜索树操作的实现

许多二叉树操作都有非常自然的递归实现。这是因为二叉树是一种固有的递归数据结构：每个非空二叉树由一个根节点及其左子树和右子树组成，而这两棵子树当然也是二叉树。许多二叉树操作可以通过在根节点处进行一些处理，然后递归地对左子树和右子树执行该操作来实现。例如，如果根节点由一个指针表示

```
TreeNode *tree;
```

那么根节点中的值将是一个值，左子树和右子树分别由 tree->left 和 tree->right 给出。递归操作可能首先处理 tree->value，然后递归地对 tree->left 和 tree->right 进行操作。

## 插入元素

将数字插入二叉搜索树的工作由私有成员函数完成

```
insert(TreeNode *&tree, int num)
```

该函数接收指向二叉搜索树根节点的指针 tree 和要插入树中的数字 num。它采用递归策略：如果二叉树为空（这是递归的基础情况），它会创建一个新的 TreeNode 对象，其 value 成员为给定数字，并将其设为树的根节点：

![](img/9245f44394d422ccff065269d9e9978e_1142_1.png)

```
if (!tree)
{
    tree = new TreeNode(num);
    return;
}
```

然而，如果二叉搜索树不为空，insert 函数会将 num 与 tree->value（即根节点中的值）进行比较。根据此比较的结果，新值会被递归地插入到左子树或右子树中：

```
if (num < tree->value)
    insert(tree->left, num);
else
    insert(tree->right, num);
```

完整的函数如下：

```
void IntBinaryTree::insert(TreeNode *&tree, int num)
{
    // If the tree is empty, make a new node and make it
    // the root of the tree
    if (!tree)
    {
        tree = new TreeNode(num);
        return;
    }

    // If num is already in tree: return
    if (tree->value == num)
        return;

    // The tree is not empty: insert the new node into the
    // left or right subtree
    if (num < tree->value)
        insert(tree->left, num);
    else
        insert(tree->right, num);
}
```

请注意，该函数接收指针的引用，因为传递的指针可能需要由函数修改。这也是 remove 和 makeDeletion 函数按引用传递其参数的原因。

> 注意：图 19-5 中显示的树的形状由插入值的顺序决定。根节点保存值 5，因为它是第一个插入的值。通过单步执行该函数，您可以看到其他节点是如何出现在其描绘位置的。

## 遍历树

遍历非空二叉树并处理每个节点值的三种常见方法是：中序遍历、先序遍历和后序遍历。这些方法最好实现为递归函数。算法描述如下。

### 中序遍历

- 1. 遍历节点的左子树。
- 2. 处理节点的数据。
- 3. 遍历节点的右子树。

### 先序遍历

- 1. 处理节点的数据。
- 2. 遍历节点的左子树。
- 3. 遍历节点的右子树。

### 后序遍历

- 1. 遍历节点的左子树。
- 2. 遍历节点的右子树。
- 3. 处理节点的数据。

IntBinaryTree 类可以使用这三种算法显示树中的所有值。这些算法由以下内联公共成员函数启动：

```
void showInOrder(void)
{
    displayInOrder(root);
}
void showPreOrder()
{
    displayPreOrder(root);
}
void showPostOrder()
{
    displayPostOrder(root);
}
```

每个公共成员函数都会调用一个递归私有成员函数，并将根指针作为参数传递。这些递归函数非常简单直接：

```
void IntBinaryTree::displayInOrder(TreeNode *tree) const
{
    if (tree)
    {
        displayInOrder(tree->left);
        cout << tree->value << " ";
        displayInOrder(tree->right);
    }
}
```

```
void IntBinaryTree::displayPreOrder(TreeNode *tree) const
{
    if (tree)
    {
        cout << tree->value << " ";
        displayPreOrder(tree->left);
        displayPreOrder(tree->right);
    }
}
```

```
void IntBinaryTree::displayPostOrder(TreeNode *tree) const
{
    if (tree)
    {
        displayPostOrder(tree->left);
        displayPostOrder(tree->right);
        cout << tree->value << " ";
    }
}
```

## 程序 19-2

```
// This program builds a binary tree with 5 nodes.
// The nodes are displayed with inorder, preorder,
// and postorder algorithms.
#include <iostream>
#include "IntBinaryTree.h"
using namespace std;

int main()
{
   IntBinaryTree tree;
   cout << "Inserting the numbers 5 8 3 12 9.\n";
   tree.insert(5);
   tree.insert(8);
   tree.insert(3);
   tree.insert(12);
   tree.insert(9);

   cout << "Inorder traversal: ";
   tree.showInOrder();
   cout << "\nPreorder traversal: ";
   tree.showPreOrder();

   cout << "\n\nPostorder traversal: ";
   tree.showPostOrder();
   return 0;
}
```

## 程序输出

```
Inserting the numbers 5 8 3 12 9.

Inorder traversal: 3 5 8 9 12
Preorder traversal: 5 3 8 12 9
Postorder traversal: 3 9 12 8 5
```

## 搜索二叉搜索树

IntBinarySearchTree 类具有一个名为 search 的公共成员函数，如果在树中找到给定值则返回 true，否则返回 false。该函数直接从搜索整棵树开始。该函数将要查找的值 num 与当前正在搜索的树的根节点中的值进行比较。如果值匹配，函数返回 true。如果值不匹配，函数会将树替换为其左子树或右子树，并继续搜索。当函数找到该值或正在搜索的树变为空时，搜索将终止。

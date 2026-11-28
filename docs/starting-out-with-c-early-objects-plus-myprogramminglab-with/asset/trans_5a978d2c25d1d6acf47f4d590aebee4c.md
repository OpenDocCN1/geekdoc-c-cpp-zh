

bool IntBinaryTree::search(int num) const
{
   TreeNode *tree = root;

   while (tree)
   {
      if (tree->value == num)
         return true;
      else if (num < tree->value)
         tree = tree->left;
      else
         tree = tree->right;
   }
   return false;
}

程序 19-3 演示了此函数。

```
// This program builds a binary tree with 5 nodes.
// The search function determines if the
// value 3 is in the tree.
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

   if (tree.search(3))
      cout << "3 is found in the tree.\n";
   else
      cout << "3 was not found in the tree.\n";
   return 0;
}
```

```
Inserting the numbers 5 8 3 12 9.

3 is found in the tree.
```

## 删除元素

要删除一个元素，我们首先定位包含该元素的节点，然后删除该节点。删除节点 X 的过程取决于其子节点的数量。如果 X 没有子节点，我们首先找到其父节点，将指向 X 的父节点子指针设置为 NULL，然后释放分配给 X 的内存。如果 X 是树的根节点，刚才描述的过程将不起作用。在这种情况下，我们只需删除 X 并将指向树根节点的指针设置为 NULL。

删除非叶节点的过程必须确保该节点链接的子树仍然作为树的一部分保留。该过程因要删除的节点有一个还是两个子节点而异。图 19-6 显示了一棵树，我们即将删除其中一个只有一个子树的节点。

### 图 19-6

![](img/9245f44394d422ccff065269d9e9978e_1147_0.png)

图 19-7 显示了我们将如何将节点的子树与其父节点链接。

### 图 19-7

![](img/9245f44394d422ccff065269d9e9978e_1147_1.png)

然而，当我们即将删除的节点有两个子树时，问题就不那么容易解决了。例如，请看图 19-8。

### 图 19-8

![](img/9245f44394d422ccff065269d9e9978e_1148_0.png)

显然，我们不能将节点的两个子树都附加到其父节点，因此必须有替代方案。解决此问题的一种方法是将节点的右子树附加到父节点，然后在右子树中找到一个位置来附加左子树。结果如图 19-9 所示。请注意，在将左子树附加到右子树时，必须小心保留二叉树的搜索属性。

### 图 19-9

![](img/9245f44394d422ccff065269d9e9978e_1148_1.png)

从 IntBinaryTree 对象中删除一个值是通过调用公共成员函数 remove 完成的，该函数又调用同名的私有成员函数。后者接收二叉搜索树 tree（的根）以及要从树中删除的值 num：

```
remove(TreeNode *&tree, int num)
```

该函数使用递归策略。如果树为空，它会立即返回。否则，如果 num 小于根节点中存储的值，该函数会递归地从左子树中删除 num；但如果 num 更大，该函数会递归地从右子树中删除 num。在根节点中找到 num 的情况会交给一个函数处理：

```
makeDeletion(TreeNode *&tree)
```

remove 的代码如下：

```
void IntBinaryTree::remove(TreeNode *&tree, int num)
{
    if (tree == NULL) return;
    if (num < tree->value)
        remove(tree->left, num);
    else if (num > tree->value)
        remove(tree->right, num);
    else
    // We have found the node to delete.
        makeDeletion(tree);
}
```

makeDeletion 函数旨在删除作为参数传递给它的二叉搜索树的根节点，留下由剩余节点组成的二叉搜索树。让我们来看看 makeDeletion 背后的逻辑。需要考虑多种情况：

- 1. 传递给 makeDeletion 的树的根节点没有子节点。在这种情况下，我们删除根节点并将树替换为 NULL。

- 2. 树的根节点只有一个子节点。在这种情况下，我们删除根节点并将树替换为被删除根节点的子节点：

```
TreeNode *nodeToDelete = tree;
if (tree->right == NULL)
    tree = tree->left;
else if (tree->left == NULL)
    tree = tree->right;
```

请注意，此代码对第一种情况也适用。

- 3. 传递给 makeDeletion 的树有两个子节点。删除根节点会留下两个子树，我们需要对两者都做些什么。我们采用的策略是将两个子树合并为一棵二叉搜索树，然后用由合并子树构建的树替换原始树。如图 19-9 所示，我们可以通过将原始树的左子树作为原始树右子树中最小节点的左子树来实现这一点。以下是整个函数的代码。

```
void IntBinaryTree::makeDeletion(TreeNode *&tree)
{
    // Used to hold node that will be deleted
    TreeNode *nodeToDelete = tree;

    // Used to locate the point where the
    // left subtree is attached
    TreeNode *attachPoint;

    if (tree->right == NULL)
    {
        // Replace tree with its left subtree
        tree = tree->left;
    }
    else if (tree->left == NULL)
    {
        // Replace tree with its right subtree
        tree = tree->right;
    }
    else
    {
        // The node has two children
        {
            // Move to right subtree
            attachPoint = tree->right;

            // Locate the smallest node in the right subtree
            // by moving as far to the left as possible
            while (attachPoint->left != NULL)
                attachPoint = attachPoint->left;

            // Attach the left subtree of the original tree
            // as the left subtree of the smallest node
            // in the right subtree
            attachPoint->left = tree->left;

            // Replace the original tree with its right subtree
            tree = tree->right;
        }

        // Delete root of original tree
        delete nodeToDelete;
    }
}
```

程序 19-4 演示了这些函数。

## 程序 19-4

```
1 // This program builds a binary tree with 5 nodes.
2 // The deleteNode function is used to remove 2 of them.
3
4 #include <iostream>
5 #include "IntBinaryTree.h"
6 using namespace std;
7
8 int main()
9 {
10   IntBinaryTree tree;
11
12   cout << "Inserting the numbers 5 8 3 12 9.";
13   tree.insert(5);
14   tree.insert(8);
15   tree.insert(3);
16   tree.insert(12);
17   tree.insert(9);
18
19   cout << "\nHere are the values in the tree:\n";
20   tree.showInOrder();
21
22   cout << "\nDeleting 8...\n";
23   tree.remove(8);
24
25   cout << "Deleting 12...\n";
26   tree.remove(12);
27
28   cout << "Now, here are the nodes:\n";
29   tree.showInOrder();
30   return 0;
}
```

## 程序输出

插入数字 5 8 3 12 9。
树中的值如下：
3 5 8 9 12
正在删除 8...
正在删除 12...
现在，节点如下：
3 5 9

供您参考，IntBinaryTree 文件的完整内容如下：

## IntBinaryTree.cpp 的内容

```
1 #include <iostream>
2 #include "IntBinaryTree.h"
3
4 using namespace std;
5
6 //************************************************
7 // This version of insert inserts a number into *
8 // a given subtree of the main binary search tree. *
9 //************************************************
10 void IntBinaryTree::insert(TreeNode *&tree, int num)
11 {
12   // If the tree is empty, make a new node and make it
13   // the root of the tree
14   if (!tree)
15   {
16     tree = new TreeNode(num);
17     return;
18   }
19
20   // If num is already in tree: return
21   if (tree->value == num)
22     return;
23
24   // The tree is not empty: insert the new node into the
25   // left or right subtree
26   if (num < tree->value)
27     insert(tree->left, num);
28   else
29     insert(tree->right, num);
30 }
31
32 //////////////////////////////////////////////////////////
33 // destroySubTree is called by the destructor. It *
34 // deletes all nodes in the tree. *
35 //////////////////////////////////////////////////////////
36 void IntBinaryTree::destroySubTree(TreeNode *tree)
37 {
38   if (!tree) return;
39   destroySubtree(tree->left);
40   destroySubtree(tree->right);
41   // Delete the node at the root
42   delete tree;
43 }
44
45 //////////////////////////////////////////////////////////
46 // searchNode determines if a value is present in *
47 // the tree. If so, the function returns true. *
48 // Otherwise, it returns false. *
49 //////////////////////////////////////////////////////////
50 bool IntBinaryTree::search(int num) const
51 {
52   TreeNode *tree = root;
53
54   while (tree)
55   {
56     if (tree->value == num)
57       return true;
58     else if (num < tree->value)
59       tree = tree->left;
60     else
61       tree = tree->right;
62   }
63   return false;
64 }
65
66 //////////////////////////////////////////////////////////
67 // remove deletes the node in the given tree *
68 // that has a value member the same as num. *
69 //////////////////////////////////////////////////////////
```


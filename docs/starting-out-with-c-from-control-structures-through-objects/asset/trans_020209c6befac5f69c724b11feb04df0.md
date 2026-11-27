

```
159 // Define a temporary pointer to use in reattaching
// the left subtree.
TreeNode *tempNodePtr;

if (nodePtr == NULL)
cout << "Cannot delete empty node.\n";
else if (nodePtr->right == NULL)
{
tempNodePtr = nodePtr;
nodePtr = nodePtr->left; // Reattach the left child
delete tempNodePtr;
}
else if (nodePtr->left == NULL)
{
tempNodePtr = nodePtr;
nodePtr = nodePtr->right; // Reattach the right child
delete tempNodePtr;
}
// If the node has two children.
else
{
// Move one node to the right.
tempNodePtr = nodePtr->right;
// Go to the end left node.
while (tempNodePtr->left)
tempNodePtr = tempNodePtr->left;
// Reattach the left subtree.
tempNodePtr->left = nodePtr->left;
tempNodePtr = nodePtr;
// Reattach the right subtree.
nodePtr = nodePtr->right;
delete tempNodePtr;
}
}

/**********************************************************************
* The displayInOrder member function displays the values
* in the subtree pointed to by nodePtr, via inorder traversal. *
**********************************************************************/
template <class T>
void BinaryTree<T>::displayInOrder(TreeNode *nodePtr) const
{
if (nodePtr)
{
displayInOrder(nodePtr->left);
cout << nodePtr->value << endl;
displayInOrder(nodePtr->right);
}
}

/**********************************************************************
* The displayPreOrder member function displays the values
* in the subtree pointed to by nodePtr, via preorder traversal. *
**********************************************************************/
template <class T>
void BinaryTree<T>::displayPreOrder(TreeNode *nodePtr) const
{
    if (nodePtr)
    {
        cout << nodePtr->value << endl;
        displayPreOrder(nodePtr->left);
        displayPreOrder(nodePtr->right);
    }
}

//********************************************************************
// The displayPostOrder member function displays the values *
// in the subtree pointed to by nodePtr, via postorder traversal. *
//********************************************************************
template <class T>
void BinaryTree<T>::displayPostOrder(TreeNode *nodePtr) const
{
    if (nodePtr)
    {
        displayPostOrder(nodePtr->left);
        displayPostOrder(nodePtr->right);
        cout << nodePtr->value << endl;
    }
}
#endif
```

## 程序 20-5

```
1 // This program demonstrates the BinaryTree class template.
2 // It builds a binary tree with 5 nodes.
3 #include <iostream>
4 #include "BinaryTree.h"
5 using namespace std;
6
7 const int NUM_NODES = 5;
8
9 int main()
10 {
11     string name;
12
13     // Create the binary tree.
14     BinaryTree<string> tree;
15
16     // Insert some names.
17     for (int count = 0; count < NUM_NODES; count++)
18     {
19         cout << "Enter a name: ";
20         getline(cin, name);
21         tree.insertNode(name);
22     }
23
24     // Display the values.
25     cout << "\nHere are the values in the tree:\n";
26     tree.displayInOrder();
27     return 0;
28 }
```

```
Program Output with Example Input Shown in Bold
Enter a name: David [Enter]
Enter a name: Geri [Enter]
Enter a name: Chris [Enter]
Enter a name: Samantha [Enter]
Enter a name: Anthony [Enter]

Here are the values in the tree:
Anthony
Chris
David
Geri
Samantha
```

## 复习问题与练习

### 简答题

- 1. 二叉树中的每个节点最多可以指向多少个其他节点？
- 2. 除根节点外，每个节点最多可以有多少个前驱节点？
- 3. 什么是叶子节点？
- 4. 什么是子树？
- 5. 什么最初决定了二叉树的形状？
- 6. 遍历二叉树的三种方法是什么？这些方法之间有什么区别？

### 填空题

- 7. 二叉树中的第一个节点称为_______。
- 8. 二叉树节点的左指针和右指针指向节点的_______。
- 9. 没有子节点的节点称为_______。
- 10. _______是树的一个完整分支，从某个特定节点向下。
- 11. 二叉树的三种常见遍历类型是_______、_______和_______。

### 算法工作台

- 12. 编写在树中插入节点的伪代码算法。
- 13. 编写中序遍历的伪代码算法。
- 14. 编写先序遍历的伪代码算法。
- 15. 编写后序遍历的伪代码算法。
- 16. 编写在树中搜索指定值的伪代码算法。

17. 假设以下值按给定顺序插入二叉树：

12, 7, 9, 10, 22, 24, 30, 18, 3, 14, 20

绘制生成的二叉树图。

18. 第17题中你绘制的树中的值，以中序遍历方式显示会是什么样？

19. 第17题中你绘制的树中的值，以先序遍历方式显示会是什么样？

20. 第17题中你绘制的树中的值，以后序遍历方式显示会是什么样？

### 判断正误

- 21. T F 二叉树中的每个节点必须至少有两个子节点。
- 22. T F 当节点插入树中时，必须作为叶子节点插入。
- 23. T F 当前节点左子树中存储的值小于当前节点中存储的值。
- 24. T F 二叉树的形状由插入值的顺序决定。
- 25. T F 在中序遍历中，先处理节点的数据，然后访问左节点和右节点。

### 编程挑战

访问 www.myprogramminglab.com 在线完成许多编程挑战并获得即时反馈。

### 1. 二叉树模板

编写你自己的类模板版本，用于创建可以容纳任何数据类型值的二叉树。使用驱动程序演示该类。

### 2. 节点计数器

编写一个成员函数，用于编程挑战1中设计的模板或 IntBinaryTree 类，该函数计算并返回树中的节点数。在驱动程序中演示该函数。

### 3. 叶子计数器

编写一个成员函数，用于编程挑战1中设计的模板或 IntBinaryTree 类，该函数计算并返回树中的叶子节点数。在驱动程序中演示该函数。

### 4. 树高度

编写一个成员函数，用于编程挑战1中设计的模板或 IntBinaryTree 类，该函数返回树的高度。树的高度是它包含的层数。例如，图 20-10 所示的树有三层。

### 图 20-10

![](img/cb50af9c16179642c9b2f83307a76847_1192_0.png)

在驱动程序中演示该函数。

### 5. 树宽度

编写一个成员函数，用于编程挑战1中设计的模板或 `IntBinaryTree` 类，该函数返回树的宽度。树的宽度是同一层中节点的最大数量。在驱动程序中演示该函数。

### 6. 树赋值运算符和拷贝构造函数

为编程挑战1中设计的模板或 `IntBinaryTree` 类设计一个重载赋值运算符和一个拷贝构造函数。在驱动程序中演示它们。

### 7. 队列转换器

编写一个程序，将一系列数字存储在二叉树中。然后让程序按升序将值插入队列。出队列值并在屏幕上显示它们，以确认它们按正确顺序存储。

### 8. 员工树

设计一个 `EmployeeInfo` 类，用于保存以下员工信息：

- 员工 ID 号：一个整数
- 员工姓名：一个字符串

接下来，使用你在编程挑战1中设计的模板实现一个二叉树，其节点保存 `EmployeeInfo` 类的实例。节点应按员工 ID 号排序。



大于其父节点中的值。图 19.19 说明了一个包含 9 个值的二叉搜索树。请注意，与一组数据对应的二叉搜索树的形状可能会有所不同，具体取决于将值插入树中的顺序。

![](img/0310f3cd20c160f0738f75124d000f05_839_0.png)

图 19.19 | 二叉搜索树。

## 实现二叉搜索树程序

图 19.20–19.22 的程序创建一个二叉搜索树，并以三种方式遍历它（即，遍历其所有节点）——使用递归中序、前序和后序遍历。我们将很快解释这些遍历算法。

## 测试 Tree 类模板

我们先从驱动程序（图 19.20）开始讨论，然后继续介绍类 TreeNode（图 19.21）和 Tree（图 19.22）的实现。函数 main（图 19.20）首先实例化类型为 Tree< int > 的整数树 inTree（第 10 行）。程序提示输入 10 个整数，每个整数都通过调用 insertNode 插入到二叉树中（第 19 行）。然后程序对 inTree 执行前序、中序和后序遍历（这些内容将很快解释，分别在第 23、26 和 29 行）。然后程序实例化类型为 Tree< double > 的浮点树 doubleTree（第 31 行）。程序提示输入 10 个 double 值，每个值都通过调用 insertNode 插入到二叉树中（第 41 行）。然后程序对 doubleTree 执行前序、中序和后序遍历（分别在第 45、48 和 51 行）。

```
1 // Fig. 19.20: fig19_20.cpp
2 // Creating and traversing a binary tree.
3
4 #include <iostream>
5 #include <cstdlib>
6 #include "Tree.h" // Tree class definition
7 using namespace std;
8
9 int main()
10 {
11 Tree< int > intTree; // create Tree of int values
12
13 cout << "Enter 10 integer values:\n";
```

图 19.20 | 创建和遍历二叉树。（第 1 部分，共 3 部分。）

```
// insert 10 integers to intTree
for ( int i = 0; i < 10; ++i )
{
   int intValue = 0;
   cin >> intValue;
   intTree.insertNode( intValue );
} // end for

cout << "\nPreorder traversal\n";
intTree.preOrderTraversal();

cout << "\nInorder traversal\n";
intTree.inOrderTraversal();

cout << "\nPostorder traversal\n";
intTree.postOrderTraversal();

Tree< double > doubleTree; // create Tree of double values

cout << fixed << setprecision( 1 )
   << "\n\nEnter 10 double values:\n";

// insert 10 doubles to doubleTree
for ( int j = 0; j < 10; ++j )
{
   double doubleValue = 0.0;
   cin >> doubleValue;
   doubleTree.insertNode( doubleValue );
} // end for

cout << "\nPreorder traversal\n";
doubleTree.preOrderTraversal();

cout << "\nInorder traversal\n";
doubleTree.inOrderTraversal();

cout << "\nPostorder traversal\n";
doubleTree.postOrderTraversal();

cout << endl;
} // end main
```

输入 10 个整数值：
50 25 75 12 33 67 88 6 13 68
前序遍历
50 25 12 6 13 33 75 67 68 88
中序遍历
6 12 13 25 33 50 67 68 75 88
后序遍历
6 13 12 33 25 68 67 88 75 50

输入 10 个 double 值：
39.2 16.5 82.7 3.3 65.2 90.8 1.1 4.4 89.5 92.5
前序遍历
39.2 16.5 3.3 1.1 4.4 82.7 65.2 90.8 89.5 92.5
中序遍历
1.1 3.3 4.4 16.5 39.2 65.2 82.7 89.5 90.8 92.5
后序遍历
1.1 4.4 3.3 16.5 65.2 89.5 92.5 90.8 82.7 39.2

图 19.20 | 创建和遍历二叉树。（第 3 部分，共 3 部分。）

## 类模板 TreeNode

类模板 TreeNode（图 19.21）的定义将 Tree<NODETYPE> 声明为其友元（第 13 行）。这使得类模板 Tree（图 19.22）给定特化版本的所有成员函数成为类模板 TreeNode 对应特化版本的友元，因此它们可以访问该类型 TreeNode 对象的私有成员。因为友元声明中 TreeNode 模板参数 NODETYPE 被用作 Tree 的模板实参，所以用特定值特化的 TreeNode 只能由使用相同类型特化的 Tree 处理（例如，管理存储 int 值的 TreeNode 对象的 Tree 是 int 值的 Tree）。

第 30–32 行声明 TreeNode 的私有数据——节点的数据值，以及指向左子树的指针 leftPtr 和指向右子树的指针 rightPtr。构造函数（第 16–22 行）将 data 设置为作为构造函数参数提供的值，并将指针 leftPtr 和 rightPtr 设置为 nullptr（从而将此节点初始化为叶节点）。成员函数 getData（第 25–28 行）返回数据值。

```
1 // Fig. 19.21: TreeNode.h
2 // TreeNode class-template definition.
3 #ifndef TREENODE_H
4 #define TREENODE_H
5
6 // forward declaration of class Tree
7 template< typename NODETYPE > class Tree;
8
9 // TreeNode class-template definition
10 template< typename NODETYPE >
11 class TreeNode
12 {
13 friend class Tree< NODETYPE >;
14
15 public:
16 // constructor
17 TreeNode( const NODETYPE &d )
18 : leftPtr( nullptr ), // pointer to left subtree
19 data( d ), // tree node data
20 rightPtr( nullptr ) // pointer to right subtree
21 { // empty body
22 } // end TreeNode constructor
23
24 // return copy of node's data
25 NODETYPE getData() const
26 {
27 return data; // end getData function
28 }
29 private:
30 TreeNode< NODETYPE > *leftPtr; // pointer to left subtree
31 NODETYPE data;
32 TreeNode< NODETYPE > *rightPtr; // pointer to right subtree
33 }; // end class TreeNode
34
35 #endif
```

图 19.21 | 类模板 TreeNode 的定义。（第 2 部分，共 2 部分。）

## 类模板 Tree

类模板 Tree（图 19.22）将 rootPtr（第 42 行）作为私有数据，它是指向树根节点的指针。Tree 构造函数（第 14–15 行）将 rootPtr 初始化为 nullptr 以指示树最初为空。该类的公共成员函数包括 insertNode（第 18–21 行），用于在树中插入新节点，以及 preOrderTraversal（第 24–27 行）、inOrderTraversal（第 30–33 行）和 postOrderTraversal（第 36–39 行），每个函数都以指定的方式遍历树。这些成员函数各自调用自己的递归实用函数来对树的内部表示执行相应操作，因此程序无需访问底层私有数据即可执行这些函数。请记住，递归要求我们传入一个表示要处理的下一棵子树的指针。

```
1 // Fig. 19.22: Tree.h
2 // Tree class-template definition.
3 #ifndef TREE_H
4 #define TREE_H
5
6 #include <iostream>
7
8 #include "TreeNode.h"
9
10 // Tree class-template definition
11 template< typename NODETYPE > class Tree
12 {
13 public:
14 // constructor
15 Tree() : rootPtr( nullptr ) { /* empty body */ }
16
17 // insert node in Tree
18 void insertNode( const NODETYPE &value )
19 {
20 insertNodeHelper( &rootPtr, value );
21 } // end function insertNode
22
```

图 19.22 | 类模板 Tree 的定义。（第 1 部分，共 3 部分。）

```
// begin preorder traversal of Tree
void preOrderTraversal() const
{
    preOrderHelper( rootPtr );
} // end function preOrderTraversal

// begin inorder traversal of Tree
void inOrderTraversal() const
{
    inOrderHelper( rootPtr );
} // end function inOrderTraversal

// begin postorder traversal of Tree
void postOrderTraversal() const
{
    postOrderHelper( rootPtr );
} // end function postOrderTraversal

private:

TreeNode< NODETYPE > *rootPtr;

// utility function called by insertNode; receives a pointer
// to a pointer so that the function can modify pointer's value
void insertNodeHelper(
    TreeNode< NODETYPE > * *ptr, const NODETYPE &value )
{
    // if subtree is empty, create new TreeNode containing value
    if ( *ptr == nullptr )
        *ptr = new TreeNode< NODETYPE >( value );
    else // subtree is not empty
    {
        // data to insert is less than data in current node
        if ( value < *( *ptr )->data )
            insertNodeHelper( &( ( *ptr )->leftPtr ), value );
        else
        {
            // if value is greater than data in current node
            if ( value > *( *ptr )->data )
                insertNodeHelper( &( ( *ptr )->rightPtr ), value );
            else // duplicate data value ignored
                cout << value << " dup" << endl;
        } // end else
    } // end if
} // end function insertNodeHelper

// utility function to perform preorder traversal of Tree
void preOrderHelper(
    TreeNode< NODETYPE > *ptr ) const
{
    if ( ptr != nullptr )
    {
        cout << ptr->data << ' '; // process node
        preOrderHelper( ptr->leftPtr ); // traverse left subtree
```

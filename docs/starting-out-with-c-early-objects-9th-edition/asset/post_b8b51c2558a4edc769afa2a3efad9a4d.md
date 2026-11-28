
Besides the TreeNode class declaration, the class has a root member. This is a pointer to the root node of the binary tree and plays a role similar to that of the head pointer in the linked list class of Chapter 17. In many instances, it is useful to think of the pointer to the node that is the root of a binary tree as the binary tree itself. Thus, we may write

```
TreeNode *tree;
```

or

```
TreeNode *root;
```

and think of both as representing a binary tree because the root provides access to the entire tree. On the other hand, it is also useful to think of an object of the IntBinaryTree class as a binary tree, and write

```
IntBinaryTree Tree;
```

To avoid confusion, we will use identifiers with an initial capital letter for a binary tree that is represented by an object of the IntBinaryTree class and use identifiers with initial lowercase letters for a binary tree represented by a pointer to its root node.

The public member functions of IntBinaryTree include a constructor, a destructor, and member functions for inserting a new number into the tree, for searching a tree to determine whether a given number is in the tree, for removing a number from the tree, and for displaying the numbers stored in the tree according to different orders. All of these member functions are discussed in the sections that follow.

Program 19-1 demonstrates the creation of an IntBinaryTree object and the use of the public insert member function to build a binary search tree. The implementation code for the member functions are in the IntBinaryTree.cpp file; the contents of that file will be discussed later. The tree that results from the execution of Program 19-1 is shown in Figure 19-5.

## Program 19-1

```
1 // This program builds a binary tree with 5 nodes.
2 #include <iostream>
3
4 #include "IntBinaryTree.h"
5 using namespace std;
6
6
7 int main()
8 {
9     IntBinaryTree tree;
10
10    cout << "Inserting numbers. ";
11    tree.insert(5);
12    tree.insert(8);
13    tree.insert(3);
14    tree.insert(12);
15    tree.insert(9);
16    cout << "Done.\n";
17    return 0;
18 }
```

## Figure 19-5

![](img/b0fd593dc94af7459b788a558d2ae110_1166_0.png)

## Implementation of the Binary Search Tree Operations

Many binary tree operations have very natural recursive implementations. This is because a binary tree is an inherently recursive data structure: Every nonempty binary tree consists of a root node together with the left and right subtrees, which are, of course, binary trees. Many binary tree operations can be implemented by performing some processing at the root node and then recursively performing the operation on the left and right subtrees. For example, if the root node is represented by a pointer

```
TreeNode *tree;
```

then the value in the root node will be tree->value, and the left and right subtrees will be given by tree->left and tree->right. A recursive operation might first process tree->value, and then recursively operate on tree->left and tree->right.

## Inserting an Element

![](img/b0fd593dc94af7459b788a558d2ae110_1166_1.png)

The work of inserting a number into a binary search tree is performed by the private member function

```
insert(TreeNode *&tree, int num)
```

which is passed a pointer tree to the root node of a binary search tree and a number num to be inserted into the tree. It uses a recursive strategy: If the binary tree is empty (this is the base case for the recursion), it creates a new TreeNode object whose value member is the given number and makes it the root of the tree:

```
if (!tree)
{
    tree = new TreeNode(num);
    return;
}
```

If, however, the binary search tree is not empty, the insert function compares num to the tree->value, the value in the root node. Depending on the outcome of this comparison, the new value is recursively inserted into the left or right subtree:

```
if (num < tree->value)
    insert(tree->left, num);
else
    insert(tree->right, num);
```

The entire function is given here:

```
void IntBinaryTree::insert(TreeNode * &tree, int num)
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

Note that the function is passed a reference to a pointer because the pointer passed may need to be modified by the function. This is also the reason the remove and makeDeletion functions are passed their parameters by reference.

> NOTE: The shape of the tree shown in Figure 19-5 is determined by the order in which the values are inserted. The root node holds the value 5 because that was the first value inserted. By stepping through the function, you can see how the other nodes came to appear in their depicted positions.

## Traversing the Tree

There are three common methods for traversing a nonempty binary tree and processing the value of each node: inorder, preorder, and postorder. Each of these methods is best implemented as a recursive function. The algorithms are described as follows.

- **Inorder traversal**
  1. The node's left subtree is traversed.
  2. The node's data is processed.
  3. The node's right subtree is traversed.

- **Preorder traversal**
  1. The node's data is processed.
  2. The node's left subtree is traversed.
  3. The node's right subtree is traversed.

- **Postorder traversal**
  1. The node's left subtree is traversed.
  2. The node's right subtree is traversed.
  3. The node's data is processed.

The IntBinaryTree class can display all the values in the tree using all three of these algorithms. The algorithms are initiated by the following inline public member functions:

```
void showInOrder(void)
{ displayInOrder(root); }
void showPreOrder()
{ displayPreOrder(root); }
void showPostOrder()
{ displayPostOrder(root); }
```

Each of the public member functions calls a recursive private member function and passes the root pointer as an argument. The recursive functions are very simple and straightforward:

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

Program 19-2, which is a modification of Program 19-1, demonstrates each of these traversal methods.

## Program 19-2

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
   cout << "Inserting the numbers 5 8 3 12 9.\\n\\n";
   tree.insert(5);
   tree.insert(8);
   tree.insert(3);
   tree.insert(12);
   tree.insert(9);

   cout << "Inorder traversal: ";
   tree.showInOrder();

   cout << "\\n\\nPreorder traversal: ";
   tree.showPreOrder();

   cout << "\\n\\nPostorder traversal: ";
   tree.showPostOrder();
   return 0;
}
```

## Program Output

```
Inserting the numbers 5 8 3 12 9.

Inorder traversal:  3 5 8 9 12

Preorder traversal:  5 3 8 12 9

Postorder traversal:  3 9 12 8 5
```

## Searching the Binary Search Tree

The IntBinarySearchTree class has a public member function search, which returns true if a given value is found in the tree and returns false otherwise. The function simply starts out searching the entire tree. The function compares num, the value being searched for, to the value in the root of the tree it is currently searching. If the value matches, the function returns true. If the value does not match, the function replaces the tree with either its left subtree or its right subtree and continues the search. The search will terminate when the function finds the value or when the tree being searched becomes empty.

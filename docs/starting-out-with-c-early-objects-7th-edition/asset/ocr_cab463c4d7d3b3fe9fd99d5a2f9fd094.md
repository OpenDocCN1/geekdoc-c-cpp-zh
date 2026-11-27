```
Contents of ThreadBinaryTree.cpp
1 #include <iostream>
2 #include "ThreadBinaryTree.h"
3 using namespace std;
4
5 ///////////////////////////////////////////////////////////////////
6 // This version of insert inserts a number into *
7 // a given subtree of the main binary search tree. *
8 ///////////////////////////////////////////////////////////////////
9 void InsertBinaryTree::insert(TreeNode * tree, int num)
10 {
11 // If the tree is empty, make a new node and make it
12 // the root of the tree.
13 if (tree == NULL)
14 {
15 tree = new TreeNode(num);
16 return;
17 }
18
19 // If num is already in tree, return.
20 if (tree->value == num)
21 return;
22
23 // The tree is not empty: insert the new node into the
24 // left or right subtree.
25 if (num < tree->value)
26 insert(tree->left, num);
27 else
28 insert(tree->right, num);
29 }
30
```
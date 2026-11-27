Program 10-2, which is a modification of Program 10-1, demonstrates each of these traversal methods.

```
// Program 10-2
#include <iostream>
using namespace std;
// This program builds a binary tree with 5 nodes.
// The nodes are displayed with inorder, preorder,
// and postorder algorithms.
#include "IntBinaryTree.h"
using namespace std;
int main()
{
   IntBinaryTree tree;
   cout << "Inserting the numbers 5 8 3 12 9.\n";
   tree.insertNode(5);
   tree.insertNode(8);
   tree.insertNode(3);
   tree.insertNode(12);
   tree.insertNode(9);
   cout << "\nInorder traversals: \n";
   tree.displayInOrder();
   cout << "\nPreorder traversals: \n";
   tree.displayPreOrder();
   cout << "\nPostorder traversals: \n";
   tree.displayPostOrder();
   return 0;
}
```

Program Output
Inserting the numbers 5 8 3 12 9.
Inorder traversals: 3 5 8 9 12
Preorder traversals: 5 3 8 12 9
Postorder traversals: 3 9 12 8 5

# Searching the Binary Search Tree

The IntBinarySearchTree class has a public member function searchNode, which returns true if num is stored in the binary search tree, and false otherwise. The function simply starts out searching the entire tree. The function compares num, the value being searched for, to the value in the root of the tree. If it is
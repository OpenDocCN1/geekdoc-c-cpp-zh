Program 19-2, which is a modification of Program 19-1, demonstrates each of these traversal methods.

# Program 19-2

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

# Program Output

```
Inserting the numbers 5 8 3 12 9.

Inorder traversal: 3 5 8 9 12
Preorder traversal: 5 3 8 12 9
Postorder traversal: 3 9 12 8 5
```

# Searching the Binary Search Tree

The IntBinarySearchTree class has a public member function search, which returns true if a given value is found in the tree and returns false otherwise. The function simply starts out searching the entire tree. The function compares num, the value being searched for, to the value in the root of the tree it is currently searching. If the value matches, the function returns true. If the value does not match, the function replaces the tree with either its left subtree or its right subtree and continues the search. The search will terminate when the function finds the value or when the tree being searched becomes empty.
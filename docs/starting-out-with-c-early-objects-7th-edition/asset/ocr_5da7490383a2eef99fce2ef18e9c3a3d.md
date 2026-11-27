represented by a pointer to its root node.

The public member functions of IntBinaryTree include a constructor, a destructor, and member functions for inserting a new node into the tree, for searching a tree to determine if a given value is stored in the tree, removing a number from the tree, and for displaying the numbers stored in the tree according to different orders. All of these operations are discussed in the sections that follow.

Program 19-1 demonstrates the creation of an IntBinaryTree object, and the use of the public insert member function to build the tree. The implementation code for the member functions are in the IntBinaryTree.cpp file. The contents of that file will be discussed later. The tree that results from the execution of Program 19-1 is shown in Figure 19-5.

```
```cpp
// This program builds a binary tree with 5 nodes.
#include <iostream>
#include "IntBinaryTree.h"
using namespace std;

int main()
{
   IntBinaryTree tree;

   cout << "Inserting numbers.\n";
   tree.insertNode(5);
   tree.insertNode(8);
   tree.insertNode(3);
   tree.insertNode(12);
   tree.insertNode(9);
   cout << "Done!\n";
   return 0;
}
```
```

Figure 19-5
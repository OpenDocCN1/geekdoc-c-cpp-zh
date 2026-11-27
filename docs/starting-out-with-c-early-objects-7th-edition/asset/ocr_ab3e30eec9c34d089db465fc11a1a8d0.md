```
1 // This program builds a binary tree with 5 nodes.
2 // The search function determines if the
3 // value 3 is in the tree.
4 #include <iostream>
5 #include "IntBinaryTree.h"
6 using namespace std;
7
8 int main()
9 {
10   IntBinaryTree tree;
11
12   cout << "Inserting the numbers 5 8 3 12 9.\n";
13   tree.insert(5);
14   tree.insert(8);
15   tree.insert(3);
16   tree.insert(12);
17   tree.insert(9);
18
19   tree.inOrder();
20
21   if (tree.search(3))
22      cout << "3 is found in the tree.\n";
23   else
24      cout << "3 was not found in the tree.\n";
25
26   return 0;
27 }
```

```
Program Output
Inserting the numbers 5 8 3 12 9.
3 is found in the tree.
```

# Removing an Element

![](bbox=[0.05, 0.56, 0.15, 0.65])

# Removing an Element from a Binary Tree

To remove an element, we first locate the node containing the element and then delete the node from the tree. Removing a node depends on the number of its children. If X has no children, we first find its parent, set the appropriate pointer in the parent to NULL, and then free the memory allocated to X. If X is the root of the tree, the procedure we just described works, but we must set the root pointer to NULL.

A procedure for deleting a nonleaf node must ensure that the subtrees that the node links to
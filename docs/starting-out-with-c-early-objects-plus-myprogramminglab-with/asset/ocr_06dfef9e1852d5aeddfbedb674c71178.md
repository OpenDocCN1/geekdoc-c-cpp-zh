# Program 19-4 (continued)

```
8 {
9   IntBinaryTree tree;
10
11   cout << "Inserting the numbers 5 8 3 12 9.";
12   tree.insert(5);
13   tree.insert(8);
14   tree.insert(3);
15   tree.insert(12);
16   tree.insert(9);
17
18   cout << "\nHere are the values in the tree:\n";
19   tree.showInOrder();
20
21   cout << "\nDeleting 8...\n";
22   tree.remove(8);
23
24   cout << "Deleting 12...\n";
25   tree.remove(12);
26
27   cout << "Now, here are the nodes:\n";
28   tree.showInOrder();
29   return 0;
30 }
```

# Program Output

Inserting the numbers 5 8 3 12 9.
Here are the values in the tree:
3 5 8 9 12
Deleting 8...
Deleting 12...
Now, here are the nodes:
3 5 9

For your reference, the entire contents of IntBinaryTree file are shown here:

# Contents of IntBinaryTree.cpp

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
```
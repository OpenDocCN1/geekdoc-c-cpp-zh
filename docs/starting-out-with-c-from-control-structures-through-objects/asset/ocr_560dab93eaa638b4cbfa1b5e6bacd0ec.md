```
TreeNode *&nodePtr
```

The nodePtr parameter is not simply a pointer to a TreeNode structure, but a reference to a pointer to a TreeNode structure. This means that any action performed on nodePtr is actually performed on the argument that was passed into nodePtr. The reason for this will be explained momentarily.

The if statement in line 14 determines whether nodePtr points to NULL:

```
if ( nodePtr == NULL) // Insert the node.
   nodePtr = newNode;
```

If nodePtr points to NULL, it is at the end of a branch and the insertion point has been found. nodePtr is then made to point to newNode, which inserts newNode into the tree. This is why the nodePtr parameter is a reference. If it weren't a reference, this function would be making a copy of a node pointer to the new node, not the actual node in the tree.

If nodePtr doesn't point to NULL, the following else if statement in line 16 executes:

```
else if ( newNode->value < nodePtr->value) insert(nodePtr->left, newNode); // Search the left branch.
```

If the new node's value is less than the value pointed to by nodePtr, the insertion point is somewhere in the left subtree. If this is the case, the insert function is recursively called in line 17 with nodePtr->left passed as the subtree argument.

If the new node's value is not less than the value pointed to by nodePtr, the else statement in line 18 executes:

```
else insert(nodePtr->right, newNode); // Search the right branch.
```

The else statement recursively calls the insert function called with nodePtr->right passed as the subtree argument.

Program 20-1 demonstrates these functions.

# Program 20-1

```
// This program builds a binary tree with 5 nodes.
#include <iostream>
#include "IntBinaryTree.h"
using namespace std;
int main()
{
   IntBinaryTree tree;
   cout << "Inserting nodes. ";
   tree.insertNode(5);
   tree.insertNode(8);
   tree.insertNode(3);
   tree.insertNode(12);
   tree.insertNode(9);
   cout << "Done.\n";
   return 0;
}
```
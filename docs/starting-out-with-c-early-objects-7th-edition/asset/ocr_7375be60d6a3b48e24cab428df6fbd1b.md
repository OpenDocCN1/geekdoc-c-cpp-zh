4. A(n) ______ is an entire branch of the tree, from one particular node down.
5. The three common types of traversal with ______ are ______.
6. In which ways is a binary tree similar to a linked list?

7. A ternary tree is like a binary tree, except each node in a ternary tree may have up to three children. A ternary tree has a left child, a middle child, and a right child. Write an analogue of the TreeNode declaration that can be used to represent the nodes of a ternary tree.

```
Treeword
struct
{
    int value;
    Treeword *child;
    Treeword *child;
    Treeword *child;
    ...
};
```

that simply lists all the pointers to the hundred children is not acceptable.

Algorithm Workbench
9. Propose a definition of a procedure traverse for ternary trees, and give pseudocode for accomplishing such a traversal.
10. Propose a definition of a postorder traversal for ternary trees, and give pseudocode for accomplishing such a postorder traversal.
11. What problems do you encounter when you try to define the concept of an inorder traversal for ternary trees?
Assume that tree data is stored in a binary tree, but that unlike in the case of binary search tree, no attempt is made to maintain any sort of order in the data stored. Give an algorithm for a function search that
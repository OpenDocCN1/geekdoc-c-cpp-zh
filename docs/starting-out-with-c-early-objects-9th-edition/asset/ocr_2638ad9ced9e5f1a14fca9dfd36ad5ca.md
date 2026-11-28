# Figure 19-5

![](bbox=[0.23, 0.115, 0.76, 0.455])

# Implementation of the Binary Search Tree Operations

Many binary tree operations have very natural recursive implementations. This is because a binary tree is an inherently recursive data structure: Every nonempty binary tree consists of a root node together with the left and right subtrees, which are, of course, binary trees. Many binary tree operations can be implemented by performing some processing at the root node and then recursively performing the operation on the left and right subtrees. For example, if the root node is represented by a pointer

```
TreeNode *tree;
```

then the value in the root node will be tree->value, and the left and right subtrees will be given by tree->left and tree->right. A recursive operation might first process tree->value, and then recursively operate on tree->left and tree->right.

# Inserting an Element

![](bbox=[0.12, 0.78, 0.2, 0.87])

The work of inserting a number into a binary search tree is performed by the private member function

```
insert(TreeNode *&tree, int num)
```

which is passed a pointer tree to the root node of a binary search tree and a number num to be inserted into the tree. It uses a recursive strategy: If the binary tree is empty (this is the base case for the recursion), it creates a new TreeNode object whose value member is the given number and makes it the root of the tree:
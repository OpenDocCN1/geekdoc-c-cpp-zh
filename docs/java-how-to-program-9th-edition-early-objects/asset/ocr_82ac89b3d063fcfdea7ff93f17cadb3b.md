in the tree and assigns the new node to reference root. If the tree is not empty, line 61 calls TreeNode method insert (lines 21–41). This method uses recursion to determine the location for the new node in the tree and inserts the node at that location. A node can be inserted only as a leaf node in a binary search tree.

# TreeNode Method insert

TreeNode method insert compares the value to insert with the data value in the root node. If the insert value is less than the root node data (line 24), the program determines whether the left subtree is empty (line 27). If so, line 28 allocates a new TreeNode, initializes it with the value being inserted and assigns the new node to reference leftNode. Otherwise, line 30 recursively calls insert for the left subtree to insert the value into the left subtree. If the insert value is greater than the root node data (line 33), the program determines whether the right subtree is empty (line 36). If so, line 37 allocates a new TreeNode, initializes it with the value being inserted and assigns the new node to reference rightNode. Otherwise, line 39 recursively calls insert for the right subtree to insert the value in the right subtree. If the insertValue is already in the tree, it is simply ignored.

# Tree Methods inorderTraversal, preorderTraversal and postorderTraversal

Methods inorderTraversal, preorderTraversal and postorderTraversal call Tree helper methods inorderHelper (lines 88–96), preorderHelper (lines 71–79) and postorderHelper (lines 105–113), respectively, to traverse the tree and print the node values. The helper methods in class Tree enable you to start a traversal without having to pass the root node to the method. Reference root is an implementation detail that a programmer should not be able to access. Methods inorderTraversal, preorderTraversal and postorderTraversal simply take the private root reference and pass it to the appropriate helper method to initiate a traversal of the tree. The base case for each helper method determines whether the reference it receives is null and, if so, returns immediately. Method inorderHelper (lines 88–96) defines the steps for an inorder traversal:

+   1. Traverse the left subtree with a call to inorderHelper (line 93).
+   2. Process the value in the node (line 94).
+   3. Traverse the right subtree with a call to inorderHelper (line 95).

The inorder traversal does not process the value in a node until the values in that node’s left subtree are processed. The inorder traversal of the tree in Fig. 22.19 is

```
6 13 17 27 33 42 48
```

The inorder traversal of a binary search tree prints the node values in ascending order. The process of creating a binary search tree actually sorts the data; thus, it’s called the binary tree sort.

![](bbox=[0.35, 0.803, 0.65, 0.923])

Fig. 22.19 | Binary search tree with seven values.
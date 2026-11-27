either to the left or right child, depending on whether the search value is less than or greater than the value at the root node. This process continues until the value is found or the search reaches a leaf node. A leaf node is a node in the tree. Figure 19-4 illustrates the search pattern for finding the letter P in the binary tree shown.

# Figure 19-4

![](bbox=[0.05, 0.2, 0.75, 0.62])

This number of searching a binary tree is reminiscent of the binary search technique that is used on sorted arrays. Assuming that the tree is balanced (that is, that at each node, the left and right subtrees contain approximately the same number of nodes), the search will reduce the size of the tree by half at each step. This makes it possible to search trees with very large amounts of information in a relatively small number of steps.

# Checkpoint

19.1 Describe the difference between a binary tree and a linked list.
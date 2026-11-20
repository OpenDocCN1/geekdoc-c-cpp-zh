![](bbox=[0.203, 0.122, 0.891, 0.413])

FIGURE 19-8 Binary search tree

In the binary tree in Figure 19-8, the data in each node is:

+   - Larger than the data in its left child
+   - Smaller than the data in its right child

The binary tree in Figure 19-8 has some order to its nodes. Suppose that we want to determine whether 58 is in this binary tree. As before, we must start our search at the root node. We compare 58 with the data in the root node; that is, we compare 58 with 60. Because 58 != 60 and 58 < 60, it is guaranteed that 58 will not be in the right subtree of the root node. Therefore, if 58 is in the binary tree, then it must be in the left subtree of the root node. We follow the left pointer of the root node and go to the node with info 50. We now apply the same criteria at this node. Because 58 > 50, we must follow the right pointer of this node and go to the node with info 58. At this node, we find 58.

This example shows that every time we move down to a child, we eliminate one of the subtrees of the node from our search. If the binary tree is nicely constructed, then the search is very similar to the binary search on arrays.

The binary tree given in Figure 19-8 is a special type of binary tree called a binary search tree. (In the following definition, by the term key of the node, we mean the key of the data item that uniquely identifies the item.)

# Definition: A binary search tree, T, is either empty or:

+   i. T has a special node called the root node;
+   ii. T has two sets of nodes, L<sub>T</sub> and R<sub>T</sub>, called the left subtree and right subtree of T, respectively;
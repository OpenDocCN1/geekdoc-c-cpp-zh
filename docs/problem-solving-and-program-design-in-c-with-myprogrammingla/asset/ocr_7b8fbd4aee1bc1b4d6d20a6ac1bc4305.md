# FIGURE 13.38 Binary Trees

![](bbox=[0.2, 0.11, 0.9, 0.35])

is FOX; the node containing CAT is the root of the left subtree of the tree whose root is DOG; the node containing CAT is a leaf node because both its subtrees are empty trees.

A binary tree resembles a family tree, and the relationships among its members are described using the same terminology as for a family tree. In Fig. 13.38 the node containing HEN is the parent of the nodes containing HAT and HOG. Similarly, the nodes containing HAT and HOG are siblings, because they are both children of the same parent. The root of a tree is an ancestor of all other nodes in the tree, and they in turn are descendants of the root node.

For simplicity, we did not show the pointer fields in Fig. 13.38. Be aware that each node has two pointer fields and that the nodes in (b) containing integers 45 and 42 are stored as follows.

![](bbox=[0.43, 0.61, 0.7, 0.69])

# Binary Search Tree

In the rest of this section, we focus our attention on a particular kind of binary tree called a binary search tree—a tree structure that stores data in such a way that they can be retrieved very efficiently. Every item stored in a binary search tree has a unique key.

A binary search tree is either empty or has the property that the item in its root has a larger key than each item in its left subtree and a smaller key than each item in its right subtree. Also, its left and right subtrees must be binary search trees.
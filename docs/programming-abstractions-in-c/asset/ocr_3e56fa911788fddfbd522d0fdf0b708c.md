Here, the root node is out of balance because its right subtree has height 2 and its left subtree has height 0, which differ by more than one.

To fix the imbalance, you need to restructure the tree. For this set of nodes, there is only one balanced configuration in which the nodes are correctly ordered with respect to each other. That tree has He at the root, with H and Li in the left and right subtrees, as follows:

![](bbox=[0.49, 0.25, 0.68, 0.31])

This tree is once again balanced, but an important question remains: how do you know what operations to perform in order to restore the balance in a tree?

# Single rotations

The fundamental insight behind the AVL strategy is that you can always restore balance to a tree by a simple rearrangement of the nodes. If you think about what steps were necessary to correct the imbalance in the preceding example, it is clear that the He node moves upward to become the root while H moves downward to become its child. To a certain extent, the transformation has the characteristic of rotating the H and He nodes one position to the left, like this:

![](bbox=[0.36, 0.51, 0.8, 0.62])

The two nodes involved in the rotation operation are called the axis of the rotation. In the example consisting of the elements H, He, and Li, the rotation was performed around the H-He axis. Because this operation moves nodes to the left, the operation illustrated by this diagram is called a left rotation. If a tree is out of balance in the opposite direction, you can apply a symmetric operation called a right rotation, in which all the operations are simply reversed. For example, the symbols for the next two elements—Be and B—each get added at the left edge of the tree. To rebalance the tree, you must perform a right rotation around the Be-He axis, as illustrated in the following diagram:
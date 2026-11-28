The problem is not as easily solved, however, when the node we are about to delete has two subtrees. For example, look at Figure 19-8.

# Figure 19-8

![](bbox=[0.17, 0.17, 0.85, 0.45])

Obviously, we cannot attach both of the node's subtrees to its parent, so there must be an alternative solution. One way of addressing this problem is to attach the node's right subtree to the parent, then find a position in the right subtree to attach the left subtree. The result is shown in Figure 19-9. Note that in attaching the left subtree to the right subtree, we must take care to preserve the binary tree's search property.

# Figure 19-9

![](bbox=[0.17, 0.61, 0.85, 0.9])
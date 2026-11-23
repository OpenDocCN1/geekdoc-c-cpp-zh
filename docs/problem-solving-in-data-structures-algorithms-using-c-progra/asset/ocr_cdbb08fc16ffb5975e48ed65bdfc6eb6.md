necessary, reorganize nodes of binary search tree to maintain its properties.

There are three cases in delete node, let us call the node that need to be deleted as x.

+   - Case 1: node x has no children. Just delete it (i.e. Change parent node so that it does not point to x)
+   - Case 2: node x has one child. Splice out x by linking x’s parent to x’s child
+   - Case 3: node x has two children. Splice out the x’s successor and replace x with x’s successor

# **When the node to be deleted have no children**

This is a trivial case we directly delete the node and return null.

# **When the node to be deleted have only one child.**

In this case, we save the child in a temp variable, then delete current node, and finally return the child.

![](bbox=[0.11, 0.47, 0.88, 0.74])
![](bbox=[0.11, 0.08, 0.76, 0.32])

If we remove 10 from the tree, the `remove` function will immediately hit the "found" case. It will find that there are both left and right sub-trees, so it will find the node with the maximum value in the sub-tree headed by 6. That node is 8. It will then link 8's left sub-tree to point to the new sub-tree headed by 6, but that does not contain 8.

Removing 8 from the sub-tree is easy. We start off with this sub-tree:

![](bbox=[0.11, 0.43, 0.4, 0.58])

The first call to `remove_max_node` sees that 6 is not the correct node to remove, so `remove_max_node` is recursively called on the sub-tree headed by 8. Since 8 is the node we're looking for, 8's left sub-tree (NULL) is returned, and 6's right pointer changes to point to NULL. We now have the tree:

![](bbox=[0.11, 0.66, 0.3, 0.8])

In the call to `remove`, we now have the tree returned from `remove_max_node` (shown above) set into the left pointer of the 8 node, so our new tree is:
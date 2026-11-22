# FIGURE 13.39 Binary Tree Search for 42

![](bbox=[0.15, 0.15, 0.48, 0.42])

![](bbox=[0.52, 0.15, 0.88, 0.42])

![](bbox=[0.15, 0.45, 0.48, 0.73])

![](bbox=[0.52, 0.45, 0.88, 0.73])

the tree, so we will not insert the item. (Duplicate keys are not allowed.) If unsuccessful, the search will terminate at the parent of the item. If the item's key is smaller than its parent's key, we attach a new node as the parent's left subtree and insert the item in this node. If the item's key is larger than its parent's key, we attach a new node as the parent's right subtree and insert the item in this node. The following recursive algorithm maintains the binary search tree property; the first two cases are simple cases.
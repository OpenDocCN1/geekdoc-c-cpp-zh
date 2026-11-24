![](bbox=[0.196, 0.096, 0.762, 0.246])

Given that the name of the Node member that holds the key value is first, the basic rule of a binary search tree is

```
left->first<first && first<right->first
```

That is, for every node,

+   - Its left sub-node has a key that is less than the node's key, and
+   - The node's key is less than the key of its right sub-node

You can verify that this holds for each node in the tree. That allows us to search “down the tree from its root.” Curiously enough, in computer science literature trees grow downward from their roots. In the example, the root node is (Orange, 99). We just compare our way down the tree until we find what we are looking for or the place where it should have been. A tree is called balanced when (as in the example above) each sub-tree has approximately many nodes as every other sub-tree that’s equally far from the root. Being balanced minimizes the average number of nodes we have to visit to reach a node.

A Node may also hold some more data which the map will use to keep its tree of nodes balanced. A tree is balanced when each node has about as many descendants to its left as to its right. If a tree with N nodes is balanced, we have to at most look at log2(N) nodes to find a node. That’s much better than the average of N/2 nodes we have to examine if we had the keys in a list and searched from the beginning (the worst case for such a linear search is N). (See also §21.6.4.) For example, have a look at an unbalanced tree:

![](bbox=[0.196, 0.726, 0.762, 0.926])
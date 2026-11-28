```
1
l-- 2
|   l-- 3
|   l-- 4
|       l-- 5
l-- 6
    l-- 7
    l-- 8
```

What we did was to take advantage of the command `mkdirhier`, which is a variant of `mkdir` that also creates any intermediate directories if they do not exist. The input we provided to the command was a series of the tree paths that lead from the root (1) to each one of the leaves. Then, we used another useful command, `tree`, in order to visualize the newly created directory structure.

# Depth-first search

The generic idea behind the *depth-first search* (DFS) is shown in Figure 11.2. We follow the paths from the parent to the last child, exploring paths to new children before exploring paths to siblings. For example, with the root node 1 under consideration, we first explore the children of node 2 before exploring 2's sibling, which is node 6. The three well known variations of DFS are pre-order, in-order and post-order DFS. Recall that we have presented these strategies in Section 3.1. However, for reasons of completeness, we analyze their respective behavior for our simple trees. Of course, these strategies can also be applied to graph.

Pre-order In pre-order DFS, any parent node is reported as found before any of its children. So, for the tree under study, a routine that does a pre-order DFS will

![](bbox=[0.25, 0.67, 0.75, 0.88])

Figure 11.2. Generic idea behind the depth-first search.
+   If you insert a new node into an AVL tree, you can always restore its balance by performing at most one operation, which is either a single or a double rotation.

+   After you complete the rotation operation, the height of the subtree at the axis of rotation is always the same as it was before inserting the new node. This property ensures that none of the balance factors change at any higher levels of the tree.

# Implementing the AVL algorithm

Although the process involves quite a few details, implementing `insertNode` for AVL trees is not as difficult as you might imagine. The first change you need to make is to include a new field in the node structure that allows you to keep track of the balance factor, as follows:

```
struct BSTNode {
 string key;
 BSTNode *left, *right;
 int bf;
 };
```

The code for `insertNode` itself appears in Figure 16-6. As you can see from the code, `insertNode` is implemented as a wrapper to a function `insertAVL`, which at first glance seems to have the same prototype. The parameters to the two functions are indeed the same. The only difference is that `insertAVL` returns an integer value that represents the change in the height of the tree after inserting the node. This return value, which will always be 0 or 1, makes it easy to fix the structure of the tree as the code makes its way back through the levels of recursive calls. The simple cases are

+   Adding a node in place of a `NULL` tree, which increases the height by one

+   Encountering the key in an existing node, which leaves the height unchanged

In the recursive cases, the code first adds the new node to the appropriate subtree, keeping track of the change in height in the local variable `delta`. If the height of the subtree to which the insertion was made has not changed, then the balance factor in the current node must also remain the same. If, however, the subtree increased in height, there are three possibilities:

+   That subtree was previously shorter than the other subtree in this node. In this case, inserting the new node actually makes the tree more balanced than it was previously. The balance factor of the current node becomes 0, and the height of the subtree rooted there remains the same as before.
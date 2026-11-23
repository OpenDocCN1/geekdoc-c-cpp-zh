![](bbox=[0.25, 0.11, 0.65, 0.26])

The new node allocated by `insertNode` replaces the right child of the Grumpy node, like this:

![](bbox=[0.25, 0.33, 0.65, 0.47])

When this call to `insertNode` returns after filling in the contents of the new node, the tree looks like this:

![](bbox=[0.25, 0.54, 0.65, 0.67])

Additional calls to `insertNode` will create additional nodes and insert them into the structure in a way that preserves the ordering constraint required for binary search trees. For example, if you insert the names of the five remaining dwarves in the order Doc, Bashful, Dopey, Happy, and Sneezy, you end up with the binary search tree shown in Figure 16-3.
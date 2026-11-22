# EXERCISES FOR SECTION 13.7

# Self-Check

+   1. Compare the original call to `delete_ordered_node` (from function `delete`)
+   `listp->headp = delete_ordered_node(listp->headp, target, &is_deleted);`
+   and the recursive call to the same function
+   `ansp->restp = delete_ordered_node(listp->restp, target, &is_deletedp);`
+   Why does one call apply the address-of operator to the third argument and the other does not?

+   2. Modify helper function `insert_in_order` so that it will not insert a duplicate key. Use an output parameter to signal the success or failure of the insertion.

# Programming

+   1. Write the `print_list` function called by the program in Fig. 13.32.

+   2. Write a function `retrieve_node` that returns a pointer to the node containing a specific key. The function should take a single `ordered_list_t` input parameter. If the desired node is not found, `retrieve_node` should return the `NULL` pointer.

# 13.8 Binary Trees

+   - **root node**: the first node in a binary tree
+   - **leaf node**: a binary tree node with no successors
+   - **left subtree**: the part of a tree pointed to by the left pointer of the root node
+   - **right subtree**: the part of a tree pointed to by the right pointer of the root node

We can extend the concept of linked data structures to structures containing nodes with more than one pointer field. One such structure is a binary tree (or tree) whose nodes contain two pointer fields. Because one or both pointers can have the value NULL, each node in a binary tree can have 0, 1, or 2 successor nodes.

Figure 13.38 shows two binary trees. For tree (a), each node stores a three-letter string. The nodes on the bottom of this tree have zero successors and are called leaf nodes; all other nodes have two successors. For tree (b), each node stores an integer. The nodes containing 40 and 45 have a single successor; all other nodes have no or two successors. A recursive definition of a binary tree is: A binary tree is either empty (no nodes) or it consists of a node, called the root, and two disjoint binary trees called its left subtree and right subtree, respectively.

In the definition for binary tree, the phrase disjoint subtrees means that a node cannot be in both a left and right subtree of the same root node. For the trees shown in Fig. 13.38, the nodes containing FOX and 35 are the root nodes for each tree. The node containing DOG is the root of the left subtree of the tree whose root
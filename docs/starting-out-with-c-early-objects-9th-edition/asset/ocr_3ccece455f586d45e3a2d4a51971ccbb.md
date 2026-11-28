# CHAPTER 19 Binary Trees

+   TOPICS
+   19.1 Definition and Applications of Binary Trees
+   19.2 Binary Search Tree Operations
+   19.3 Template Considerations for Binary Search Trees
+   19.4 Tying It All Together: Genealogy Trees

# 19.1 Definition and Applications of Binary Trees

> CONCEPT: Binary trees differ from linked lists in that where a node in a linked list may have at most one successor, a node in a binary tree can have up to two successors.

A binary tree is a collection of nodes in which each node is associated with up to two successor nodes, respectively called the left and right child. Not every node in the binary tree will have two children: One or both nodes may be omitted. A node in a binary tree that has no children is called a leaf node.

A node that has children is said to be the parent of its children. For a nonempty collection of nodes to qualify as a binary tree, every node must have at most one parent, and there must be exactly one node with no parent. The one node that has no parent is called the root of the binary tree. An empty collection of nodes is regarded as constituting an empty binary tree.

There is some similarity between a linked list and a binary tree. The root of a binary tree corresponds to the head of a list, a child of a binary tree node corresponds to a successor node in a list, and the parent of a binary tree node corresponds to the predecessor of a node in the list. And of course, the analog of the empty list is the empty binary tree.
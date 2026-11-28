# Chapter 18

18.1 Last-in-first-out. The last item stored in a LIFO data structure is the first item extracted.

18.2 A static stack has a fixed size and is implemented as an array. A dynamic stack grows in size as needed and is implemented as a linked list. Advantages of a dynamic stack: There is no need to specify the starting size of the stack. The stack automatically grows each time an item is pushed and shrinks each time an item is popped. Also, a dynamic stack is never full (as long as the system has free memory).

18.3 Push: An item is pushed onto, or stored in, the stack.
Pop: An item is retrieved (and hence, removed) from the stack.

18.4 Vector, linked list, or deque

# Chapter 19

19.1 A standard linked list is a linear data structure in which each node has at most one successor. A binary tree is nonlinear, because each node can have up to two successors.

19.2 The first node in the tree

19.3 A node pointed to by another node in the tree

19.4 A node that points to no other nodes

19.5 A collection of nodes of the binary tree that consists of some node X, together with all the descendants of X. An empty collection of nodes is also a subtree.

19.6 Information can be stored in a binary tree in a way that makes a form of binary search possible.

+   19.7
+   1. The node's left subtree is traversed.
+   2. The node's data is processed.
+   3. The node's right subtree is traversed.

+   19.8
+   1. The node's data is processed.
+   2. The node's left subtree is traversed.
+   3. The node's right subtree is traversed.

+   19.9
+   1. The node's left subtree is traversed.
+   2. The node's right subtree is traversed.
+   3. The node's data is processed.

+   19.10 The node to be deleted is node D.
+   1. Find node D's parent and set the child pointer that links the parent to node D, to NULL.
+   2. Free node D's memory.

+   19.11 The node to be deleted is node D.
+   1. Find node D's parent.
+   2. Link the parent node's child pointer (that points to node D) to node D's child.
+   3. Free node D's memory.

+   19.12
+   1. Attach the node's right subtree to the parent, and then find a position in the right subtree to attach the left subtree.
+   2. Free the node's memory.
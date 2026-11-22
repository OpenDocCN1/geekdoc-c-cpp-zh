# # Chapter Review

+   1. Function malloc from the stdlib library can be used to allocate single elements, or nodes, of a dynamic data structure.
+   2. Function calloc from stdlib dynamically allocates an array.
+   3. Function free from stdlib returns memory cells to the storage heap.
+   4. A linked list is constructed from nodes containing one or more information components and a pointer component providing access to the next list element. Linked lists can implement stacks, queues, and ordered lists.
+   5. A stack is a LIFO (last-in, first-out) structure in which all insertions (push operations) and deletions (pop operations) are done at the list head. Stacks have many varied uses in computer science including saving parameter lists for recursive modules and translating arithmetic expressions.
+   6. A queue is a FIFO (first-in, first-out) structure in which insertions are done at one end and deletions (removals) at the other. Queues are used to save lists of items waiting for the same resource (e.g., a printer).
+   7. A binary tree is a linked data structure in which each node has two pointer fields leading to the node’s left and right subtrees. Each node in the tree belongs to either the left or right subtree of an ancestor node, but it cannot be in both subtrees of an ancestor node.
+   8. A binary search tree is a binary tree in which each node’s key is greater than all keys in its left subtree and smaller than all keys in its right subtree.

# ## NEW C CONSTRUCTS

| Construct | Effect |
| :--- | :--- |
| **Pointer Declaration**
`typedef struct node_s {
 int info;
 struct node_s *restp;
} node_t;
node_t *nodep;
int *nums;` | The type name `node_t` is defined as a synonym of the type `struct node_s`, which is a structure containing an integer component and a component that is a pointer to another structure of the same type.
`nodep` is a pointer variable of type pointer to `node_t`.
`nums` is a pointer variable of type pointer to `int`. |
| **Dynamic Memory Allocation**
`nodep = (node_t *)
 malloc(sizeof(node_t));
nodep->info = 5;
nodep->restp = NULL;` | A new structure of type `node_t` is allocated on the heap, and its address is stored in `nodep`.
Values are stored in the new structure like this:
[Illustration: nodep -> box with info=5, restp=NULL] |
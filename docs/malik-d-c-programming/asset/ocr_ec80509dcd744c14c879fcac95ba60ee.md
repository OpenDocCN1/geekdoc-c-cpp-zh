following statements delete the node from the list and deallocate the memory occupied by this node.

```
q = p->link;
p->link = q->link;
delete q;
```

Table 16-3 shows the effect of these statements.

# TABLE 16-3 Deleting a Node from a Linked List

| Statement | Effect |
| :--- | :--- |
| `q = p->link;` | head -> [45] -> [65] -> [34] -> [76] -> null (p points to 45, q points to 65) |
| `p->link = q->link;` | head -> [45] -> [34] -> [76] -> null (p points to 45, q points to 65 which is unlinked) |
| `delete q;` | head -> [45] -> [34] -> [76] -> null (node 65 is deleted) |

# Building a Linked List

Now that we know how to insert a node in a linked list, let us see how to build a linked list. First, we consider a linked list in general. If the data we read is unsorted, the linked list will be unsorted. Such a list can be built in two ways: forward and backward. In the forward manner, a new node is always inserted at the end of the linked list. In the backward manner, a new node is always inserted at the beginning of the list. We will consider both cases.

# BUILDING A LINKED LIST FORWARD

Suppose that the nodes are in the usual info-link form, and info is of type int. Let us assume that we process the following data:

2 15 8 24 34

We need three pointers to build the list: one to point to the first node in the list, which cannot be moved; one to point to the last node in the list; and one to create the new node. Consider the following variable declaration:

```
nodeType *first, *last, *newNode;
int num;
```
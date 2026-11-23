Our one-node list was built in a purely ad hoc way. To have a larger linked list, your program must be able to add nodes in a systematic way. We next describe one simple way to insert nodes in a linked list.

# Inserting a Node at the Head of a List

In this subsection we assume that our linked list already contains one or more nodes, and we develop a function to add another node. The first parameter for the insertion function will be a call-by-reference parameter for a pointer variable that points to the head of the linked list, that is, a pointer variable that points to the first node in the linked list. The other parameter will give the number to be stored in the new node. The function declaration for our insertion function is as follows:

```
void head_insert(NodePtr& head, int the_number);
```

> # Linked Lists as Arguments
> 
> You should always keep one pointer variable pointing to the head of a linked list. This pointer variable is a way to name the linked list. When you write a function that takes a linked list as an argument, this pointer (which points to the head of the linked list) can be used as the linked list argument.

To insert a new node into the linked list, our function will use the new operator to create a new node. The data is then copied into the new node, and the new node is inserted at the head of the list. When we insert nodes this way, the new node will be the first node in the list (that is, the head node) rather than the last node. Since dynamic variables have no names, we must use a local pointer variable to point to this node. If we call the local pointer variable temp_ptr, the new node can be referred to as *temp_ptr. The complete process can be summarized as follows:

# Pseudocode for head_insert Function

+   1. Create a new dynamic variable pointed to by temp_ptr. (This new dynamic variable is the new node. This new node can be referred to as *temp_ptr.)
+   2. Place the data in this new node.
+   3. Make the link member of this new node point to the head node (first node) of the original linked list.
+   4. Make the pointer variable named head point to the new node.
# Chapter 20

# Programming Problems Using Linked List

# 20.1 Queues

The function List_insert in Section 19.3 always inserts the new value at the beginning of the list. If we always delete nodes from the front of the list, then the linked list is a stack. In this problem, we change the insert function so that (1) the first inserted value is at the beginning of the list and (2) the value inserted most recently is at the end of the list. If we still remove elements from the beginning of the list we have created a queue, like a line at a store waiting for service.

```
```c
// CH20: insert_queue.c
Node * List_insert(Node * head, int val)
{
    if (head == NULL)
    {   return Node_construct(val);   }
    Node * p = head -> next;
    // find the last node
    while ((p -> next) != NULL) // not (p != NULL)
    {   p = p -> next;   }
    p -> next = Node_construct(val);
    return head;
}
```
```

When the if condition is true, (i.e., head is NULL), the list is empty. The inserted node is the first and only node. If head is not empty, the function finds the last node. The last node's next is NULL. Lines 8-9 moves p to its next until its next is NULL and this is the last node of the list. Then, line 10 adds the newly created node as p -> next. There are some common mistakes. First, a function using a linked list should _always_ check whether the list is empty (line 4) before doing anything else. Second, line 8 should be

```
while ((p -> next) != NULL)
```

The purpose is to find the last node in the list. If p -> next is NULL, there is nothing after p and thus p is the last node. It should not be

```
while (p != NULL)
```

In this case, p is NULL after leaving while. As a result, p -> next does not exist and line 10 will cause a segmentation fault.
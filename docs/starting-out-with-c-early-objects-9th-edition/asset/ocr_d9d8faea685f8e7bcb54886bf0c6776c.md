B) Eventually the pointer p becomes NULL, at which time the attempt to access p->next will result in an error. Replace the test p->next in the while loop with p. Also, the function fails to declare a return type of void.

C) The function should declare a return type of void. Also, the function uses p++ erroneously in place of p = p->next when attempting to move to the next node in the list.

D) Replace nodeptr->next = NULL; with delete nodeptr;

# Chapter 18

+   1. Last In First Out
+   
+   3. A static stack has all its storage allocated at once, when the stack is created. A dynamic stack allocates storage for each element as it is added. Normally, static stacks use array-based implementations, whereas dynamic stacks use linked lists.
+   
+   5. It takes an existing container and implements a new interface on top of it to adapt it to a different use.
+   
+   7. First In First Out
+   
+   9. the front of the queue
+   
+   11. lists and deques
+   
+   13.

| | Top of Stack |
|---|---|
| |
| 19 |
| 8 | Bottom of Stack |

+   15. Assuming a circular array buffer:
+   
+   | 10 | | 9 | 12 |
+   |---|---|---|---|
+   | rear | | front | |

+   17. Use two stacks, a main stack and an auxiliary stack. The main stack will store all items that are currently enqueued.
+   
+   * To enqueue a new item, push it onto the main stack.
+   * To dequeue an item, keep popping items from the main stack and pushing them onto the auxiliary stack until the main stack is empty, then pop and store the top element from the auxiliary stack into some variable X. Now keep popping items from the auxiliary stack and pushing them back onto the main stack till the auxiliary stack is empty. Return the stored item X.
+   * To check if the queue is empty, see if the main stack is empty.

# Chapter 19

+   1. root node
+   
+   3. leaf node
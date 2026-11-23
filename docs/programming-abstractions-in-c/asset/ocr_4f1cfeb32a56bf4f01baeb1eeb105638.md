# 14.3 Implementing stacks as linked lists

Although arrays are the most common underlying representation for stacks, it is also possible to implement the Stack class using linked lists. If you do so, the conceptual representation for the empty stack is simply the NULL pointer:

![](bbox=[0.453, 0.22, 0.553, 0.24])

When you push a new element onto the stack, the element is simply added to the front of the linked-list chain. Thus, if you push the element e1 onto an empty stack, that element is stored in a new cell that becomes the only link in the chain:

![](bbox=[0.433, 0.32, 0.653, 0.37])

Pushing a new element onto the stack adds that element at the beginning of the chain. The steps involved are the same as those required to insert a character into a linked-list buffer. You first allocate a new cell, then enter the data, and, finally, update the link pointers so that the new cell becomes the first element in the chain. Thus, if you push the element e2 on the stack, you get the following configuration:

![](bbox=[0.433, 0.49, 0.753, 0.54])

In the linked-list representation, the pop operation consists of removing the first cell in the chain and returning the value stored there. Thus, a pop operation from the stack shown in the preceding diagram returns e2 and restores the previous state of the stack, as follows:

![](bbox=[0.433, 0.64, 0.653, 0.69])

The data structure for the Stack class now consists of a single instance variable used to store the start of the linked list representing the stack. The private section of the Stack therefore consists of the structure definition for the Cell type, the pointer to the start of the list, and an integer that holds the number of elements so that the implementation doesn't have to count them each time. The contents of the revised stackpriv.h file are shown in Figure 14-4.
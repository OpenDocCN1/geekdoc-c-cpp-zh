# Stacks and Queues

Stacks and queues are two very common and popular data structures. These data structures are often implemented using arrays since most programming languages provide array as a predefined data type, and such an implementation is therefore quite easy. However, when implemented as an array these data structures suffer from the basic limitation of an array: that its size cannot be increased or decreased once it is declared. As a result one ends up reserving either too much space or too less space for an array and in turn for a stack or a queue. This difficulty is eliminated when we implement these data structures using linked lists.

Before we do so let us formally define these data structures. A stack is a data structure in which addition of new element or deletion of existing element always takes place at the same end. This end is often known as ‘top’ of stack. This situation can be compared to a stack of plates in a cafeteria where every new plate added to the stack is added at the ‘top’. Similarly, every new plate taken off the stack is also from the ‘top’ of the stack. There are several applications where stack can be put to use. For example, recursion, keeping track of function calls, evaluation of expressions etc. Unlike a stack, in a queue the addition of new element takes place at the end (called ‘rear’ of queue) whereas deletion takes place at the other end (called ‘front’ of queue). Figure 4.5 shows these two data structures. A stack is often called a Last-In-First-Out (LIFO) structure, whereas a queue is called a First-In-First-Out (FIFO) structure.

![](bbox=[0.52, 0.1, 0.97, 0.53])

Figure 4.12

And now a program, which implements the stack and the queue using linked lists.

```
/* Program 56 */
/* Program to implement a stack as a linked list */
#include "alloc.h"

struct node
{
    int data ;
    struct node *link ;
};

push ( struct node **, int ) ;
pop ( struct node ** ) ;

main()
```

## Linked List Representation of Stacks

### FIGURE 13.23 Stack of three characters

![](img/e2e5ec857f54673e4aa2136a3f11f564_748_0.png)

### Stack after insertion (push) of '/'

![](img/e2e5ec857f54673e4aa2136a3f11f564_748_1.png)

last-in, first-out (LIFO) structure a data structure in which the last element stored is the first to be removed

We have seen that in a stack, elements are inserted (pushed) and removed (popped) at the same end of the list, the top of the stack. Since the element that is removed first is the one that has been waiting the shortest length of time, a stack is called a last-in, first-out (LIFO) list.

### EXAMPLE 13.1

A stack can also be implemented as a linked list in which all insertions and deletions are performed at the list head. List representations of two stacks are shown on the left side of Fig. 13.23. The nodes that hold elements of the stack are typical linked list node structures with an information field plus a pointer field that points to the next node.

The stack s can be represented by a structure with a single pointer component, topp, that points to the top of the stack. The typedefs of Fig. 13.24 define such a stack type.

### FIGURE 13.24 Structure Types for a Linked List Implementation of a Stack

```c
typedef char stack_element_t;
typedef struct stack_node_s {
    stack_element_t element;
    struct stack_node_s *restp;
} stack_node_t;
typedef struct {
    stack_node_t *topp;
} stack_t;
```

Figure 13.25 shows implementations of the functions push and pop and a driver program that first builds the stacks illustrated in Fig. 13.23 and then repeatedly pops and prints stack elements until the stack is empty.

### FIGURE 13.25 Stack Manipulation with Functions push and pop

```c
/*
 * Creates and manipulates a stack of characters
 */

#include <stdio.h>
#include <stdlib.h>

/* Include typedefs from Fig. 13.24 */
void push( stack_t *sp, stack_element_t c );
stack_element_t pop( stack_t *sp );

int
main( void )
{
 stack_t s = { NULL }; /* stack of characters - initially empty */

 /* Builds first stack of Fig. 13.23     */
 push( &s, '2' );
 push( &s, '1' );
 push( &s, 'C' );

 /* Completes second stack of Fig. 13.23 */
 push( &s, '/' );

 /* Empties stack element by element     */
 printf( "\nEmptying stack: \n" );
 while ( s.topp != NULL ) {
 printf( "%c\n", pop( &s ) );
 }

 return ( 0 );
}

/*
 * The value in c is placed on top of the stack accessed through sp
 * Pre: the stack is defined
```

### FIGURE 13.25 (continued)

```c
void
push(stack_t
    *sp, /* input/output - stack */
    stack_element_t c) /* input - element to add */
{
    stack_node_t *newp; /* pointer to new stack node */
    /* Creates and defines new node */
    newp = (stack_node_t *)malloc(sizeof(stack_node_t));
    newp->element = c;
    newp->restp = sp->topp;
    /* Sets stack pointer to point to new node */
    sp->topp = newp;
}
/* Removes and frees top node of stack, returning character value
* stored there.
*
* Pre: the stack is not empty
*/
stack_element_t
pop(stack_t *sp) /* input/output - stack */
{
    stack_node_t *to_free; /* pointer to node removed */
    stack_element_t ans; /* value at top of stack */
    to_free = sp->topp; /* saves pointer to node being deleted */
    ans = to_free->element; /* retrieves value to return */
    sp->topp = to_free->restp; /* deletes top node */
    free(to_free); /* deallocates space */
    return (ans);
}
Emptying stack:
/
C
1
2
```

Function push allocates a new stack node, storing the pointer to the current stack in the new node’s restp component and setting the stack top to point to the new node.

## EXERCISES FOR SECTION 13.5

### Self-Check

- 1. Draw the stack resulting from execution of the following fragment. Assume you are working with a linked list implementation of a stack of individual characters, as illustrated in Fig. 13.23.

```c
stack_t stk = {NULL};
push(&stk, 'a');
push(&stk, 'b');
pop(&stk);
push(&stk, 'c');
```

## 13.6 Representing a Queue with a Linked List

queue a list data structure in which elements are inserted at one end and removed from the other end

A queue is a data abstraction that can be used, for example, to model a line of customers waiting at a checkout counter or a stream of jobs waiting to be printed by a computer center. In a queue, new elements are inserted at one end (the rear of the queue), and existing elements are removed from the other end (the front of the queue). In this way, the element that has been waiting longest is removed first. A queue is called a first-in, first-out (FIFO) list.

first-in, first-out (FIFO) structure a data structure in which the first element stored is the first to be removed

We can implement a queue using a linked list that grows and shrinks as elements are inserted and deleted. We will need to keep track of both the first node of the linked list, which is the front of the queue, and the last node, which is the rear, since removing a node from the queue requires access to the front and adding a node requires access to the rear. In addition, we need to be able to find out the size of the queue, preferably without having to traverse the entire list-counting nodes. The typedefs in Fig. 13.26 define a queue type with the desired features.

### FIGURE 13.26 Structure Types for a Linked List Implementation of a Queue

```c
/* Insert typedef for queue_element_t */
typedef struct queue_node_s {
    queue_element_t element;
    struct queue_node_s *restp;
} queue_node_t;
typedef struct {
    queue_node_t *frontp,
                 *rearp;
    int           size;
} queue_t;
```

### FIGURE 13.27 A Queue of Passengers in a Ticket Line

![](img/e2e5ec857f54673e4aa2136a3f11f564_752_0.png)

One queue we might wish to model is a line of passengers waiting to be served by a ticket agent. Figure 13.27 shows such a queue. The two primary operations required to maintain a queue are addition and removal of elements. The ability to display the queue is also helpful. Figure 13.28 shows a main function that creates and maintains a queue of passengers based on the user’s input. The function’s main control structure is a do-while loop to get user choices and an embedded switch statement to process each choice.

### FIGURE 13.28 Creating and Maintaining a Queue

```c
/*
 * Creates and manipulates a queue of passengers.
 */
int scan_passenger(queue_element_t *passp);
void print_passenger(queue_element_t pass);
void add_to_q(queue_t *qp, queue_element_t ele);
queue_element_t remove_from_q(queue_t *qp);
void display_q(queue_t q);

int
main(void)
{
    queue_t pass_q = {NULL, NULL, 0}; /* passenger queue - initialized to
empty state */
    queue_element_t next_pass, fst_pass;
    char choice; /* user's request */

    /* Processes requests */
    do {
```

### FIGURE 13.28 (continued)

```c
printf("Enter A(dd), R(emove), D(isplay), or Q(uit) > ");
scanf(" %c", &choice);
switch (toupper(choice)) {
case 'A':
    printf("Enter passenger data> ");
    scan_passenger(&next_pass);
    add_to_q(&pass_q, next_pass);
    break;
case 'R':
    if (pass_q.size > 0) {
        fst_pass = remove_from_q(&pass_q);
        printf("Passenger removed from queue: \n");
        print_passenger(fst_pass);
    } else {
        printf("Queue empty - no one to delete\n");
    }
    break;
case 'D':
    if (pass_q.size > 0)
        display_q(pass_q);
    else
        printf("Queue is empty\n");
    break;
case 'Q':
    printf("Leaving passenger queue program with %d \n",
        pass_q.size);
    printf("passengers in the queue\n");
    break;
default:
    printf("Invalid choice -- try again\n");
} while (toupper(choice) != 'Q');
return (0);
}
```

Figure 13.29 shows functions add_to_q and remove_from_q. Because queue elements are always added at the end of the queue, add_to_q works primarily with the pointer rearp. The pointer frontp would be affected by an addition to the queue only if the queue were previously empty. On the other hand, elements are always removed from the front of a queue, so remove_from_q deals exclusively with the pointer frontp unless the element being removed is the only one remaining. Since queue nodes are dynamically allocated, we must explicitly free their memory when it is no longer needed. Function remove_from_q saves a copy of the frontp pointer in the variable to_free before placing a new value in frontp. Then it uses to_free to free the space allocated for the node being removed. Figure 13.30 shows the addition of passenger Carson to a queue that already contains passengers Brown and Watson. The “After” diagram shows the changes in color. Figure 13.31 shows the removal of passenger Brown from the queue.

### FIGURE 13.29 Functions add_to_q and remove_from_q

```c
/*
 * Adds ele at the end of queue accessed through qp
 * Pre: queue is not empty
 */
void
add_to_q(queue_t *qp, /* input/output - queue */
 queue_element_t ele) /* input - element to add */
{
 if (qp->size == 0) { /* adds to empty queue */
 qp->rearp = (queue_node_t *)malloc(sizeof(queue_node_t));
 qp->frontp = qp->rearp;
 } else { /* adds to nonempty queue */
 qp->rearp->restp =
 (queue_node_t *)malloc(sizeof(queue_node_t));
 qp->rearp = qp->rearp->restp;
 }
 qp->rearp->element = ele; /* defines newly added node */
 qp->rearp->restp = NULL;
 ++(qp->size);
}
/*
 * Removes and frees first node of queue, returning value stored there.
 * Pre: queue is not empty
 */
queue_element_t
remove_from_q(queue_t *qp) /* input/output - queue */
```

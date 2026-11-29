Deleting a node from the queue is same as deleting the first node from the linked list. If on deletion of the node, the queue becomes empty, then front as well as rear should be set to NULL.

A deque is a queue in which elements can be added or deleted from both the ends i.e. front and rear. The following program shows how to achieve this. Since we have discussed the addition and deletion of nodes to/from a linked list in detail in the earlier section of this chapter, I would leave it for you to understand the logic of this program.

```
```c
/* Program 58 */
/* Program to implement a deque as a linked list */
#include "alloc.h"

struct node
{
   int data ;
   struct node *link ;
} ;

void addqatend ( struct node **, struct node **, int ) ;
void addqatbeg ( struct node **, struct node **, int ) ;
delqatbeg ( struct node **, struct node ** ) ;
delqatend ( struct node **, struct node ** ) ;

main( )
{
   struct node *front, *rear ;
   int item ;

   front = rear = NULL ; /* empty queue */

   addqatend ( &front, &rear, 11 ) ;
   addqatbeg ( &front, &rear, 10 ) ;
   addqatend ( &front, &rear, 12 ) ;
   addqatend ( &front, &rear, 13 ) ;
```
```

```
```c
   addqatend ( &front, &rear, 14 ) ;
   addqatend ( &front, &rear, 15 ) ;
   addqatend ( &front, &rear, 16 ) ;
   addqatend ( &front, &rear, 17 ) ;

   clrscr( ) ;
   q_display ( front ) ;
   printf ( "nNo. of items in queue = %d", count ( front ) ) ;

   printf ( "\n\nItems extracted from queue : " ) ;
   item = delqatbeg ( &front, &rear ) ;
   printf ( "%d", item ) ;

   item = delqatbeg ( &front, &rear ) ;
   printf ( "%d", item ) ;

   item = delqatbeg ( &front, &rear ) ;
   printf ( "%d", item ) ;

   item = delqatend ( &front, &rear ) ;
   printf ( "%d", item ) ;

   printf ( "\n" ) ;
   q_display ( front ) ;
   printf ( "nNo. of items in queue = %d", count ( front ) ) ;
}
```
```

```
```c
/** adds a new element at the end of queue */
void addqatend ( struct node **f, struct node **r, int item )
{
   struct node *q ;

   /** create new node */
   q = malloc ( sizeof ( struct node ) ) ;
   q -> data = item ;
   q -> link = NULL ;

   /** if the queue is empty */
```
```
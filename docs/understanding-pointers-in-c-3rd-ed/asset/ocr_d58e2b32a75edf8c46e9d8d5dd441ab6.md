```
temp -> link = malloc ( sizeof ( struct node ) );
temp = temp -> link ;
}
```

```
/* assign data to the last node */
temp -> data = num ;
temp -> link = NULL ;
}
```

```
/* displays the contents of the linked list */
display ( struct node *q )
{
printf ( "\n" ) ;
```

```
/* traverse the entire linked list */
while ( q != NULL )
{
printf ( "%d ", q -> data ) ;
q = q -> link ;
}
}
```

```
/* counts the number of nodes present in the linked list */
count ( struct node *q )
{
int c = 0 ;
/* traverse the entire linked list */
while ( q != NULL )
{
q = q -> link ;
c++ ;
}
return c ;
}
```

/* erases all the nodes from a linked list */

```
struct node *erase ( struct node *q )
{
struct node *temp ;
/* traverse till the end erasing each node */
while ( q != NULL )
{
temp = q ;
q = q -> link ;
free ( temp ) ; /* free the memory occupied by the node */
}
return NULL ;
}
```

+   (3) Write a program to find number of nodes in a linked list using recursion.

# Program

```
/* Program to find the number of nodes in the linked list
using recursion */
#include "alloc.h"
/* structure containing a data part and link part */
struct node
{
int data ;
struct node *link ;
} ;
main()
{
struct node *p ;
p = NULL ; /* empty linked list */
append ( &p, 1 ) ;
```
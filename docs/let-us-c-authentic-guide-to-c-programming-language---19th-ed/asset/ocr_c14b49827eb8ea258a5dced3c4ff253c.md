And that is certainly a very impressive list! At least impressive enough to make you realize how important a data type a structure is and to be thorough with it if you intend to program any of the above applications.

# P</> Programs

# Problem 17.1

A stack is a data structure in which addition of new element or deletion of existing element always takes place at the same end known as ‘top’ of stack. Write a program to implement a stack using a linked list.

# Program

```
/* Implementation of stack using a linked list */
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data ; struct node *link ;
} ;
void push ( struct node **s, int item ) ;
int pop ( struct node **s ) ;
int main( )
{
    struct node *top ;
    int t, i, item ;
    top = NULL ;
    push ( &top, 45 ) ; push ( &top, 28 ) ;
    push ( &top, 63 ) ; push ( &top, 55 ) ;
    item = pop ( &top ) ;
    printf ( "Popped : %d\n", item ) ;
    item = pop ( &top ) ;
    printf ( "Popped : %d\n", item ) ;
    return 0 ;
}
void push ( struct node **s, int item )
{
    struct node *q ;
    q = ( struct node * ) malloc ( sizeof ( struct node ) ) ;
    q->data = item ;
```
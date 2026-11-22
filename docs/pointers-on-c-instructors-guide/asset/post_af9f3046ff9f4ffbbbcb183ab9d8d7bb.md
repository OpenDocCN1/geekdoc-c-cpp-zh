
## Solution 10.3

machinst.h

## 11.1 Questions

- 1. This will vary from system to system. There are several things that may affect the result on PC-based systems, including the memory model in use, the amount of space in the data and/or stack segment, the amount of available memory on the system, and so forth. The result on Unix systems will depend on the amount of available swap space, among other things.

- 2. There are two explanations possible. Requesting smaller chunks may allow more memory to be allocated because the amount of memory left over after the last allocation will be smaller. This would make the total for the smaller requests larger. More likely, though, is that the total for the smaller requests is smaller: this is due to the overhead of the extra space that malloc attaches to the memory in order to keep track of the size of each allocated chunk.

- 6. Yes, dynamic allocation will use less stack space because the memory for the arrays will be taken from the heap rather than the stack. Dynamic allocation of scalars will help only if the values being allocated are larger than the size of a pointer, as it would be with a large structure. There is no gain in dynamically allocating an integer because the pointer variable you must have to keep track of it takes just as much space as the integer itself.

- 7. Memory leaks would be possible, but only when either the second or third allocations failed, meaning that the program had nearly run out of memory anyway.

## 11.2 Programming Exercises

- 1. This interesting part of this is the need to declare a pointer other than void * in order to clear the memory.

```c
/*
 * A function that performs the same job as the library 'calloc' function.
 */
#include <stdio.h>
#include <stdio.h>

void *
calloc( size_t n_elements, size_t element_size )
{
    char    *new_memory;

    n_elements *= element_size;
    new_memory = malloc( n_elements );
    if( new_memory == NULL ){
        char    *ptr;

        ptr = new_memory;
        while( --n_elements >= 0 )
            *ptr++ = '\0';
    }

    return new_memory;
}
```

## Solution 11.1 calloc.c

- 3. The strategy used in this solution is to keep a dynamically allocated buffer in the readstring function. If this fills while reading a string, it is enlarged. The increment, DELTA, can be tuned to achieve a balance between minimizing wasted space and minimizing the number of reallocations that occur. The assert macro is used to abort the program if any memory allocation fails. A new chunk of memory is allocated for the copy of the string that is returned to the caller—this avoids the overhead of dynamically growing the array from scratch each time a string is read.

```c
/**
 * Read a string and return a copy of it in dynamically allocated memory. There
 ** is no limit (other than the amount of dynamic memory available) on the size
 * of the string.
 */
#include <stdlib.h>
#include <stdio.h>
#include <assert.h>
#define DELTA 256

char *
readstring()
{
    static char   *buffer = NULL;
    static int    buffer_size = 0;
    int           ch;
    int           len;
    char          *bp;

    bp = buffer;
    len = 0;

/*
 ** Get characters one at a time until a newline is read or EOF is
 ** reached.
 */
do {
    ch = getchar();
    if ( ch == '\n' || ch == EOF )
        ch = '\0';

    /*
     ** If the buffer is full, make it bigger.
     */
    if ( len >= buffer_size ) {
        buffer_size += DELTA;
        buffer = realloc( buffer, buffer_size );
        assert( buffer != NULL );
        bp = buffer + len;
    }

    *bp++ = ch;
    len += 1;
} while( ch != '\0' );

/*
 ** Make a copy of the string to return.
 */
bp = malloc( len );
assert( bp != 0 );
strcpy( bp, buffer );
return bp;
}
```

## Solution 11.3

- 4. There are many variations on this program that are equally good. If the list were to be much longer, it would be worth while to have a pointer to the end of the list in order to simplify the insertions.

```c
/*
 ** Create a particular linked list of dynamically allocated nodes.
 */
#include <stdio.h>
#include <assert.h>
#include <stdio.h>

typedef struct NODE {
    int             value;
    struct NODE     *link;
} Node;

Node *
newnode( int value ){
    Node *neww;
    new = (Node *)malloc( sizeof( Node ) );
    assert( new != 0 );
    new->value = value;
    return neww;
}
main()
{
    Node *head;
    head = newnode( 5 );
    head->link = newnode( 10 );
    head->link->link = newnode( 15 );
    head->link->link->link = 0;
}
```

## Solution 11.4

linklist.c

Another good approach is to construct the list in reverse order.

## Using Structures and Pointers

## 12.1 Questions

- 1. Yes, it can.

```c
/*
** Look for the right place.
*/
while( *linkp != NULL && (*linkp)->value < value )
    linkp = &(*linkp)->link;

/*
** Allocate a new node and insert it.
*/
new = malloc( sizeof( Node ) );
if( new == NULL )
    return FALSE;

new->value = value;
new->link = *linkp;
*linkp = new;
return TRUE;
```

This version of the program uses one fewer variable, but it has three extra indirections so it will take slightly longer to execute. It is also harder to understand, which is its major drawback.

- 3. Ahead of other nodes with the same value. If the comparison were changed, duplicate values would be inserted after other nodes with the same value.

- 5. Each attempt to add a duplicate value to the list would result in a memory leak: A new node would be allocated, but not added to the list.

- 6. Yes, but it is very inefficient. The simplest strategy is to take the nodes off the list one by one and insert them into a new, ordered list.

## 12.2 Programming Exercises

- 2. First, the program for the unordered list.

```c
/**
** Find a specific value in node an unordered singly linked list.
*/
#include "singly_linked_list_node.h"
#include <stdio.h>

struct NODE *
sll_find( struct NODE *first, int desired_value )
{
    for( ; first != NULL; first = first->link )
        if( first->value == desired_value )
            return first;

    return NULL;
}
```

Solution 12.2 sll_find.c

Technically, no change is required to search an ordered list, though the function can be made more efficient with a minor change. If nodes are found whose values are greater than the desired value, there is no need to continue searching. This is implemented by changing the test in the for loop to

```
first != NULL && first->value <= value
```

- 3. This makes the function more complex, primarily because the root pointers can no longer be manipulated in the same way as the node pointers.

```c
/**
** Insert a value into a doubly linked list.  frontp is a pointer to the root
** pointer to the first node;  rearp is a pointer to the root pointer to the last
** node;  and value is the new value to be inserted.  Returns 0 if the value is
** already in the list, -1 if there was no memory to create a new node, 1 if the
** value was added successfully.
*/
#include <stdlib.h>
#include <stdio.h>
#include "doubly_linked_list_node.h"

int
dll_insert( Node **frontp, Node **rearp, int value )
{
    register Node **fwdp;
    register Node *next;
    register Node *newnode;

/** See if value is already in the list; return if it is. Otherwise,
** allocate a new node for the value ("newnode" will point to it), and
** "next" will point to the one after where the new node goes.
*/
fwdp = frontp;
while( (next = *fwdp) != NULL ) {
    if( next->value == value )
        return 0;
    if( next->value > value ) {
        break;
    }
    fwdp = &next->fwd;
}

newnode = (Node *)malloc( sizeof( Node ) );
if( newnode == NULL )
    return -1;
newnode->value = value;

/*
** Add the new node to the list.
*/
newnode->fwd = next;
*fwdp = newnode;

if( fwdp != frontp ) {
    if( next != NULL )
        newnode->bwd = next->bwd;
    else
        newnode->bwd = *rearp;
}
else
    newnode->bwd = NULL;

if( next != NULL )
    next->bwd = newnode;
else
    *rearp = newnode;

return 1;
}
```

Solution 12.3

## Solution 12.3

dll_insb.c

- 4. This is a good exercise in examining a problem critically to determine exactly what needs to be done. If implemented properly, the function is quite simple.

```c
/*
** Reverse the order of the nodes in a singly linked list, returning a pointer
** to the new head of the list.
*/
#include <stdio.h>
#include "singly_linked_list_node.h"
```

## Solution 12.4
